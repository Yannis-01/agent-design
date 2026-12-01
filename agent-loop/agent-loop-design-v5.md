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
        ctx["LoopContext<br/>本轮数据、累计用量、Turn 历史与续推历史"]
        phases["PhaseExecutor<br/>Context Assembly → Model Request → Tool Execution"]
        finalize["FinalizeHandler<br/>归并结果、计量与限制检查"]
        waterfall["ContinuationWaterfall<br/>按顺序查找首个续推请求"]

        handle --> engine
        handle -->|Abort| control
        control -->|状态与停止信号| engine
        engine -->|独占| ctx
        engine --> phases
        engine --> finalize
        engine --> waterfall
        engine -->|直接读取返回结果| waterfall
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
    turnStart["分配 TurnId → Turn Start Waterfall → Turn Start Event"]
    assembly["Context Assembly<br/>装配本轮模型上下文"]
    model["Model Request<br/>提交请求、处理流式响应并解析结果"]
    tools["Tool Execution<br/>执行工具并按原调用顺序归集结果<br/>无 ToolCall 时返回空结果"]
    finalize["Finalize<br/>归并结果、用量与错误并检查限制"]
    turnEnd["Turn End Waterfall → Turn End Event → 归档 TurnReport"]
    ready{"Finalize 完整？"}
    waterfall["Continuation Waterfall<br/>首个 is_continue=true 后停止"]
    gate{"Abort 或硬停止？"}
    decision{"is_continue 且通过停止与运行限制检查？"}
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
    waterfall -->|返回 ContinuationResult| gate
    waterfall -->|失败| finish
    gate -->|是| finish
    gate -->|否| decision
    decision -->|是，在同一 RunId 内继续| runGate
    decision -->|停止、无策略命中或限制耗尽| finish
    finish -->|是| abortCleanup --> loopEnd
    finish -->|否| loopEnd
    loopEnd --> report --> runtime
