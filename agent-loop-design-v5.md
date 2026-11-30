# Agent Loop 最终版设计 V5.0

> Rust 风格架构设计。本文只定义 Loop 模块。Steering、Follow-up、Session 编排和 AgentRuntime 由外部模块负责。

## 0. 架构与执行总览

### 0.1 模块架构

```mermaid
flowchart TB
    subgraph runtime["AgentRuntime"]
        supervisor["Runtime Supervisor"]
        followup["AgentInstance Follow-up FIFO"]
        followup -->|取下一输入并分配新 RunId| supervisor
        supervisor -->|安全退出后按结果决定是否继续调度| followup
    end

    subgraph agentLoop["Agent Loop · 一个 RunId"]
        handle["LoopFactory / LoopHandle"]
        engine["LoopEngine"]
        control["LoopControl<br/>状态、停止与取消"]
        ctx["LoopContext<br/>本轮数据、累计用量、续推请求与历史"]
        phases["PhaseExecutor<br/>Context Assembly → Model Request → Tool Execution"]
        finalize["FinalizeHandler<br/>归并结果、计量与限制检查"]
        waterfall["ContinuationWaterfall<br/>按顺序收集模块的续推意图"]
        policy["ContinuationPolicy<br/>读取上下文并判断是否续推"]

        handle --> engine
        handle -->|Abort| control
        control -->|状态与停止信号| engine
        engine -->|独占| ctx
        engine --> phases
        engine --> finalize
        engine --> waterfall
        engine --> policy
        waterfall -->|写入续推请求| ctx
        ctx -->|读取续推请求| policy
    end

    services["SessionService · 模型服务 · ToolExecutor"]
    extensions["外部模块<br/>上下文超限恢复、模型错误恢复、工具结果"]
    supervisor -->|LoopInput 与取消令牌| handle
    handle -->|LoopReport| supervisor
    phases -->|装配上下文、请求模型、调用工具| services
    extensions -->|注册 Waterfall| waterfall
```

### 0.2 Run 与 Turn 执行流程

```mermaid
flowchart TD
    start(["启动 Run · 绑定 RunId 与取消令牌"])
    init["初始化 LoopContext · 进入 Running"]
    runGate{"可以开启 Turn？"}
    turnStart["分配 TurnId → 清空 continuation_request → Turn Start"]
    assembly["Context Assembly<br/>装配本轮模型上下文"]
    model["Model Request<br/>提交请求、处理流式响应并解析结果"]
    tools["Tool Execution<br/>执行工具并按原调用顺序归集结果<br/>无 ToolCall 时返回空结果"]
    finalize["Finalize<br/>归并结果、用量与错误并检查限制"]
    turnEnd["Turn End · 得到 TurnReport"]
    ready{"Finalize 完整且允许续推？"}
    waterfall["Continuation Waterfall<br/>根据 TurnReport 收集本轮续推请求"]
    gate{"Abort 或硬停止？"}
    policy["ContinuationPolicy<br/>按顺序检查，NotHandled 时尝试下一策略"]
    decision{"命中 Continue 且通过运行限制检查？"}
    prepare["应用选中的 TurnPreparation"]
    finish{"退出时已受理 Abort？"}
    abortCleanup["ctx.parallel<br/>并行调用清理监听器，等待全部返回并归集错误"]
    loopEnd["Loop End · 归集终止结果与清理结果"]
    report["返回 LoopReport"]
    runtime(["Runtime 确认安全退出并决定是否启动 Follow-up"])

    start --> init --> runGate
    runGate -->|是| turnStart
    runGate -->|否| finish
    turnStart -->|初始化成功| assembly
    turnStart -->|初始化失败或中断| finalize
    assembly -->|成功且允许执行| model
    assembly -->|失败或停止| finalize
    model -->|成功且允许执行| tools
    model -->|失败或停止，含上下文超限| finalize
    tools -->|完成、失败或停止| finalize
    finalize --> turnEnd --> ready
    ready -->|是| waterfall
    ready -->|否| finish
    waterfall -->|完成| gate
    waterfall -->|失败| finish
    gate -->|是| finish
    gate -->|否| policy
    policy -->|返回决策| decision
    policy -->|失败| finish
    decision -->|是，提交前复核停止信号| prepare
    decision -->|停止、无策略命中或限制耗尽| finish
    prepare -->|完成，在同一 RunId 内继续| runGate
    prepare -->|失败或停止| finish
    finish -->|是| abortCleanup --> loopEnd
    finish -->|否| loopEnd
    loopEnd --> report --> runtime
```

