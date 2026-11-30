# Agent Loop 最终版设计 V5.0

> Rust 风格架构设计。本文只定义 Loop 模块。Steering、Follow-up、Session 编排和 AgentRuntime 由外部模块负责。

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
| ContinuationExtension | 决定是否进入下一 Turn |
| LoopHandle | Runtime 调用的受控接口 |

## 4. Loop 状态

~~~text
Idle → Running → Interrupting → Idle
             └──────────────→ Idle
~~~

~~~rust
enum LoopStatus {
    Idle,
    Running,
    Interrupting,
}
~~~

Idle 表示没有活动 Loop，或当前 Loop 已完成必要清理。Running 包含正常执行、等待工具、自然收尾和等待续推决策。Interrupting 表示 Runtime 已受理 Abort，正在取消和收尾。

工具等待用户反馈时，Loop 仍为 Running。RequireAction 是 Runtime 或 ActionProjection 的派生视图，不属于 Loop 状态。

~~~rust
trait LoopHandle {
    fn run_id(&self) -> RunId;
    fn status(&self) -> LoopSnapshot;
    async fn run(&self) -> LoopReport;
    async fn abort(&self) -> AbortResult;
    async fn request_stop(&self, reason: StopReason);
}
~~~

abort 只表示中断请求已受理。Runtime 通过 run 的完成结果确认 Loop 已退出。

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

## 10. Turn 续推扩展

Turn 续推扩展决定当前 Turn 结算后是否再次执行 Turn。

~~~text
Model Request
    ↓
上下文超过模型限制
    ↓
Finalize 记录失败
    ↓
ContextCompactionExtension
    ↓
压缩上下文
    ↓
下一 Turn 重新执行 Context Assembly
    ↓
重新请求模型
~~~

这仍然是同一个 Loop 和同一个 RunId。它不是 Runtime Follow-up，也不是新 Loop。

~~~rust
#[async_trait]
trait TurnContinuationExtension: Send + Sync {
    async fn decide(
        &self,
        ctx: &mut LoopContext,
        report: &TurnReport,
        scope: &ContinuationScope,
    ) -> Result<ContinuationDecision, ContinuationError>;
}
~~~

~~~rust
enum ContinuationDecision {
    Continue {
        preparation: TurnPreparation,
    },
    Stop {
        reason: LoopStopReason,
    },
}

struct TurnPreparation {
    reason: ContinuationReason,
    context_update: ContextUpdate,
    retry_policy: RetryPolicy,
}

enum ContinuationReason {
    ContextCompaction,
    RecoverableModelFailure,
    ToolResultRequiresAnotherTurn,
    ExtensionRequested,
}
~~~

### 10.1 上下文超限扩展

~~~rust
struct ContextCompactionExtension;

#[async_trait]
impl TurnContinuationExtension for ContextCompactionExtension {
    async fn decide(
        &self,
        ctx: &mut LoopContext,
        report: &TurnReport,
        scope: &ContinuationScope,
    ) -> Result<ContinuationDecision, ContinuationError> {
        match report.result {
            TurnResult::ModelFailed(
                ModelRequestError::ContextLimitExceeded(info)
            ) => {
                let update = compact_context(ctx, info, scope).await?;

                Ok(ContinuationDecision::Continue {
                    preparation: TurnPreparation {
                        reason: ContinuationReason::ContextCompaction,
                        context_update: update,
                        retry_policy: RetryPolicy::CountAsNewTurn,
                    },
                })
            }
            _ => Ok(ContinuationDecision::Stop {
                reason: LoopStopReason::NoContinuation,
            }),
        }
    }
}
~~~

续推规则：

1. 当前 Turn 必须先完成 Finalize
2. 当前失败必须真实记录
3. 扩展只能根据 TurnReport 决策
4. 扩展可以准备下一 Turn 的上下文
5. 下一 Turn 重新执行 Context Assembly
6. 下一 Turn 重新执行 Model Request
7. 每次续推都产生新的 TurnId
8. 续推次数和模型请求次数受到限制
9. 扩展不能清除 abort 或硬停止
10. 续推失败时结束 Loop

### 10.2 多扩展决策

~~~rust
trait ContinuationChain: Send + Sync {
    async fn decide(
        &self,
        ctx: &mut LoopContext,
        report: &TurnReport,
    ) -> Result<ContinuationDecision, ContinuationError>;
}
~~~

推荐优先级：

1. Abort 和硬停止检查
2. 上下文超限恢复
3. 可恢复模型错误
4. 工具结果驱动续推
5. 业务扩展续推
6. 默认停止

只有一个扩展可以提交 Continue。每次 Continue 记录触发原因、来源扩展、TurnId、续推次数、上下文变更摘要和使用的预算。

## 11. Loop 主循环

