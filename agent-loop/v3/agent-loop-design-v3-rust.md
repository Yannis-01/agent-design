# Agent Loop 核心架构设计 V3.0

> 版本：V3.0 · Rust 修订版 · 状态：待评审 · 范围：Agent Loop 执行引擎

## 1. 设计目标

本文定义 Agent Loop 的执行协议、模块边界、扩展机制及运行控制要求，作为工程实现与技术评审的基线。LoopEngine 负责调度，PhaseHandler 负责阶段业务，LoopContext 负责共享运行数据。

- Loop 仅负责调度、生命周期和执行控制，不承担具体模型、工具、审批或持久化业务。
- LoopContext 保存运行过程中所需的全部数据结构，本版暂不展开具体字段。
- Turn 对应一次逻辑模型请求及其后续处理；请求前停止的 Turn 标记为未完成。传输层重试不必新建 Turn。
- 固定五阶段，每阶段前后提供 Waterfall 和 Event，允许修改 LoopContext；每阶段结束后检查停止。
- 模型请求前仅拉取一次 Steer，支持中断、并发工具及用户反馈等待状态。

## 2. 整体架构与模块职责

```mermaid
flowchart TD
    A[Agent Runtime] --> L[LoopEngine]
    L --> P[PhaseExecutor]
    L --> C[LoopControl]
    L --> S[SteerService]
    L --> F[Finalizer]
    L --> X[LoopContext]
    P --> H[Waterfall / EventBus]
    P --> B[Context Assembly]
    P --> M[Model Request]
    P --> R[Response Parsing]
    P --> T[Tool Execution]
    P --> E[Settlement]
    B --> CB[Context Builder]
    M --> MS[Model Service]
    R --> RP[Response Parser]
    T --> TE[Tool Executor]
    E --> SS[Session / State Service]
    TE --> CS[Concurrent Scheduler]
    TE --> AB[Action Broker]
    AB -.->|Ask / Reply| H
    H -.-> SM[LoopStateMachine]
    C --> SM
```

| 模块 | 职责 |
|---|---|
| LoopEngine | 固定阶段调度、Turn 生命周期、续跑判断 |
| LoopContext | 共享运行数据 |
| PhaseExecutor | 统一前后扩展、异常及阶段控制 |
| LoopControl | 停止、中断与取消信号 |
| LoopStateMachine | 运行状态及 Action 事件归约 |
| SteerService | 消费干预消息 |
| ToolExecutor | 工具调度、并发、取消与结果归集 |
| ActionBroker | 用户反馈请求及恢复 |
| Finalizer | 必要一致性收尾 |

## 3. Loop、Turn 与五阶段执行协议

Loop 是一次完整运行的生命周期；Turn 是一次逻辑模型请求及其后续处理的执行单元；Phase 是 Turn 内固定的调度边界。每个 Loop 可以包含多个 Turn，但同一 Loop 不允许并发执行多个 Turn。

| Phase | 职责 | 逻辑输出 |
|---|---|---|
| Context Assembly | 装配系统指令、历史、可用工具及模型配置 | Model Context |
| Model Request | 基于最新上下文生成最终请求并调用模型 | Raw Response |
| Response Parsing | 解析文本、Reasoning、ToolCall、StopReason、Usage | Parsed Response |
| Tool Execution | 调用独立 Tool Executor 并发执行工具 | ToolResults |
| Settlement | 保存消息和工具结果、更新统计与业务状态 | 已结算 Turn |

所有数据通过 LoopContext 传递。Response Parsing 不执行工具；Tool Execution 不负责解析模型协议。无 ToolCall 时仍进入 Tool Execution，保留前后扩展点，默认 Handler 空执行。

```mermaid
flowchart TD
    A[Loop Start] --> B[Turn Start]
    B --> C[Context Assembly]
    C --> C1{Stop Check}
    C1 -->|继续| D[Pull Steer]
    D --> D1{Stop Check}
    D1 -->|继续| E[Model Request]
    E --> E1{Stop Check}
    E1 -->|继续| F[Response Parsing]
    F --> F1{Stop Check}
    F1 -->|继续| G[Tool Execution]
    G --> G1{Stop Check}
    G1 -->|继续| H[Settlement]
    H --> H1{Stop Check}
    H1 -->|继续| I[Turn End]
    I --> J{Continuation Check}
    J -->|继续| B
    J -->|结束| Z[Finalize]
    C1 -->|停止| K[必要 Turn 收尾]
    D1 -->|停止| K
    E1 -->|停止| K
    F1 -->|停止| K
    G1 -->|停止| K
    H1 -->|停止| K
    K --> Z
    Z --> Y[Loop End]
```