三个普通 Phase 都使用第 7 节的 Before/After 协议。模型上下文超限时，本轮跳过工具并进入 Finalize，外部模块随后可以在 Waterfall 中提交恢复意图。Abort 路径等待并行清理结束后才进入 `Loop End`。

## 1. 与 AgentRuntime 的边界

Runtime V1.2 以 AgentInstance 为实例边界，以 SessionId 路由实例，以 RunId 标识一次实际运行。Runtime 负责创建 SubmissionId 和 RunId，启动、监督和回收一个 Loop，管理 Agent 实例级 Follow-up FIFO，处理当前调度批次的 Abort，记录运行结果和对外状态，并在多个 Run 之间传递同一个 AgentContext。

Loop 负责在一个 RunId 内执行多个 Turn，执行 Context Assembly、Model Request、Tool Execution，执行独立 Finalize，根据 Turn 结算结果决定是否继续下一 Turn，响应 Runtime 传入的停止和取消信号，并输出一个 LoopReport。

Loop 不负责 Steering Queue、Steering Pull、Follow-up FIFO、AgentInstance 任务链调度、Session 持久化策略、Action 聚合和用户反馈状态，也不启动另一个 Loop。

Runtime 启动下一个 Loop 属于 AgentInstance 调度层。Loop 内继续下一个 Turn 属于 Loop 层，二者必须使用不同接口和不同策略。

## 2. Loop 运行边界

一次 Loop 对应 Runtime AgentInstance 的一个 RunId。

~~~text
Execution
 ├── Submission 1
 │    └── RunId 1 → Loop 1
 ├── Submission 2 / Follow-up
 │    └── RunId 2 → Loop 2
 └── Submission 3 / Follow-up
      └── RunId 3 → Loop 3
~~~

~~~rust
struct LoopInput {
    runtime_id: RuntimeId,
    session_id: SessionId,
    agent_instance_id: AgentInstanceId,
    submission_id: SubmissionId,
    run_id: RunId,
    context: AgentContext,
    initial_input: AgentInput,
    cancel: CancellationToken,
}
~~~

Loop 不创建新的 RunId。一个 Loop 内的多个 Turn 始终复用同一个 RunId。

## 3. 模块结构

~~~text
agent-loop/
├── engine.rs
├── context.rs
├── control.rs
├── handle.rs
├── outcome.rs
├── turn.rs
├── phase/
│   ├── executor.rs
│   ├── context_assembly.rs
│   ├── model_request.rs
│   └── tool_execution.rs
├── finalize/
│   └── handler.rs
├── continuation/
│   ├── extension.rs
│   ├── chain.rs
│   └── policy.rs
├── lifecycle/
│   └── events.rs
└── error.rs
~~~

| 组件 | 职责 |
|---|---|
| LoopEngine | Turn 调度和 Loop 收尾 |
| LoopContext | Loop 内共享运行数据 |
| LoopControl | 状态、停止、abort 和取消 |
| PhaseExecutor | 三个普通 Phase 的完整协议 |
| ContextAssemblyHandler | 装配本轮模型上下文 |
| ModelRequestHandler | 请求模型并在内部解析响应 |
| ToolExecutionHandler | 调用工具并归集结果 |
| FinalizeHandler | Turn 结算和限制检查 |
| ContinuationWaterfall | 收集续推意图并修改 LoopContext |
| ContinuationPolicy | 根据 LoopContext 中的续推状态决定是否继续 |
| LoopHandle | Runtime 调用的受控接口 |