```

三个普通 Phase 都使用第 7 节的 Before/After 协议。模型上下文超限时，本轮跳过工具并进入 Finalize，外部模块随后可以在 Waterfall 中提交恢复意图。Abort 路径等待并行清理结束后才进入 `Loop End`。

## 1. 与 AgentRuntime 的边界

Runtime V1.3 以 AgentInstance 为实例边界，以 SessionId 路由实例，以 RunId 标识一次实际运行。Runtime 负责创建 SubmissionId 和 RunId，启动、监督和回收一个 Loop，管理 Agent 实例级 Follow-up FIFO，处理当前调度批次的 Abort，记录运行结果和对外状态，并在多个 Run 之间传递同一个 AgentContext。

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
│   └── chain.rs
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
| ContinuationWaterfall | 按注册顺序判断是否续推并返回 ContinuationResult |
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

```rust
struct LoopControl {
    run_id: RunId,
    status: LoopStatus,
    stop_reason: Option<StopReason>,
    cancel: CancellationToken,
    abort_requested: bool,
}
```

`LoopControl` 是控制状态和停止原因的唯一权威。`abort()` 原子校验 `RunId`，将 `Running` 切换为 `Interrupting`，登记 Abort 原因并触发取消令牌。`should_stop()` 在各停止检查点读取控制状态。Finalize 和 Loop End 读取 `LoopControl` 的停止快照并写入 `TurnReport.stop_reason` 或 `LoopReport.outcome`。

Idle 表示没有活动 Loop，或当前 Loop 已完成必要清理。Running 包含正常执行、等待工具、自然收尾和等待续推决策。Interrupting 表示 Runtime 已受理 Abort，正在取消和收尾。

工具等待用户反馈时，Loop 仍为 Running。RequireAction 是 Runtime 或 ActionProjection 的派生视图，不属于 Loop 状态。

`LoopHandle` 的完整方法声明见第 14.1 节。主动停止由 LoopEngine 内部控制逻辑登记，Runtime 不通过 LoopHandle 直接提交停止原因。

`LoopControl` 是 Loop 内部实现，不属于 Runtime 的调用契约。Runtime 通过 `LoopHandle::abort()` 发送中断请求，通过 `LoopHandle::status()` 读取只读快照。Runtime 不直接读写 `LoopContext`，也不直接操作 `LoopControl`。

## 5. LoopContext

LoopContext 是 Loop 的唯一业务上下文，逻辑上包含 Runtime 传入的 AgentContext、当前 Turn 数据、模型上下文、模型响应和 ToolCall、工具结果、累计 Usage、运行限制、错误事实和续推历史以及扩展数据。

~~~rust
struct LoopContext {
    identity: RunIdentity,
    agent_context: AgentContext,
    current_turn: Option<TurnState>,
    turn_history: Vec<TurnReport>,
    usage: UsageSummary,
    limits: LoopLimits,
    errors: LoopErrorState,
    continuation_history: Vec<ContinuationRecord>,
    extension_data: ExtensionData,
}
~~~

`LoopContext` 在 `LoopHandle::run()` 内部初始化。`LoopInput.context` 提供 Runtime 传入的 `AgentContext` 快照，Loop 可以保存其共享句柄并在多个 Turn 中读取。一个 Run 只创建一个 `LoopContext`，同一 Run 内的所有 Turn 复用它；下一个 Runtime Run 会通过新的 `LoopInput` 创建新的 `LoopContext`。

### 5.1 LoopContext 字段

| 字段 | 作用 | 生命周期与写入方 |
|---|---|---|
| `identity` | 保存本次运行的 `RuntimeId`、`SessionId`、`AgentInstanceId`、`SubmissionId` 和 `RunId`，用于事件、结果和错误关联。 | Run 级。创建 Loop 时初始化，运行期间只读。 |
| `agent_context` | 保存 Runtime 传入的 AgentContext，提供 Agent 实例级共享数据和服务访问入口。 | 由 Runtime 持有实例级所有权，Loop 只保存并使用引用或共享句柄。 |
| `current_turn` | 保存当前 Turn 的阶段状态和阶段产出，包括 `TurnId`、ModelContext、模型结果、ToolCall、工具结果、请求提交事实和 Turn 级用量。 | Turn 级。Turn Start 创建，Finalize 和 Turn End 完成后移动到 `turn_history`。 |
| `turn_history` | 按 `TurnId` 顺序保存已经完成结算的 TurnReport，供下一轮 Context Assembly 和最终 LoopReport 使用。 | Run 级。Turn End 后追加，只读。 |
| `usage` | 汇总本 Run 已知的模型请求次数、输入和输出 Token、工具调用次数及其他计量数据。 | Run 级。各阶段报告事实，Finalize 统一归并。达到限制后由 LoopEngine 登记停止原因。 |
| `limits` | 保存 `max_turns`、`max_tokens`、`max_tool_calls`、`max_duration` 和 `max_continuations` 等运行限制。 | Run 级。创建时确定，普通扩展不能降低限制或清除已达到的限制。 |
| `errors` | 保存当前 Turn 及整个 Run 的结构化错误事实，供 Finalize、TurnReport 和 LoopReport 使用。 | 当前 Turn 错误在 Turn Start 前清空，Run 历史只追加。错误写入由 LoopEngine 统一完成。 |
| `continuation_history` | 保存每轮 Waterfall 返回的 `ContinuationResult`、对应 TurnId 和最终是否开启下一 Turn。 | Run 级。Turn End 后追加，只读。 |
| `extension_data` | 保存扩展模块需要跨阶段或跨 Turn 传递的附加数据。 | 由扩展通过受控接口读写。不得覆盖身份、错误、用量和生命周期事实。 |

`LoopContext` 的字段按所有权分为三类。`identity`、`agent_context` 和 `limits` 在整个 Run 内保持有效。`current_turn` 保存当前 Turn 的临时数据。`turn_history`、`usage`、`errors.history` 和 `continuation_history` 保存需要跨 Turn 延续的事实。实时停止状态由 `LoopControl` 管理，不复制到 `LoopContext`。Context Assembly 可以读取已归档的 Turn 结果，但不能直接修改上一轮已经结算的事实。

`LoopErrorState` 是 Loop 内错误事实的唯一写入入口。阶段或扩展返回错误后，执行器立即将错误类型、错误原因和当前阶段写入 `current_turn`，再把错误返回给上层调度。后续 `Finalize`、Continuation Waterfall 和 `LoopReport` 都读取这份记录，不通过重新解析错误文本判断原因。

~~~rust
struct LoopErrorState {
    current_turn: Vec<LoopError>,
    history: Vec<LoopError>,
}

struct LoopError {
    turn_id: Option<TurnId>,
    phase: ErrorPhase,
    error_type: LoopErrorType,
    reason: LoopErrorReason,
    message: Option<String>,
    retryable: bool,
}

enum ErrorPhase {
    ContextAssembly,
    ModelRequest,
    ToolExecution,
    Finalize,
    Continuation,
    LoopEnd,
}

enum LoopErrorType {
    PhaseFailed,
    Cancelled,
    LimitReached,
    FinalizeIncomplete,
    CleanupFailed,
}

enum LoopErrorReason {
    ContextAssemblyFailed,
    ContextLimitExceeded,
    ModelRequestFailed,
    ToolExecutionFailed,
    ContinuationWaterfallFailed,
    StopRequested,
    AbortRequested,
    FinalizeFailed,
    CleanupListenerFailed,
}
~~~

### 5.2 LoopError 字段

| 字段 | 作用 |
|---|---|
| `turn_id` | 指明错误发生在哪个 Turn。Run 初始化、Loop End 或没有活动 Turn 的错误使用 `None`。 |
| `phase` | 指明错误发生的阶段，便于决定是否需要 Finalize、是否允许续推以及定位日志。 |
| `error_type` | 表示错误的处理类别。`PhaseFailed` 表示阶段业务失败，`Cancelled` 表示协作取消，`LimitReached` 表示运行限制触发，`FinalizeIncomplete` 表示结算未完成，`CleanupFailed` 表示清理监听器失败。 |
| `reason` | 表示更具体的原因，用于策略判断和统计。它与 `error_type` 分开，避免从错误文本推断业务原因。 |
| `message` | 保存面向日志和诊断的补充文本。它不能作为流程分支判断依据。 |
| `retryable` | 表示错误是否允许外部续推模块提出恢复请求。最终能否续推仍由停止状态、Finalize 完整性和运行限制共同决定。 |

`ErrorPhase` 标记错误的发生位置。`ErrorPhase::Continuation` 覆盖 Waterfall 执行错误，`ErrorPhase::LoopEnd` 覆盖运行级收尾错误。`LoopErrorReason` 是稳定的结构化原因枚举，新增原因需要同步更新对应的错误分类和验收场景。

`LoopErrorState` 的两个字段分别承担当前结算和 Run 级审计职责。`current_turn` 只保存正在结算的 Turn 的错误，供 Finalize 生成 `TurnReport`。`history` 保存已经归档的所有错误，供 `LoopReport` 和运行日志使用。Finalize 归档时按错误唯一事实去重，避免同一个阶段错误同时出现在当前列表和历史列表中形成重复统计。

每轮发布 `Turn Start` 前清空 `errors.current_turn`。阶段失败时追加一条 `LoopError`，同一错误只记录一次。`Finalize` 将当前 Turn 的错误事实归档到 `errors.history` 并带入 `TurnReport.errors`。Finalize 自身失败也在本轮报告生成前归档。结算之后发生的续推或清理错误直接追加到 `errors.history`，有对应 Turn 时填写 `turn_id`。Run 结束时，`LoopReport.errors` 从该历史生成。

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
Turn Start Waterfall
    ↓
Turn Start Event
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

### 6.1 Turn 生命周期扩展

Turn 生命周期扩展独立于普通 Phase 的 Before/After 协议。它们作用于整个 Turn，负责初始化、补充和发布 Turn 级事实。Turn Start 和 Turn End 的 Waterfall 都按注册顺序串行执行，模块依次获得 `&mut LoopContext`，前一个模块提交的修改对后续模块可见。

#### Turn Start

Turn Start 由 LoopEngine 完成以下顺序：

1. 分配新的 `TurnId` 并创建 `current_turn`。
2. 清空本轮临时错误、阶段产出和 `continuation_request` 等 Turn 级状态。
3. 执行 `Turn Start Waterfall`，允许模块补充本轮准备信息和扩展事实。
4. 发布 `Turn Start Event`，通知阶段标识、`RunId`、`TurnId`、累计用量和控制快照。
5. Turn Start Event 完成后进入 Context Assembly。普通 Phase 的 `Control Check` 负责在实际业务 Handler 前检查当前 Run 是否仍允许执行。

`Turn Start Waterfall` 失败时，不执行普通 Phase。LoopEngine 记录错误并进入本轮 Finalize 或终止收尾，具体取决于是否已经建立本轮结算义务。`Turn Start Event` 只负责通知和观测，不能启动 Phase、修改控制状态或清除错误。

#### Turn End

Turn End 在 Finalize 生成 `TurnReport` 后执行以下顺序：

1. 执行 `Turn End Waterfall`，模块可以读取只读的 `TurnReport`，并通过 `&mut LoopContext` 补充 Run 级事实、审计数据和下一轮准备信息。
2. 发布 `Turn End Event`，通知本轮最终结果、错误、用量、停止事实和是否允许进入续推判断。
3. 将当前 Turn 归档到 `turn_history`，发布后的 `TurnReport` 作为不可变结算快照保存。
4. 调用 `ContinuationWaterfall`，根据本轮报告判断是否开启下一 Turn。

`Turn End Waterfall` 不能重写已经由 Finalize 生成的 `TurnReport`，不能清除错误、停止或请求提交事实。它返回错误时，LoopEngine 追加错误并禁止本轮续推，仍然发布 `Turn End Event` 和最终 `LoopReport`。`Turn End Event` 处理失败同样追加错误，不能把已完成的结算改写为成功。

Turn Start / Turn End 的事件失败不会回滚 Waterfall 已提交的 `LoopContext` 修改。它们记录的是生命周期事实，不替代 `LoopControl` 的停止检查，也不替代 ContinuationWaterfall 的续推判断。

### 6.2 Context Assembly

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

### 6.3 Model Request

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

### 6.4 Tool Execution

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

普通 Phase 的每次执行都由 `PhaseExecutor` 负责���排。三个普通 Phase 共享这套协议，具体 Handler 只负责阶段业务，不能自行跳过停止检查、改变阶段顺序或直接发布阶段生命周期事件。

### 7.1 Before Waterfall

`Before Waterfall` 是阶段开始前的串行扩展链。扩展按稳定注册顺序执行，每个扩展完成后才调用下一个扩展。扩展可以通过 `&mut LoopContext` 修改当前 Loop 的允许字段，也可以修改本阶段的受控输入，例如 `ModelRequest`、工具调用准备信息或阶段元数据。

前一个扩展提交的修改对后续扩展和 `Phase Handler` 立即可见。扩展可以补充事实、设置准备信息、调整受支持的请求字段，或返回错误终止本阶段。身份、`LoopControl`、错误历史、已结算 Turn 和运行限制不能被扩展直接覆盖。

`Before Waterfall` 完成后，PhaseExecutor 对被修改的阶段输入执行最终校验。Model Request 的请求完整性、模型能力、上下文预算和停止条件必须在请求修改完成后重新检查。

### 7.2 Before Event

`Before Event` 是阶段开始通知。PhaseExecutor 发布阶段标识、`RunId`、`TurnId`、当前输入摘要和当前控制快照，供观测、审计和扩展协调使用。

该事件用于记录阶段即将开始以及本次阶段是否通过前置扩展。事件处理器不能绕过 `Control Check`，不能直接启动下一个 Phase，也不能覆盖 Loop 的权威控制状态。事件处理失败时，PhaseExecutor 记录错误并按阶段错误策略处理，是否继续执行由该阶段协议决定。

### 7.3 Control Check

`Control Check` 在业务 Handler 之前读取 `LoopControl`。检查当前 `RunId` 是否仍有效、Loop 是否已进入 `Interrupting`、取消令牌是否已触发，以及当前阶段是否允许继续执行。

检查通过后才调用 `Phase Handler`。检查失败时不调用 Handler，PhaseExecutor 生成未执行的阶段结果，并把取消或停止事实交给 Finalize。该检查只读取控制状态，不修改 `LoopContext`。

### 7.4 Phase Handler

`Phase Handler` 执行阶段的核心业务：

- `Context Assembly` 读取历史 Turn、Session 数据和扩展事实，生成本轮 `ModelContext`。
- `Model Request` 构建 `ModelRequest`，调用 LLM 的全量或流式接口，保存模型响应和请求提交事实，并生成统一的 `ModelTurnResult`。
- `Tool Execution` 接收已解析的 `ToolCall`，按策略串行或并发执行工具，再按原调用顺序归集 `ToolBatchResult`。

Handler 使用 `&mut LoopContext` 写入阶段产出。并发工具任务使用独立的 `ToolContext` 或局部结果，完成后由 Handler 在主 Loop 任务中归并。Handler 返回错误时，PhaseExecutor 记录错误，保留已经提交的事实，并继续执行后置扩展。

### 7.5 After Waterfall

`After Waterfall` 是阶段完成后的串行扩展链。扩展可以读取 Handler 的成功结果或错误事实，补充 `LoopContext`、归并阶段元数据、生成审计信息，并对允许修改的阶段结果执行后处��。

After 扩展不能把 Handler 的失败改写为成功，也不能清除已经记录的错误、取消或请求提交事实。某个 After 扩展失败时，PhaseExecutor 追加该扩展的错误，继续尝试后续 After 扩展，并保留原始 Handler 结果。

如果 Phase 在 `Control Check` 阶段被阻止，Handler 没有执行，After Waterfall 仍可以接收“未执行”结果，用于清理临时准备数据和记录阶段审计。是否执行 After 扩展由 PhaseExecutor 统一决定。

### 7.6 After Event

`After Event` 是阶段结束通知。PhaseExecutor 发布阶段最终状态、Handler 是否执行、阶段结果摘要、错误列表、请求提交事实和控制快照，供观测、审计和指标模块消费。

该事件发生在 After Waterfall 完成后。事件处理器不能修改已经结算的阶段结果，也不能把失败改写为成功。事件处理失败会追加为阶段错误，并进入后续停止检查。

### 7.7 Stop Check

`Stop Check` 在普通 Phase 完成后读取 `LoopControl` 和阶段结果，判断下一个普通阶段是否允许执行。检查范围包括 Abort、取消令牌、内部停止原因、运行限制和当前阶段是否产生了阻止后续执行的不可恢复错误。

检查通过时，PhaseExecutor 才进入下一个普通 Phase。检查失败时，PhaseExecutor 停止后续普通业务工作并把当前 Turn 交给 Finalize。`Stop Check` 不负责启动下一 Turn，也不直接执行 Loop End。下一 Turn 是否开启由 Turn End 后的 Continuation Waterfall 和 LoopEngine 决定。

### 7.8 普通 Phase 的错误和执行规则

- `Before Waterfall` 错误会阻止 Handler，阶段仍发布结束事实并进入后续结算。
- `Before Event`、`After Event` 或扩展链错误都必须写入 `LoopErrorState`，不能覆盖已有错误。
- Handler 错误发生后，PhaseExecutor 尽力执行 After Waterfall 和 After Event。
- 已经写入 `LoopContext` 的事实不会因为后续扩展失败自动回滚。
- 每个普通 Phase 最多调用一次 Handler。Handler 未执行时必须记录未执行原因。
- 普通 Phase 完成后必须执行 `Stop Check`，该检查只决定当前 Turn 的后续普通阶段是否继续。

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
    ) -> Result<FinalizeReport, FinalizeError>;
}
~~~

Finalize 负责读取并归档当前 Turn 的 `LoopError`，从 `current_turn` 读取模型和工具的已知产出，统计逻辑模型请求次数和已知 Token 用量，记录停止和中断事实，检查运行限制并生成幂等结算标记。Finalize 失败时返回 `FinalizeError`，Loop 仍生成 `complete = false` 的结算报告并禁止续推。

Finalize 不负责自动压缩上下文、启动下一次模型请求、启动工具、持久化 Session 或启动下一个 Loop。

Finalize 不完整时默认禁止续推。

~~~rust
enum TurnResult {
    Completed,
    ModelFailed(ModelRequestError),
    ToolFailed(ToolExecutionError),
    Stopped(StopReason),
    Interrupted,
}

struct TurnReport {
    turn_id: TurnId,
    state: TurnState,
    result: TurnResult,
    finalize: FinalizeReport,
    request_submitted: bool,
    usage: UsageSummary,
    stop_reason: Option<StopReason>,
    errors: Vec<LoopError>,
}

struct FinalizeReport {
    complete: bool,
    errors: Vec<LoopError>,
}

struct FinalizeError {
    reason: String,
}
~~~

## 10. Turn 续推机制

Turn End 后，LoopEngine 调用一次 `ContinuationWaterfall`。Waterfall 按注册顺序检查模块，首个返回 `is_continue = true` 的模块结束 Waterfall。Waterfall 的返回值直接决定是否进入下一 Turn，`continue_reason` 和 `source` 当前只写日志。

~~~text
Turn Finalize
    ↓
Turn End Waterfall
    ↓
Turn End Event
    ↓
归档 TurnReport
    ↓
Continuation Waterfall
    ├── 模块 A 返回 is_continue = false，检查下一个模块
    └── 模块 B 返回 is_continue = true，结束 Waterfall
    ↓
ContinuationResult
    ↓
LoopEngine 检查 Abort、硬停止和运行限制
    ├── is_continue = true → 下一 Turn
    └── is_continue = false → Loop End
~~~

### 10.1 Continuation Waterfall

~~~rust
#[async_trait]
trait ContinuationWaterfall: Send + Sync {
    async fn apply(
        &self,
        ctx: &mut LoopContext,
        report: &TurnReport,
        scope: &ContinuationScope,
    ) -> Result<ContinuationResult, ContinuationWaterfallError>;
}

struct ContinuationResult {
    is_continue: bool,
    continue_reason: Option<String>,
    source: Option<ModuleId>,
}
~~~

Waterfall 按优先级和稳定注册顺序串行执行。每个模块完成后，LoopEngine 才调用下一个模块。模块通过 `&mut LoopContext` 读取并修改当前 Loop 的事实和扩展数据，通过只读的 `TurnReport` 读取本轮结算结果。前一个模块提交的修改对后续模块立即可见，因此多个模块可以按顺序补充事实、准备信息和续推所需的上下文。

第一个返回 `is_continue = true` 的模块结束 Waterfall，后续模块不再调用。该模块在返回前对 `LoopContext` 的修改保留，并由 LoopEngine 根据 `ContinuationResult.is_continue` 决定是否开启下一 Turn。所有模块都返回 `is_continue = false` 时，Waterfall 返回 `is_continue = false`，并将 `continue_reason` 和 `source` 置为 `None`。

`continue_reason` 是模块提供的字符串原因，例如 `context_limit`。`source` 是返回续推结果的模块标识。两者由 LoopEngine 在 Turn End 后写入日志，当前不参与其他业务决策。

LoopEngine 将每次 Waterfall 返回的结果追加到 `continuation_history`，记录当前 `TurnId`、`is_continue`、`continue_reason`、`source` 和最终是否实际开启下一 Turn。

~~~rust
async fn run_continuation_waterfall(
    &self,
    ctx: &mut LoopContext,
    report: &TurnReport,
) -> Result<ContinuationResult, LoopError> {
    for waterfall in self.continuation_waterfalls.snapshot() {
        if self.control.should_stop(ctx.run_id()) {
            return Ok(ContinuationResult {
                is_continue: false,
                continue_reason: None,
                source: None,
            });
        }

        let result = waterfall
            .apply(ctx, report, &self.continuation_scope)
            .await?;
        if result.is_continue {
            return Ok(result);
        }
    }

    Ok(ContinuationResult {
        is_continue: false,
        continue_reason: None,
        source: None,
    })
}
~~~

任一已��用模块返回错误时，当前 Loop 默认进入失败收尾。错误发生前已经写入 `LoopContext` 的修改不会由 Waterfall 自动回滚，LoopEngine 会将该错误记录到 `LoopErrorState`，并禁止本轮续推。需要保证原子性的模块应先在本地构造结果，确认成功后再写入 `LoopContext`。Waterfall 本身不直接改变 Loop 生命周期状态，状态迁移仍由 LoopEngine 根据结果执行。上下文压缩模块、模型错误恢复模块和工具结果模块都可以独立注册为 Waterfall 模块。

### 10.1.1 Waterfall 对 LoopContext 的修改边界

Continuation Waterfall 使用与 CodeAgentCore 串行 Waterfall 相同的执行模型。LoopEngine 在一次 Waterfall 调用期间持有 `LoopContext` 的唯一可变借用，每个模块依次获得该借用并在自己的异步执行完成后归还。模块之间不存在并发写入，也不需要为同一份 `LoopContext` 增加内部锁。

允许模块修改的内容包括当前 Turn 的准备信息、续推相关事实、扩展数据和由模块负责维护的统计字段。身份、`LoopControl` 的权威状态、错误归档入口、已经结算的历史 Turn 和运行限制不能被模块直接覆盖。模块应通过 LoopEngine 提供的受控方法追加错误、记录续推事实或更新受支持的扩展字段。

Waterfall 的串行修改规则如下：

1. 模块 A 的修改在模块 A 返回后对模块 B 可见。
2. 模块返回 `is_continue = true` 后立即短路，后续模块不会看到本次调用机会。
3. 模块返回错误时，已经提交到 `LoopContext` 的修改保留，当前 Loop 进入失败收尾。
4. Waterfall 不负责决定生命周期状态，也不绕过 Abort、硬停止、Finalize 完整性和运行限制检查。

### 10.2 Turn End 后的续推判定

~~~text
Finalize
    ↓
Turn End
    ↓
Continuation Waterfall → ContinuationResult
    ↓
检查 Abort、硬停止和 Finalize 完整性
    ↓
检查 max_turns、max_tokens、max_continuations 等限制
    ↓
is_continue = true 且通过检查 → 开启下一 Turn
is_continue = false 或任一检查失败 → Loop End
~~~

Abort、硬停止和 Finalize 失败优先于 `is_continue = true`。LoopEngine 在 Turn End 后记录 `continue_reason` 和 `source`，再根据 `is_continue` 与运行限制决定是否开启下一 Turn。

## 11. Turn 调度伪代码

~~~rust
async fn run_turn(&self, ctx: &mut LoopContext) -> TurnReport {
    let turn = self.lifecycle.open_turn(ctx);
    ctx.current_turn = Some(TurnState::new(turn.id()));
    ctx.errors.current_turn.clear();

    let execution = async {
        self.lifecycle.start_turn(ctx, &turn).await?;

        let model_context = self.phase_executor
            .execute_context_assembly(ctx)
            .await?;
        ctx.current_turn_mut().record_model_context(model_context.clone());

        let model = self.phase_executor
            .execute_model_request(ctx, model_context)
            .await?;
        ctx.current_turn_mut().record_model_result(model.clone());

        let tools = self.phase_executor
            .execute_tool_execution(ctx, &model.tool_calls)
            .await?;
        ctx.current_turn_mut().record_tool_result(tools.clone());

        Ok::<TurnResult, LoopError>(TurnResult::Completed)
    }.await;

    let result = match execution {
        Ok(result) => result,
        Err(error) => classify_turn_error(error),
    };

    let finalize = match self.finalize.execute(ctx, &turn, &result).await {
        Ok(report) => report,
        Err(error) => {
            ctx.errors.record_finalize_error(&error);
            FinalizeReport {
                complete: false,
                errors: vec![LoopError::from_finalize_error(error)],
            }
        }
    };

    self.lifecycle.end_turn(ctx, &turn, &finalize).await;

    let state = ctx.current_turn.take().expect("current turn was opened");
    let report = TurnReport::from(state, result, finalize);
    ctx.turn_history.push(report.clone());
    report
}
~~~

如果 Model Request 因上下文超限失败，Tool Execution 不执行，但 Finalize 仍然执行。Continuation Waterfall 在 Turn End 后根据 TurnReport 返回 `ContinuationResult`，LoopEngine 根据 `is_continue` 决定是否再次执行 Context Assembly。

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

停止检查点包括 Turn Start Waterfall 后、每个普通 Phase 开始前、Before 扩展后、Phase Handler 返回后、After 扩展后、模型真正提交前、Finalize 后、Turn End Waterfall 后、Turn End Event 后，以及 ContinuationWaterfall 每个模块调用前。

~~~rust
struct LoopLimits {
    max_turns: Option<u32>,
    max_tokens: Option<u64>,
    max_tool_calls: Option<u32>,
    max_duration: Option<Duration>,
    max_continuations: Option<u32>,
}
~~~

`max_turns` 统计已经开启的 Turn，`max_continuations` 统计已经实际开启的续推 Turn。`max_tool_calls` 按原始 ToolCall 数量累计，包含并发批次中的每个调用。`max_tokens` 按 Finalize 已知的输入和输出 Token 累计，Usage 未知时默认禁止下一次模型请求。`max_duration` 从 Run 开始计时，覆盖模型请求、工具执行、用户反馈等待和清理等待，超时通过取消令牌触发协作停止。

上下文超限后的续推开启新 Turn，计入 `max_turns` 和 `max_continuations`。新一轮的上下文压缩计入运行时间，重新提交模型请求时仍需检查模型请求预算。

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
}

struct LoopSnapshot {
    status: LoopStatus,
}

enum AbortResult {
    Accepted,
    AlreadyInterrupting,
    NotRunning,
}
~~~

| 方法 | 调用语义 |
|---|---|
| `LoopFactory::create(input)` | 根据 `LoopInput` 创建绑定到指定 `RunId` 的 LoopHandle。该调用只准备本次 Run，不初始化运行中的 `LoopContext`，也不启动业务执行。 |
| `LoopHandle::run_id()` | 返回该句柄绑定的 `RunId`。 |
| `LoopHandle::status()` | 读取当前 Loop 状态快照。该快照只用于 Runtime 观测和派生 `AgentStatus`，不能作为 Run 已安全退出的证明。 |
| `LoopHandle::run()` | 执行本次 Run，完成 `Loop End` 后返回 `LoopReport`。 |
| `LoopHandle::abort()` | 对该句柄绑定且已进入执行的 Run 请求中断，返回受理结果。Loop 在 `Interrupting` 中等待并行清理，再执行 `Loop End`。调用方通过 `run()` 的完成结果等待退出。 |

LoopEngine 内部根据运行限制、续推判定、阶段错误和控制检查登记停止原因。登记后的停止状态由后续停止检查点读取，决定是否开启下一 Turn，并进入收尾。

每个 `LoopHandle` 只允许成功调用一次 `run()`。重复调用属于句柄使用错误。Runtime 对尚未进入 Loop 的 Pending Run 只触发 `LoopInput.cancel`，不调用 `abort()`；Loop 在 `run()` 启动前检查令牌并直接结束启动流程。进入执行后，Runtime 同时触发取消令牌并调用 `abort()`。`abort()` 只确认请求是否受理，不能替代 `run()` 返回的 `LoopReport`。

### 14.2 Runtime 调用边界

Runtime Supervisor 负责创建 Loop、绑定 SessionId/AgentInstanceId/SubmissionId/RunId、传入同一个 AgentContext 和取消令牌、等待 LoopReport，并根据安全退出结果决定是否允许 AgentInstance 继续调度 Follow-up。Runtime 只消费 `LoopReport`，不构造、不读取 `LoopContext`，不重新判断 `LoopOutcome`。

Loop 不知道 Runtime 的 Follow-up FIFO，也不直接启动下一个 Loop。

#### 14.2.1 Runtime 启动 Loop

```mermaid
sequenceDiagram
    participant R as Runtime Supervisor
    participant F as LoopFactory
    participant L as LoopHandle
    participant E as LoopEngine
    participant S as Runtime 状态协调器

    R->>S: 预留 RunSlot，创建 RunId 和取消令牌
    R->>F: create(LoopInput)
    F-->>R: LoopHandle
    R->>L: run()
    L->>E: 初始化 LoopContext
    E->>E: Loop Start，进入 Running
    E->>E: 执行多个 Turn
    E->>E: Loop End，生成 LoopReport
    E-->>L: 返回 LoopReport
    L-->>R: 完成结果
    R->>S: 校验 run_id，折算 RunReport，依据 safe_exit 决定 Follow-up