提前停止时跳过剩余常规阶段，执行必要 Turn 收尾及 Loop Finalize。

## 4. LoopContext

运行周期共享上下文，供阶段与扩展点读取、修改。主调度任务拥有 LoopContext，串行阶段通过 `&mut LoopContext` 修改；并发工具使用局部上下文及受控变更通道，状态机与取消控制采用独立的线程安全句柄。具体字段、序列化结构和 Session 投影方案留待后续设计。生命周期 ID、停止请求、状态机等控制性不变量通过受控接口修改，而非任意覆盖。

## 5. PhaseExecutor 与扩展机制

每个阶段必须由 PhaseExecutor 统一执行，不允许 Handler 自行绕过扩展管线。标准执行顺序：

```text
Before Waterfall → Before Event → Control Check → Handler
    → After Waterfall → After Event → Stop Check
```

后置扩展获得 completed / failed / interrupted / skipped 等执行结果，即使前置或 Handler 失败也尽力触发后置通知。未进入的阶段不必发出正常生命周期事件。失败不得被后置监听器无意吞掉；必要清理走独立路径。

### 20 个标准阶段扩展点

| Phase | Before Waterfall | Before Event | After Waterfall | After Event |
|---|---|---|---|---|
| context | `context:before` | `context/start` | `context:after` | `context/end` |
| model | `model:before` | `model/start` | `model:after` | `model/end` |
| response-parsing | `response-parsing:before` | `response-parsing/start` | `response-parsing:after` | `response-parsing/end` |
| tool-execution | `tool-execution:before` | `tool-execution/start` | `tool-execution:after` | `tool-execution/end` |
| settlement | `settlement:before` | `settlement/start` | `settlement:after` | `settlement/end` |

Waterfall 按优先级及稳定注册顺序串行执行，等待完成，允许修改 LoopContext。可变生命周期事件也串行等待；遥测事件采用只读快照，不影响主流程。支持作用域隔离、注销和 Handler 替换。普通插件不得任意改变固定阶段顺序。

Loop/Turn 层另外提供适用的 before-start、start、before-end、end、stopping、error、interrupt、finalize 等生命周期扩展点。

## 6. 状态机

```mermaid
stateDiagram-v2
    [*] --> IDLE
    IDLE --> RUNNING: start
    RUNNING --> REQUIRE_ACTION: first ask
    REQUIRE_ACTION --> REQUIRE_ACTION: additional ask / partial reply
    REQUIRE_ACTION --> RUNNING: all actions resolved
    RUNNING --> STOPPING: stop / completed
    REQUIRE_ACTION --> STOPPING: stop
    RUNNING --> INTERRUPTING: interrupt
    REQUIRE_ACTION --> INTERRUPTING: interrupt
    RUNNING --> FAILING: error
    REQUIRE_ACTION --> FAILING: error
    STOPPING --> FINALIZING
    INTERRUPTING --> FINALIZING
    FAILING --> FINALIZING
    FINALIZING --> IDLE
```

Status 与 Phase 正交。等待用户反馈时 Phase 仍为 TOOL_EXECUTION；Reply 后继续原调用，不重跑阶段。正常完成也进入收尾。停止或收尾状态不得被迟到的 Reply 恢复为 RUNNING。

## 7. 用户反馈机制（Ask / Reply）

Tool 模块拥有用户交互完整生命周期；Loop 不负责 Ask 的业务含义、等待异步反馈、审批结果或执行恢复，只订阅事件感知状态。

```mermaid
sequenceDiagram
    participant L as Loop
    participant T as Tool Executor / Tool
    participant A as ActionBroker
    participant S as LoopStateMachine
    participant U as User
    L->>T: execute_batch
    T->>A: ask(request)
    A->>S: action/ask
    S->>S: RUNNING → REQUIRE_ACTION
    A->>U: 请求反馈
    U->>A: reply(action_id, value)
    A->>S: action/reply
    S->>S: 全部解决后恢复 RUNNING
    A-->>T: 唤醒原异步任务
    T-->>L: ToolResults
```