## 4. Loop 状态

```mermaid
stateDiagram-v2
    direction LR
    [*] --> Idle
    Idle --> Running: 获得启动许可并开始执行
    Running --> Interrupting: Loop 收到当前 Run 的 Abort
    Running --> Idle: 正常完成、主动停止或失败后完成必要清理
    Interrupting --> Idle: 并行清理已完成且 Loop End 已结束
```

~~~rust
enum LoopStatus {
    Idle,
    Running,
    Interrupting,
}
~~~

Idle 表示没有活动 Loop，或当前 Loop 已完成必要清理。Running 包含正常执行、等待工具、自然收尾和等待续推决策。Interrupting 表示 Runtime 已受理 Abort，正在取消和收尾。

工具等待用户反馈时，Loop 仍为 Running。RequireAction 是 Runtime 或 ActionProjection 的派生视图，不属于 Loop 状态。

`LoopHandle` 的完整方法声明见第 14.1 节。

## 5. LoopContext

LoopContext 是 Loop 的唯一业务上下文，逻辑上包含 Runtime 传入的 AgentContext、当前 Turn 数据、模型上下文、模型响应和 ToolCall、工具结果、累计 Usage、运行限制、停止原因、续推次数和续推历史以及扩展数据。

~~~rust
struct LoopContext {
    identity: RunIdentity,
    agent_context: AgentContext,
    turn: TurnState,
    usage: UsageSummary,
    limits: LoopLimits,
    stop: StopState,
    continuation: ContinuationState,
    continuation_request: ContinuationRequest,
    extension_data: ExtensionData,
}
~~~

主 Loop 任务独占 LoopContext。普通 Handler 依次获得可变借用。并发工具使用独立 ToolContext，最后由 Tool Execution Handler 按顺序归并。

## 6. Turn 和 Phase

一个 Turn 是一次模型请求及其后续工具处理。

本版本只有三个完整普通 Phase：

1. Context Assembly
2. Model Request
3. Tool Execution

Finalize 是独立的结算阶段。

~~~text
Turn Start
    ↓
Context Assembly
    ↓
Model Request
    ├── 内部完成模型响应解析
    └── 形成 ModelTurnResult
    ↓
Tool Execution
    ↓
Finalize
    ↓
Turn Continuation
    ├── ContinueNextTurn
    └── StopLoop
~~~

### 6.1 Context Assembly

负责根据 AgentContext 和 SessionService 装配模型上下文，读取前序 Turn 结果，执行上下文压缩或裁剪，生成本轮 ModelContext。

~~~rust
trait ContextAssemblyHandler: Send + Sync {
    async fn execute(
        &self,
        ctx: &mut LoopContext,
        scope: &PhaseScope,
    ) -> Result<ModelContext, PhaseError>;
}
~~~

SessionService 的内部读取、压缩和持久化策略不属于 Loop。

### 6.2 Model Request

Model Request 是完整的模型交互模块，负责构建请求、检查请求前预算和停止条件、提交模型请求、处理流式响应、解析文本、解析 ToolCall、解析模型停止原因、解析 Usage，并生成 ModelTurnResult。

~~~rust
trait ModelRequestHandler: Send + Sync {
    async fn execute(
        &self,
        ctx: &mut LoopContext,
        model_context: ModelContext,
        scope: &PhaseScope,
    ) -> Result<ModelTurnResult, ModelRequestError>;
}
~~~

模型响应解析不作为独立 Phase，也不发布独立的 Response Parsing 生命周期事件。

~~~rust
enum ModelRequestError {
    ContextLimitExceeded(ContextLimitInfo),
    Transient(ModelServiceError),
    InvalidRequest(ModelServiceError),
    Permanent(ModelServiceError),
    Cancelled,
}
~~~

### 6.3 Tool Execution