```

Runtime 在 `create` 前完成 `RunId`、`SubmissionId`、`AgentContext` 和取消令牌的绑定。`create` 只准备 Loop，不启动业务执行。`run()` 是唯一的执行入口。Runtime 通过 `run()` 返回的 `LoopReport` 完成 Run 结算，并依据 `run_id`、`cleanup` 和报告完整性确认安全退出。

#### 14.2.2 Runtime 中断 Loop

```mermaid
sequenceDiagram
    participant H as Host
    participant R as Runtime Supervisor
    participant L as LoopHandle
    participant C as LoopControl
    participant E as LoopEngine
    participant P as 清理监听器
    participant S as Runtime 状态协调器

    H->>R: abort(session_id / run_id)
    R->>S: 校验目标 Run，登记 Abort 意图
    R->>L: 触发 LoopInput.cancel
    R->>L: abort()
    L->>C: 原子切换 Running → Interrupting
    C->>C: 触发当前 Run 的取消令牌
    C-->>R: AbortResult::Accepted
    E->>E: 当前操作协作取消，完成 Finalize 和 Turn End
    E->>P: ctx.parallel(cleanup)
    P-->>E: 所有清理监听器返回
    E->>E: 汇总 CleanupReport，执行 Loop End
    E-->>L: 返回 Interrupted LoopReport
    L-->>R: 完成结果
    R->>S: 确认安全退出，回收 RunSlot