ActionBroker 支持 ask(request, options)、reply(action_id, value)、cancel、cancel_by_scope；scope 包括 loop_id、turn_id、tool_call_id，支持取消令牌与超时。

事件：`action/ask`、`action/reply`、`action/cancel`、`action/timeout`。

每个 Ask 有唯一 action_id，最终只有一个终态。状态机按当前运行 ID 过滤事件，使用 PendingActionTracker（`HashSet<ActionId>`），首个 Ask 进入 REQUIRE_ACTION，最后一个待处理 Action 结束后恢复 RUNNING。事件按可靠顺序归约，重复及过期事件不得污染状态。生命周期订阅先于工具启动，并在收尾结束后释放。

REQUIRE_ACTION 表示存在待反馈请求，而非全局暂停。其他工具仍可继续执行。

## 8. 工具并发执行

独立 Tool 模块负责工具查找、参数校验、前后钩子、权限、调度、并发限制、取消、资源冲突和结果归集。

```mermaid
flowchart TD
    A[Tool Batch Preparation] --> B[Concurrent Scheduler]
    B --> T1[Tool A]
    B --> T2[Tool B]
    B --> T3[Tool C]
    T2 <--> Q[ActionBroker / User]
    T1 --> J[Completion Barrier]
    T2 --> J
    T3 --> J
    J --> R[按原始 ToolCall 顺序归集]
    R --> S[LoopContext]
```

- 默认有界并发；支持 parallel、exclusive、resource_keys 等策略。共享资源冲突的操作串行化，具体并发数通过配置决定。
- 每个 ToolCall 独立执行，允许独立 Ask/Reply。批次等待所有工具达到可确认的终态，或在取消预算耗尽后明确记录结果未知；采用全量结果归集语义（逐个收集 `Result`，不因单个失败提前返回），不因一个工具失败提前放弃其他工具。
- 实时事件可按实际完成顺序发送；最终结果按原始 ToolCall 顺序归集。
- 工具状态包括 completed、failed、rejected、cancelled、skipped、outcome_unknown。不得因取消而丢弃已经产生的结果；不可取消的外部操作不得被误判为已停止。
- 工具业务执行使用独立 ToolContext，LoopContext 共享修改通过串行状态变更提交。不得持有共享状态锁等待用户反馈或长时间 I/O。
- 工具级扩展可包括 `tool:before`、`tool/start`、`tool/progress`、`tool:after`、`tool/end`；批次级扩展由 Tool 模块负责。

## 9. Steering 队列消费

每个 Turn 仅在 Context Assembly 完成后、Model Request 前拉取一次 Steer 队列，不重新执行整个 Context Assembly。

```text
Pull Steer → Stop Check → model:before → model/start
    → Control Check → Build Final Request → LLM
```

最终请求必须包含本次已拉取消息，并重新进行必要的 Token Budget 校验。Pull 之后到达的消息进入下一 Turn。待发送消息采用领取/确认机制，未提交的消息不得丢失；请求提交结果不确定时须记录不确定性，避免盲目重放。

`steer(message)` 不隐式取消当前操作；`interrupt()` 单独发起中断；组合行为由 Runtime 明确调度。

## 10. 停止、中断与续跑控制

每个阶段前置扩展之后检查控制状态，每个阶段后置扩展之后检查停止；Pull Steer 后也检查。

主动停止与自然完成分开：自然完成仅在 Settlement 和 Turn End 后判断。

| 停止模式 | 语义 |
|---|---|
| graceful | 完成当前安全边界后停止；对未解决 Ask 定义有界退出策略 |
| interrupt | 协作式取消当前操作并保留必要状态 |
| abort | 尽快取消执行，仍须必要清理 |

停止等级：abort > interrupt > graceful，允许升级，不允许普通插件清除其他插件的停止请求。interrupt / abort 触发 CancellationToken，取消模型、待调度工具、活动工具及等待反馈。协作式取消不保证外部操作立即停止或回滚。