Tool Execution 只处理 Model Request 已经解析出的 ToolCall。

~~~rust
trait ToolExecutionHandler: Send + Sync {
    async fn execute(
        &self,
        ctx: &mut LoopContext,
        calls: &[ToolCall],
        scope: &PhaseScope,
    ) -> Result<ToolBatchResult, ToolExecutionError>;
}
~~~

没有 ToolCall 时仍执行 Tool Execution Phase，默认返回空结果。

## 7. 普通 Phase 执行协议

Context Assembly、Model Request 和 Tool Execution 使用统一协议：

~~~text
Before Waterfall
    ↓
Before Event
    ↓
Control Check
    ↓
Phase Handler
    ↓
After Waterfall
    ↓
After Event
    ↓
Stop Check
~~~

规则：

- 进入 Phase 前检查停止
- Before 扩展失败可以阻止业务 Handler
- 已进入 Phase 后尽力执行 After 扩展
- 后置扩展不能把失败改写为成功
- 事件记录 Handler 是否实际执行
- 普通 Phase 完成后再次检查停止

## 8. Model Request 错误与 Turn 结算

Model Request 发生错误时，Tool Execution 不执行，但当前 Turn 不能直接丢弃。

~~~text
Context Assembly
    ↓
Model Request
    ├── 成功 → Tool Execution
    └── 失败 → Finalize
~~~

ContextLimitExceeded 必须先经过 Finalize，记录请求是否已经提交、模型请求次数、已知 Usage、上下文限制信息和本轮失败原因。之后由续推扩展判断是否压缩上下文并进入下一 Turn。

## 9. Finalize 独立结算协议

Finalize 不复用普通 Phase 的 Before/After 协议。

~~~text
建立结算义务
    ↓
归并 ModelTurnResult
    ↓
归并 ToolBatchResult
    ↓
统计请求次数和 Usage
    ↓
记录错误、停止和取消事实
    ↓
检查运行限制
    ↓
生成 TurnReport
    ↓
发布 Turn End
~~~

~~~rust
trait FinalizeHandler: Send + Sync {
    async fn execute(
        &self,
        ctx: &mut LoopContext,
        turn: &TurnHandle,
        result: &TurnResult,
    ) -> FinalizeReport;
}
~~~

Finalize 负责归并模型结果、归并工具结果、统计逻辑模型请求次数、统计已知 Token 用量、记录真实错误、记录停止和中断事实、检查运行限制并生成幂等结算标记。

Finalize 不负责自动压缩上下文、启动下一次模型请求、启动工具、持久化 Session 或启动下一个 Loop。

Finalize 不完整时默认禁止续推。

~~~rust
enum TurnResult {
    Completed {
        model: ModelTurnResult,
        tools: ToolBatchResult,
    },
    ModelFailed(ModelRequestError),
    ToolFailed(ToolBatchResult),
    Stopped(StopReason),
    Interrupted,
}

struct TurnReport {
    turn_id: TurnId,
    result: TurnResult,
    finalize: FinalizeReport,
    request_submitted: bool,
    usage: UsageSummary,
    stop_reason: Option<StopReason>,
    errors: Vec<LoopError>,
}
~~~

## 10. Turn 续推机制

Turn 续推采用两段式设计：

1. Continuation Waterfall 收集各模块的续推意图，并修改 LoopContext 中的续推结构
2. ContinuationPolicy 在所有 Waterfall 完成后读取 LoopContext，按策略链判断是否继续下一 Turn

续推的业务原因由其他模块提供。Loop 不内置上下文超限、工具结果或其他具体场景的专用续推扩展。

```text
Turn Finalize
    ↓
Continuation Waterfall
    ├── 模块 A 写入续推意图
    ├── 模块 B 写入续推意图
    └── 模块 C 写入续推意图
    ↓
LoopContext.continuation_request
    ↓
ContinuationPolicy 策略链
    ├── 策略 1 检查
    ├── 策略 2 检查
    └── 命中一个策略
    ↓
ContinueNextTurn 或 StopLoop
```