```

`abort()` 的返回只确认中断请求已受理。Runtime 继续等待同一个 `run()` 任务结束。Loop 在 `Interrupting` 状态下不开启新的 Turn。清理监听器全部返回后才执行 `Loop End`，Runtime 以 `run()` 正常返回、报告 `run_id` 匹配且 `cleanup.safe_to_release` 为真的结果作为 Run 回收条件。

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

struct CleanupReport {
    complete: bool,
    safe_to_release: bool,
    errors: Vec<LoopError>,
}

enum LoopOutcome {
    Completed,
    Stopped(StopReason),
    Interrupted,
    Failed(LoopError),
}
~~~

LoopReport::Completed 表示这个 Loop 正常结束，不表示 Runtime 必然结束整个 Execution。Runtime 仍可以根据 Follow-up 队列启动下一个 Loop。

结果映射如下：正常完成且没有停止事实时为 `Completed`。达到预算、没有续推请求或收到内部停止请求时为 `Stopped`。Abort 受理后为 `Interrupted`。阶段、Finalize 或 Loop End 发生不可恢复错误时为 `Failed`。Runtime 只有在 `cleanup.safe_to_release = true` 时才回收 RunSlot。

`LoopReport.turns` 由 `LoopContext.turn_history` 按 `TurnId` 顺序生成 `TurnSummary`，不重新读取已经释放的当前 Turn。

## 16. 关键不变量

1. 一个 Loop 只对应一个 RunId。
2. 一个 Loop 内可以有多个 Turn。
3. 一个 Turn 只有一次 Finalize。
4. Turn Start Waterfall 和 Turn Start Event 在普通 Phase 之前各执行一次。
5. Turn End Waterfall 和 Turn End Event 在 Finalize 之后各执行一次。
6. Model Response Parsing 不作为独立 Phase。
7. Context Assembly、Model Request、Tool Execution 使用完整 Phase 协议。
8. Finalize 使用独立结算协议。
9. Model Request 失败也必须进入 Finalize。
10. 上下文超限等业务原因由外部模块通过 Continuation Waterfall 返回 `ContinuationResult`。
11. Continuation Waterfall 返回 `ContinuationResult`，Turn End 事件完成后由 LoopEngine 根据 `is_continue` 决定是否开启下一 Turn。
12. Steering 完全不属于 Loop。
13. AgentInstance Follow-up 与 Loop Turn Continuation 分层处理。
14. Abort 和硬停止优先于任何续推。
15. Finalize 不完整时禁止继续下一 Turn。
16. 旧 Run 的迟到结果不能修改新 Run。
17. Loop 只输出 LoopReport，不负责 Execution 终态。

## 17. 验收测试

| 场景 | 预期 |
|---|---|
| 正常多 Turn | 三个 Phase 按顺序执行，每 Turn 一次 Finalize |
| 续推结果跨 Turn 记录 | Turn 1 的 `ContinuationResult` 追加到历史，Turn 2 重新执行 Waterfall。Turn 2 返回 `is_continue = false` 时自然结束 |
| 首个续推请求结束 Waterfall | 模块 A 返回 `false`，模块 B 返回 `true`，模块 C 跳过。Turn End 后根据 `is_continue` 开启下一 Turn |
| Model Request 成功且无 ToolCall | Tool Execution 空执行，进入 Finalize |
| Model Request 上下文超限 | 不执行 Tool，Finalize 后由 Waterfall 返回 `is_continue`，Turn End 后决定是否进入下一 Turn |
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

Context 超限时，当前 Turn 先由 Finalize 结算，Continuation Waterfall 消费该事实并返回 `ContinuationResult`。LoopEngine 根据 `is_continue` 决定是否启动下一 Turn，并记录 `continue_reason` 与 `source` 日志。Runtime 负责更高层的 AgentInstance、Follow-up、Abort 和 Session 关系管理。Steering 独立成模块，不进入 Loop 的上下文、队列、Phase 或生命周期协议。