续跑默认条件：存在待消费 Steering、工具结果需要模型继续处理，或者插件明确请求续跑。自然结束前触发 `loop/stopping`，允许插件补充续跑输入后重新检查。主动停止优先。Runtime 应协调空闲转换与队列唤醒，避免停止边界丢失新消息。

## 11. Settlement 与 Finalize

Settlement 是正常 Turn 的业务结算；Finalize 是停止、异常、中断和正常结束均需执行的必要一致性收尾。

若模型已生成 ToolCall 但工具未启动、工具已启动但结果未知，应区别记录；不要盲目重试有副作用的工具。消息历史需要保持协议一致性。

Finalize 幂等，使用独立、有时间预算的清理 CancellationToken，保存已知结果、取消未解决交互、释放资源，不执行新的业务工具或模型请求。Turn End 应区分完成与提前终止；关键未提交数据在关闭持久化边界前完成必要收尾。后置扩展如修改已结算状态，需通过明确的补充提交机制保存。

## 12. Rust 核心接口与调度骨架

以下采用 Rust 风格伪代码，省略生命周期标注、具体错误类型、依赖装配和部分类型定义。异步运行时以 Tokio 为参考，取消令牌可采用 `tokio_util::sync::CancellationToken`，但不要求所有模块绑定特定运行时。

### 12.1 阶段、状态与控制接口

```rust
#[derive(Clone, Copy, PartialEq, Eq)]
enum LoopPhase {
    ContextAssembly,
    ModelRequest,
    ResponseParsing,
    ToolExecution,
    Settlement,
}

#[derive(Clone, Copy, PartialEq, Eq)]
enum LoopStatus {
    Idle,
    Running,
    RequireAction,
    Stopping,
    Interrupting,
    Failing,
    Finalizing,
}

enum PhaseOutcome {
    Completed,
    Failed(LoopError),
    Interrupted,
    Skipped,
}

#[derive(Clone, Copy, PartialEq, Eq, PartialOrd, Ord)]
enum StopMode {
    Graceful,
    Interrupt,
    Abort,
}

struct StopRequest {
    mode: StopMode,
    reason: String,
}

impl LoopControl {
    fn is_stop_requested(&self) -> bool { /* ... */ }
    fn request_stop(&self, request: StopRequest) { /* ... */ }
    fn interrupt(&self, reason: &str) { /* ... */ }
    fn abort(&self, reason: &str) { /* ... */ }
    fn cancellation_token(&self) -> CancellationToken { /* ... */ }
}
```

状态枚举采用 Rust 的 PascalCase 命名，对外协议可继续使用 `running`、`require_action` 等稳定字符串。LoopControl 通过内部同步机制实现线程安全的停止请求升级；外部调用者可持有独立的 `Arc<LoopControl>`，无需借用或锁住整个 LoopContext 即可中断当前操作。

### 12.2 PhaseHandler 与扩展接口

```rust
// async_trait 用于支持动态分发；也可采用静态分发。
#[async_trait]
trait PhaseHandler: Send + Sync {
    async fn execute(&self, ctx: &mut LoopContext)
        -> Result<(), LoopError>;
}

type PhaseHandlers = HashMap<LoopPhase, Arc<dyn PhaseHandler>>;

#[async_trait]
trait WaterfallHook: Send + Sync {
    async fn apply(&self, ctx: &mut LoopContext, meta: &PhaseMeta)
        -> Result<(), LoopError>;
}

#[async_trait]
trait LifecycleListener: Send + Sync {
    async fn on_event(&self, ctx: &mut LoopContext, event: &LoopEvent)
        -> Result<(), LoopError>;
}
```

`LoopPhase` 作为 HashMap 键时还需实现 `Hash`。主调度任务独占 `&mut LoopContext`，按顺序交给阶段与扩展点，不将整个可变借用分发给多个并发任务。工具内部使用独立 ToolContext；需要修改共享运行数据时通过消息或局部变更集交由单一写入者处理。

### 12.3 PhaseExecutor