### 10.1 LoopContext 中的续推结构

LoopContext 为续推提供受控的可变区域。Waterfall 只能通过该区域提交续推请求，不直接改变 Loop 生命周期状态。

`continuation_request` 是 Turn 级临时状态。每轮（包括首轮）分配 `TurnId` 后，`LoopEngine` 在发布 `Turn Start` 前将 `requested` 置为 `false`，清空 `reasons`、`preparation` 和 `source_modules`，并递增 `revision`。累计续推次数和续推历史属于 Run 级状态，跨 Turn 保留。

```rust
#[derive(Default)]
struct ContinuationRequest {
    requested: bool,
    reasons: Vec<ContinuationReason>,
    preparation: Option<TurnPreparation>,
    source_modules: Vec<ModuleId>,
    revision: u64,
}

struct TurnPreparation {
    context_update: Option<ContextUpdate>,
    retry_policy: RetryPolicy,
}

enum ContinuationReason {
    ContextLimit,
    RecoverableModelFailure,
    ToolResultRequiresAnotherTurn,
    ExtensionRequested,
}
```

结构约束：

- `requested` 表示是否存在续推意图
- `reasons` 保存所有模块提交的原因
- `preparation` 保存下一 Turn 需要应用的准备动作
- `source_modules` 用于审计和诊断
- `revision` 用于防止旧 Waterfall 结果覆盖新结果
- Waterfall 可以追加原因和合并准备信息
- Waterfall 不能直接写入 Running、Interrupting 或 Idle
- Waterfall 不能清除 Runtime 传入的 Abort 或硬停止事实

### 10.2 Continuation Waterfall

```rust
#[async_trait]
trait ContinuationWaterfall: Send + Sync {
    async fn apply(
        &self,
        ctx: &mut LoopContext,
        report: &TurnReport,
        scope: &ContinuationScope,
    ) -> Result<(), ContinuationWaterfallError>;
}
```

Waterfall 按优先级和稳定注册顺序串行执行。每个模块接收同一个可变 LoopContext，并可根据当前 TurnReport 写入续推请求。

```rust
async fn run_continuation_waterfall(
    &self,
    ctx: &mut LoopContext,
    report: &TurnReport,
) -> Result<(), LoopError> {
    for waterfall in self.continuation_waterfalls.snapshot() {
        waterfall.apply(ctx, report, &self.continuation_scope).await?;
        if self.control.should_stop(ctx.run_id()) {
            break;
        }
    }
    Ok(())
}
```

Waterfall 的职责是收集和修改事实，不负责最终决定是否继续。某个模块可以写入 `requested = true`，其他模块也可以补充原因或准备信息。Waterfall 执行失败时，默认结束当前 Loop，不能继续使用不完整的续推事实。

上下文压缩模块、模型错误恢复模块和工具结果模块都以独立 Waterfall 注册。它们由各自模块消费 TurnReport，并决定是否向 LoopContext 提交续推意图。Loop 不识别这些模块的业务名称。

### 10.3 ContinuationPolicy

ContinuationPolicy 维护一系列续推策略。所有 Continuation Waterfall 执行完毕后，Loop 调用 Policy 链进行判断。

```rust
#[async_trait]
trait ContinuationPolicy: Send + Sync {
    async fn decide(
        &self,
        ctx: &LoopContext,
        report: &TurnReport,
        scope: &ContinuationPolicyScope,
    ) -> Result<ContinuationDecision, ContinuationPolicyError>;
}
```

Policy 链按顺序检查：

```rust
struct ContinuationPolicyChain {
    policies: Vec<Arc<dyn ContinuationPolicy>>,
}

impl ContinuationPolicyChain {
    async fn decide(
        &self,
        ctx: &LoopContext,
        report: &TurnReport,
        scope: &ContinuationPolicyScope,
    ) -> Result<ContinuationDecision, ContinuationPolicyError> {
        for policy in &self.policies {
            match policy.decide(ctx, report, scope).await? {
                ContinuationDecision::NotHandled => continue,
                decision => return Ok(decision),
            }
        }
        Ok(ContinuationDecision::Stop {
            reason: LoopStopReason::NoContinuation,
        })
    }
}
```