~~~rust
async fn run(
    &self,
    mut ctx: LoopContext,
) -> Result<LoopReport, LoopError> {
    let guard = self.control.begin_run(ctx.run_id())?;
    self.lifecycle.start_loop(&mut ctx).await?;

    loop {
        if self.control.should_stop(ctx.run_id()) {
            break;
        }

        let report = self.run_turn(&mut ctx).await;

        if self.control.should_stop(ctx.run_id()) {
            break;
        }

        if !report.finalize.is_complete() {
            self.control.request_stop(
                ctx.run_id(),
                StopReason::FinalizeFailed,
            );
            break;
        }

        let decision = self.continuation
            .decide(&mut ctx, &report)
            .await?;

        match decision {
            ContinuationDecision::Stop { reason } => {
                self.control.request_stop(ctx.run_id(), reason);
                break;
            }
            ContinuationDecision::Continue { preparation } => {
                self.check_continuation_budget(&ctx)?;
                self.apply_preparation(&mut ctx, preparation).await?;
                continue;
            }
        }
    }

    let cleanup = self.lifecycle.end_loop(&mut ctx).await;
    let report = LoopReport::from_context(ctx, cleanup);

    self.control.finish_run(guard, report.clone());
    Ok(report)
}
~~~

任何 Abort、硬预算耗尽或 Finalize 失败都优先于 Continue。Loop 不能在停止流程中再次调用续推扩展。

## 12. Turn 调度伪代码

~~~rust
async fn run_turn(&self, ctx: &mut LoopContext) -> TurnReport {
    let turn = self.lifecycle.open_turn(ctx);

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

如果 Model Request 因上下文超限失败，Tool Execution 不执行，但 Finalize 仍然执行。续推扩展在 Finalize 之后压缩上下文，下一 Turn 再次执行 Context Assembly。

## 13. 工具并发边界

ToolExecutor 属于外部工具模块，Loop 只负责调用 ToolExecutionHandler。工具结果按原始 ToolCall 顺序归集，并区分 Completed、Failed、Rejected、Cancelled、Skipped 和 OutcomeUnknown。

工具等待用户反馈时：

- 不改变 Loop 状态
- 不占用线程
- ActionService 负责 Ask/Reply
- 其他兼容工具可以继续执行
- Abort 由 Runtime 取消信号传递给工具服务
- 无法确认外部副作用时记录 OutcomeUnknown

## 14. 停止、Abort 和运行限制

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

上下文超限后的压缩和重试属于新的 Turn，因此计入 max_turns、max_continuations、运行时间和后续模型请求预算。

Abort 后不允许 Continue。内部停止请求不能被扩展清除。模型请求提交后，即使传输失败，也要依据提交事实记录逻辑请求次数。

## 15. Loop 与 Runtime 接口契约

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
~~~

Runtime Supervisor 负责创建 Loop、绑定 SessionId/AgentInstanceId/SubmissionId/RunId、传入同一个 AgentContext 和取消令牌、等待 LoopReport，并根据 LoopReport 决定是否启动 AgentInstance 级 Follow-up。

Loop 不知道 Runtime 的 Follow-up FIFO，也不直接启动下一个 Loop。

## 16. LoopReport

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

## 17. 关键不变量

1. 一个 Loop 只对应一个 RunId。
2. 一个 Loop 内可以有多个 Turn。
3. 一个 Turn 只有一次 Finalize。
4. Model Response Parsing 不作为独立 Phase。
5. Context Assembly、Model Request、Tool Execution 使用完整 Phase 协议。
6. Finalize 使用独立结算协议。
7. Model Request 失败也必须进入 Finalize。
8. 上下文超限后的压缩通过续推扩展完成。
9. 续推扩展只能准备下一 Turn，不能启动另一个 Loop。
10. Steering 完全不属于 Loop。
11. AgentInstance Follow-up 与 Loop Turn Continuation 分层处理。
12. Abort 和硬停止优先于任何续推。
13. Finalize 不完整时禁止继续下一 Turn。
14. 旧 Run 的迟到结果不能修改新 Run。
15. Loop 只输出 LoopReport，不负责 Execution 终态。

## 18. 验收测试

| 场景 | 预期 |
|---|---|
| 正常多 Turn | 三个 Phase 按顺序执行，每 Turn 一次 Finalize |
| Model Request 成功且无 ToolCall | Tool Execution 空执行，进入 Finalize |
| Model Request 上下文超限 | 不执行 Tool，Finalize 后压缩并进入下一 Turn |
| 上下文压缩失败 | 当前 Loop Failed，不无限重试 |
| 续推次数耗尽 | 不再 Continue，输出停止结果 |
| Finalize 归并失败 | 保留错误，禁止续推 |
| Abort 与续推竞争 | Abort 胜出，不启动下一 Turn |
| max_turns 达到 | 不再提交模型请求 |
| 工具等待反馈 | Loop 保持 Running，Action 由外部服务管理 |
| 工具并发失败 | 所有结果槽位归集，按原始顺序返回 |
| 旧 Run 迟到结果 | 被 Runtime Supervisor 丢弃或记录为过期 |
| Runtime Follow-up | 新建 RunId 和新的 Loop |
| Steering 输入 | 由独立模块处理，Loop 不出现 Steering API |

## 19. 最终结论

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

Context 超限时，当前 Turn 先由 Finalize 结算，再由 TurnContinuationExtension 压缩上下文并启动下一 Turn。Runtime 负责更高层的 AgentInstance、Follow-up、Abort 和 Session 关系管理。Steering 独立成模块，不进入 Loop 的上下文、队列、Phase 或生命周期协议。