```rust
async fn execute_phase(
    &self,
    phase: LoopPhase,
    handler: &dyn PhaseHandler,
    ctx: &mut LoopContext,
) -> PhaseOutcome {
    // 内部捕获 Result，确保失败时仍执行后置扩展。
    let result = async {
        self.hooks.before(phase, ctx).await?;
        self.events.start(phase, ctx).await?;

        if ctx.control.is_stop_requested() {
            return Ok(PhaseOutcome::Skipped);
        }

        handler.execute(ctx).await?;
        Ok(PhaseOutcome::Completed)
    }.await;

    let outcome = classify_result(result, ctx);

    // 两个后置扩展均尽力执行，保留原始错误。
    let after_hook = self.hooks.after(phase, ctx, &outcome).await;
    let after_event = self.events.end(phase, ctx, &outcome).await;

    merge_outcome(outcome, after_hook, after_event)
}
```

`classify_result` 根据明确的取消错误与业务错误区分 Interrupted 和 Failed，不能仅凭取消令牌已触发就覆盖真实业务失败。Stop Check 由 LoopEngine 在阶段返回后统一执行。

### 12.4 LoopEngine 固定调度骨架

```rust
const TURN_PIPELINE: [LoopPhase; 5] = [
    LoopPhase::ContextAssembly,
    LoopPhase::ModelRequest,
    LoopPhase::ResponseParsing,
    LoopPhase::ToolExecution,
    LoopPhase::Settlement,
];

impl LoopEngine {
    async fn run(&self, ctx: &mut LoopContext) -> Result<(), LoopError> {
        // 单运行约束、状态订阅及初始化资源由生命周期管理。
        let run_result = async {
            self.lifecycle.start_loop(ctx).await?;

            while !ctx.control.is_stop_requested() {
                self.lifecycle.start_turn(ctx).await?;

                let turn_result = self.run_turn(ctx).await;

                // 正常或异常均进行 Turn 收尾，再关闭 Turn 边界。
                let end_result = self.lifecycle
                    .end_turn(ctx, &turn_result).await;
                let completed = merge_turn_result(turn_result, end_result)?;

                if !completed || ctx.control.is_stop_requested() {
                    break;
                }

                if !self.policy.should_continue(ctx).await? {
                    self.lifecycle.stopping(ctx).await?;
                    if ctx.control.is_stop_requested()
                        || !self.policy.should_continue(ctx).await? {
                        break;
                    }
                }
            }
            Ok(())
        }.await;

        // Rust 没有 finally；显式归集错误并依次执行收尾。
        let error_result = self.lifecycle.report_error_if_any(ctx, &run_result).await;
        let finalize_result = self.finalizer.finalize(ctx).await;
        let end_result = self.lifecycle.end_loop(ctx).await;
        merge_run_results(run_result, error_result, finalize_result, end_result)
    }

    async fn run_turn(&self, ctx: &mut LoopContext) -> Result<bool, LoopError> {
        for phase in TURN_PIPELINE {
            if ctx.control.is_stop_requested() {
                return Ok(false);
            }

            if phase == LoopPhase::ModelRequest {
                self.steering.pull_into(ctx).await?;
                if ctx.control.is_stop_requested() {
                    return Ok(false);
                }
            }

            let outcome = self.executor.execute(
                phase, self.handlers[&phase].as_ref(), ctx
            ).await;

            match outcome {
                PhaseOutcome::Completed => {},
                PhaseOutcome::Failed(err) => return Err(err),
                PhaseOutcome::Interrupted | PhaseOutcome::Skipped => return Ok(false),
            }

            // 最后一个阶段成功意味着 Turn 已正常结算，
            // 即使此时收到停止请求，也不应标记为未完成。
            if phase == LoopPhase::Settlement {
                return Ok(true);
            }
            if ctx.control.is_stop_requested() {
                return Ok(false);
            }
        }
        Ok(false)
    }
}
```

`run_turn` 返回值表示是否完成正常结算，而不是是否允许续跑。外层在 Turn End 后统一检查停止并判断续跑。生命周期接口需要支持部分初始化失败后的幂等清理。错误归集函数保留主错误和收尾错误。以上显式收尾适用于正常返回及 `Result` 错误；直接丢弃运行 Future 或强制终止任务不能保证异步收尾，因此 Runtime 应发出取消令牌并等待运行任务退出，而非直接销毁任务。

### 12.5 工具并发与用户反馈的 Rust 表达