Policy 的职责包括：

- 先检查 LoopContext 是否存在续推请求
- 检查 Abort、硬停止和 Finalize 是否完整
- 检查 max_turns、max_tokens、max_continuations 等限制
- 读取 Waterfall 写入的原因和准备信息
- 命中一个策略后返回 Continue
- 没有策略命中时返回 Stop

```rust
enum ContinuationDecision {
    NotHandled,
    Continue {
        preparation: TurnPreparation,
        reason: ContinuationReason,
    },
    Stop {
        reason: LoopStopReason,
    },
}
```

Policy 不修改 LoopContext 中已经结算的事实，也不直接调用上下文压缩、模型服务或工具服务。需要修改下一 Turn 的准备信息时，由 Waterfall 先写入 `ContinuationRequest`。

### 10.4 续推判定顺序

```text
Finalize
    ↓
检查 Finalize 是否完整
    ↓
执行 Continuation Waterfall
    ↓
检查 Abort 和硬停止
    ↓
ContinuationPolicy 读取 LoopContext
    ↓
检查运行限制
    ↓
命中策略 → 应用 TurnPreparation → 开启下一 Turn
未命中策略 → StopLoop
```

Abort、硬停止和 Finalize 失败优先于任何续推请求。Policy 命中一个 Continue 后，不再执行后续 Policy。

LoopEngine 在开启下一 Turn 前应用选中的 `TurnPreparation`。下一 Turn 重置续推请求后，Context Assembly 读取准备好的上下文。

## 11. Turn 调度伪代码

~~~rust
async fn run_turn(&self, ctx: &mut LoopContext) -> TurnReport {
    let turn = self.lifecycle.open_turn(ctx);
    ctx.continuation_request = ContinuationRequest {
        revision: ctx.continuation_request.revision + 1,
        ..ContinuationRequest::default()
    };

    let execution = async {
        self.lifecycle.start_turn(ctx, &turn).await?;

        let model_context = self.phase_executor
            .execute_context_assembly(ctx)
            .await?;

        let model = self.phase_executor
            .execute_model_request(ctx, model_context)
            .await?;

        let tools = self.phase_executor
            .execute_tool_execution(ctx, &model.tool_calls)
            .await?;

        Ok::<TurnResult, LoopError>(
            TurnResult::Completed { model, tools }
        )
    }.await;

    let result = match execution {
        Ok(result) => result,
        Err(error) => classify_turn_error(error),
    };

    let finalize = self.finalize
        .execute(ctx, &turn, &result)
        .await;

    self.lifecycle.end_turn(ctx, &turn, &finalize).await;

    TurnReport::from(result, finalize)
}
~~~

如果 Model Request 因上下文超限失败，Tool Execution 不执行，但 Finalize 仍然执行。Continuation Waterfall 在 Finalize 之后根据 TurnReport 修改 LoopContext，下一 Turn 再次执行 Context Assembly。

## 12. 工具并发边界

ToolExecutor 属于外部工具模块，Loop 只负责调用 ToolExecutionHandler。工具结果按原始 ToolCall 顺序归集，并区分 Completed、Failed、Rejected、Cancelled、Skipped 和 OutcomeUnknown。

工具等待用户反馈时：

- 不改变 Loop 状态
- 不占用线程
- ActionService 负责 Ask/Reply
- 其他兼容工具可以继续执行
- Abort 由 Runtime 取消信号传递给工具服务
- 无法确认外部副作用时记录 OutcomeUnknown

## 13. 停止、Abort 和运行限制

停止检查点包括每个普通 Phase 开始前、Before 扩展后、Phase Handler 返回后、After 扩展后、模型真正提交前、Finalize 后、Turn End 后和续推提交前。

~~~rust
struct LoopLimits {
    max_turns: Option<u32>,
    max_tokens: Option<u64>,
    max_tool_calls: Option<u32>,
    max_duration: Option<Duration>,
    max_continuations: Option<u32>,
}
~~~

Waterfall 提交的上下文压缩和重试属于新的 Turn，因此计入 max_turns、max_continuations、运行时间和后续模型请求预算。

Abort 后不允许 Continue。内部停止请求不能被扩展清除。模型请求提交后，即使传输失败，也要依据提交事实记录逻辑请求次数。

### 13.1 Abort 并行清理

Loop 受理当前 Run 的 Abort 后进入 `Interrupting`，触发该 Run 的业务取消信号。已开启的 Turn 仍执行 `Finalize` 和 `Turn End`。进入 Run 收尾时，`LoopEngine` 对本次 Abort 调用一次 `ctx.parallel`，并行运行已注册的清理监听器。

每个监听器拿到当前 `RunId` 和对应的清理资源，负责等待自己的清理工作结束再返回。清理使用独立于业务取消信号的作用域。监听器的结果由 `LoopEngine` 归集，`LoopContext` 的可变写入仍由主 Loop 任务负责。

`ctx.parallel` 采用 DSH Cordis 的等待语义。所有监听器都返回成功或失败后，调用才结束。单个监听器失败时，其他监听器继续清理，错误在全部返回后汇总到 `CleanupReport`。随后执行 `Loop End`，构造 `LoopReport`。`Loop End` 结束且必要清理完成后才发布 `Idle`。Runtime 依据任务退出和资源安全隔离的结果回收 Run。

## 14. Loop 与 Runtime 接口契约

### 14.1 对外暴露的方法

`LoopFactory` 负责创建 Loop，`LoopHandle` 负责启动、观察和控制当前 `RunId` 对应的 Loop。

~~~rust
trait LoopFactory: Send + Sync {
    async fn create(
        &self,
        input: LoopInput,
    ) -> Result<LoopHandle, LoopCreateError>;
}

trait LoopHandle: Send + Sync {
    fn run_id(&self) -> RunId;
    fn status(&self) -> LoopSnapshot;
    async fn run(&self) -> LoopReport;
    async fn abort(&self) -> AbortResult;
    async fn request_stop(&self, reason: StopReason);
}
~~~

| 方法 | 调用语义 |
|---|---|
| `LoopFactory::create(input)` | 根据 `LoopInput` 创建绑定到指定 `RunId` 的 LoopHandle，返回创建结果。Runtime 获得启动许可后再调用 `run()`。 |
| `LoopHandle::run_id()` | 返回该句柄绑定的 `RunId`。 |
| `LoopHandle::status()` | 读取当前 Loop 状态快照。Runtime 依据任务退出和资源安全隔离结果回收 Run。 |
| `LoopHandle::run()` | 执行本次 Run，完成 `Loop End` 后返回 `LoopReport`。 |
| `LoopHandle::abort()` | 对该句柄绑定的 Run 请求中断，返回受理结果。Loop 在 `Interrupting` 中等待并行清理，再执行 `Loop End`。调用方通过 `run()` 的完成结果等待退出。 |
| `LoopHandle::request_stop(reason)` | 记录主动停止原因。Loop 在停止检查点停止后续业务工作，并进入收尾。 |

### 14.2 Runtime 调用边界

Runtime Supervisor 负责创建 Loop、绑定 SessionId/AgentInstanceId/SubmissionId/RunId、传入同一个 AgentContext 和取消令牌、等待 LoopReport，并根据 LoopReport 决定是否启动 AgentInstance 级 Follow-up。

Loop 不知道 Runtime 的 Follow-up FIFO，也不直接启动下一个 Loop。

## 15. LoopReport