```rust
// ToolExecutor 内部：每个工具拥有独立的执行上下文。
async fn execute_batch(&self, calls: Vec<ToolCall>, scope: ToolScope,
                       token: CancellationToken) -> Vec<ToolExecutionResult> {
    // scheduler 负责并发额度、资源锁、取消及异常归一化。
    let mut jobs = self.scheduler.submit_batch(calls, scope, token);
    let mut results = Vec::new();

    while let Some((index, result)) = jobs.next().await {
        results.push((index, result));
    }

    results.sort_by_key(|(index, _)| *index);
    results.into_iter().map(|(_, result)| result).collect()
}

// Tool 内部：反馈等待由 ActionBroker 提供。
let reply = actions.ask(request, scope, token.clone()).await?;
// 根据 reply 决定是否继续当前工具业务。
```

调度器可以基于 `FuturesUnordered` 或 Tokio `JoinSet` 与 `Semaphore` 实现；每个调用应有一个结果槽位，包括未启动、失败和结果未知的调用。ActionBroker 可用 `oneshot` 通道传递反馈，通过取消令牌和超时结束等待。状态机使用 `HashSet<ActionId>` 跟踪未解决请求，由独立的同步归约器或事件任务更新；Ask/Reply 不依赖正在被工具阶段独占的 `&mut LoopContext`，避免等待死锁。并发工具的局部结果或变更通过通道交给批次协调者，必要时在等待期间消费，最终由主调度任务归并。

这些代码为架构伪代码，尚未编译或运行测试；具体调度、事件可靠性和持久化接口仍待实现。

## 13. 模块目录

```text
agent-runtime/
├── Cargo.toml
└── src/
    ├── lib.rs
    ├── loop_engine/
    │   ├── mod.rs
    │   ├── engine.rs
    │   ├── context.rs
    │   ├── control.rs
    │   ├── state_machine.rs
    │   ├── pending_action_tracker.rs
    │   ├── continuation_policy.rs
    │   ├── phase/
    │   │   ├── mod.rs
    │   │   ├── executor.rs
    │   │   ├── context_assembly.rs
    │   │   ├── model_request.rs
    │   │   ├── response_parsing.rs
    │   │   ├── tool_execution.rs
    │   │   └── settlement.rs
    │   └── lifecycle/
    │       ├── mod.rs
    │       └── finalizer.rs
    ├── model/
    │   ├── mod.rs
    │   ├── service.rs
    │   └── response_parser.rs
    ├── tools/
    │   ├── mod.rs
    │   ├── registry.rs
    │   ├── executor.rs
    │   ├── scheduler/
    │   └── action/
    │       ├── mod.rs
    │       ├── broker.rs
    │       └── events.rs
    ├── extensions/
    │   ├── mod.rs
    │   ├── waterfall.rs
    │   ├── event_bus.rs
    │   └── context_mutation.rs
    └── steering/
        ├── mod.rs
        └── queue.rs
```

## 14. 架构验收与测试建议

- [ ] 五个阶段按固定顺序执行，前后扩展点可修改上下文。
- [ ] 每个阶段之后均可停止，解析后停止不得调用工具。
- [ ] Steering 在请求前仅领取一次，未发送消息可恢复。
- [ ] 多工具并发 Ask 时，部分 Reply 不恢复 RUNNING；全部解决才恢复。
- [ ] 一个工具等待反馈不阻塞其他兼容工具，批次结果保持原始顺序。
- [ ] 中断期间 Ask 被取消，迟到 Reply 不改变停止状态。
- [ ] 无 ToolCall 仍走空工具阶段与正常结算。
- [ ] 工具失败、不可取消及持久化失败均有明确结果；必要清理可重入且幂等。
- [ ] 正常结束边界与新 Steering 到达竞争时不丢任务。

## 15. 待评审与待细化事项

主执行链路、状态感知链路、停止控制链路彼此解耦。本版确立五阶段、统一扩展协议、模型前 Pull Steer、并发工具及 REQUIRE_ACTION 状态机。

| 待细化项 | 评审范围 |
|---|---|
| LoopContext | 具体字段与数据生命周期 |
| Scheduler | 资源锁策略、等待反馈期间的并发额度 |
| ActionBroker | 请求协议、反馈校验与事件可靠性 |
| Session | 持久化边界、恢复与幂等策略 |
| 运行预算 | 超时、并发上限与取消预算默认值 |

本文定义架构与接口约束；示例代码为设计骨架，尚未经过运行测试。