~~~rust
struct LoopReport {
    runtime_id: RuntimeId,
    session_id: SessionId,
    agent_instance_id: AgentInstanceId,
    submission_id: SubmissionId,
    run_id: RunId,
    outcome: LoopOutcome,
    turns: Vec<TurnSummary>,
    usage: UsageSummary,
    errors: Vec<LoopError>,
    continuation_history: Vec<ContinuationRecord>,
    cleanup: CleanupReport,
}

enum LoopOutcome {
    Completed,
    Stopped(StopReason),
    Interrupted,
    Failed(LoopError),
}
~~~

LoopReport::Completed 表示这个 Loop 正常结束，不表示 Runtime 必然结束整个 Execution。Runtime 仍可以根据 Follow-up 队列启动下一个 Loop。

## 16. 关键不变量

1. 一个 Loop 只对应一个 RunId。
2. 一个 Loop 内可以有多个 Turn。
3. 一个 Turn 只有一次 Finalize。
4. Model Response Parsing 不作为独立 Phase。
5. Context Assembly、Model Request、Tool Execution 使用完整 Phase 协议。
6. Finalize 使用独立结算协议。
7. Model Request 失败也必须进入 Finalize。
8. 上下文超限等业务原因由外部模块通过 Continuation Waterfall 写入 LoopContext。
9. Continuation Waterfall 只能修改续推事实，ContinuationPolicy 决定是否准备下一 Turn。
10. Steering 完全不属于 Loop。
11. AgentInstance Follow-up 与 Loop Turn Continuation 分层处理。
12. Abort 和硬停止优先于任何续推。
13. Finalize 不完整时禁止继续下一 Turn。
14. 旧 Run 的迟到结果不能修改新 Run。
15. Loop 只输出 LoopReport，不负责 Execution 终态。

## 17. 验收测试

| 场景 | 预期 |
|---|---|
| 正常多 Turn | 三个 Phase 按顺序执行，每 Turn 一次 Finalize |
| 续推请求跨 Turn 重置 | Turn 1 续推后，Turn 2 发布 Turn Start 前已清空请求，累计续推次数和历史仍可读取。Turn 2 成功且无新请求时自然结束 |
| Model Request 成功且无 ToolCall | Tool Execution 空执行，进入 Finalize |
| Model Request 上下文超限 | 不执行 Tool，Finalize 后由 Waterfall 提交续推意图，再由 Policy 决定是否进入下一 Turn |
| 上下文压缩失败 | 当前 Loop Failed，不无限重试 |
| 续推次数耗尽 | 不再 Continue，输出停止结果 |
| Finalize 归并失败 | 保留错误，禁止续推 |
| Abort 与续推竞争 | Abort 胜出，不启动下一 Turn |
| Abort 并行清理 | 一个监听器失败、另一个仍在清理时保持 Interrupting。全部监听器返回后归集错误，再执行 Loop End |
| max_turns 达到 | 不再提交模型请求 |
| 工具等待反馈 | Loop 保持 Running，Action 由外部服务管理 |
| 工具并发失败 | 所有结果槽位归集，按原始顺序返回 |
| 旧 Run 迟到结果 | 被 Runtime Supervisor 丢弃或记录为过期 |
| Runtime Follow-up | 新建 RunId 和新的 Loop |
| Steering 输入 | 由独立模块处理，Loop 不出现 Steering API |

## 18. 最终结论

Loop 是一个以 RunId 为边界的多 Turn 执行引擎。它只处理：

~~~text
Context Assembly
    ↓
Model Request（内部解析响应）
    ↓
Tool Execution
    ↓
Finalize
    ↓
Turn Continuation
~~~

Context 超限时，当前 Turn 先由 Finalize 结算，其他模块通过 Continuation Waterfall 消费该事实并修改 LoopContext，ContinuationPolicy 再决定是否启动下一 Turn。Runtime 负责更高层的 AgentInstance、Follow-up、Abort 和 Session 关系管理。Steering 独立成模块，不进入 Loop 的上下文、队列、Phase 或生命周期协议。

