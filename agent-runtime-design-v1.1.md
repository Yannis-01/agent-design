# AgentRuntime 详细设计 V1.1

> Rust 风格设计 · 独立模块 · 内存运行 · 架构评审稿
>
> 本文只设计 AgentRuntime。执行引擎内部结构、执行阶段、模型调用、工具执行、Steer 消费、ContinuationPolicy、上下文装配与持久化均不在本文范围内。对执行引擎仅定义 Runtime 所需的最小接入契约。

## 1. 定位与设计决策

AgentRuntime 是一个 Agent 的运行管理入口。它接受外部输入，维护当前任务链，调度后续输入，提供中断、状态查询、等待和事件通知，并监督运行资源的生命周期。

本版延续前一版的任务链语义，并将以下尚未由用户逐项确认的细节作为建议默认值：

| 决策 | V1.1 建议默认值 |
|---|---|
| 并发模型 | 一个 Runtime 同时最多一个活动 Execution、一个活动执行实例 |
| 忙碌时普通 submit | 加入当前 Execution 的 Followup FIFO |
| 显式 Followup | 可指定 ExecutionId，过期目标直接拒绝 |
| Abort 范围 | 中断整个 Execution，包括当前运行和未执行 Followup |
| 正常完成后的 Followup | 每条输入启动一次新的运行，使用新的 RunId |
| 非正常结束 | 默认终止任务链，不自动调度剩余 Followup |
| 状态协调 | 单写者 Coordinator，不复制一套原子生命周期状态机 |
| 生命周期 | 进程内；不提供跨进程恢复或 exactly-once 保证 |
| Action | 可选的外部事实聚合；不作为互斥生命周期状态 |
| Shutdown | Graceful 排空已接受输入；AbortActive 取消活动任务链 |

本文不假设一个 Runtime 必然等于一个 Session。建议由创建方绑定稳定的 Agent/Session scope；同一共享 Session 若允许多个 Runtime，互斥或并发写入协议由上层资源所有者保证。

## 2. 模块架构

```mermaid
flowchart TD
    C[Application / Host] --> H[RuntimeHandle / Public API]
    H --> Q[Bounded command mailbox]
    Q --> CO[RuntimeCoordinator]
    subgraph R[AgentRuntime]
      CO --> S[RuntimeState]
      S --> E[Active Execution]
      E --> F[FollowupQueue]
      E --> A[ActiveRunSlot]
      CO --> M[TaskSupervisor]
      CO --> P[Snapshot / Event Publisher]
      CO --> J[Completion Registry]
      CO --> G[Optional Action Projection]
    end
    M --> AD[Execution Adapter]
    AD -->|Ready / Started / Exited| CO
    P --> C
    J --> C
```

| 组件 | 具体职责 | 所有权 |
|---|---|---|
| AgentRuntime | 构造、启动协调任务、管理整体关闭 | Runtime 所有者 |
| RuntimeHandle | 可克隆的对外调用句柄 | 调用方 |
| RuntimeCoordinator | 命令受理、任务链推进、终态提交 | 单一协调任务 |
| RuntimeState | 所有权威业务状态 | Coordinator 独占 |
| Execution | 当前任务链、输入、Followup、报告 | RuntimeState |
| TaskSupervisor | 创建、启动、监督、回收运行任务 | Runtime |
| CompletionRegistry | 指定任务链的完成通知与有限历史 | Runtime |
| SnapshotPublisher | 只读快照、单调版本 | Runtime |
| EventPublisher | 非阻塞生命周期通知 | Runtime |
| ActionProjection | 可选的待反馈事实投影 | Runtime |

ExecutionManager、FollowupQueue 不必独立成为异步 Service；第一版可作为 Coordinator 内部结构和普通方法。Supervisor 只管理任务所有权与退出证明，不拥有业务状态迁移权。

建议 crate 布局：

```text
agent-runtime/src/
  lib.rs             # 公共导出
  runtime.rs         # Runtime 所有者与构造
  handle.rs          # RuntimeHandle API
  coordinator.rs     # 命令处理和状态推进
  state.rs           # RuntimeState / Execution / RunSlot
  followup.rs        # FIFO 与输入校验
  supervisor.rs      # 运行任务监督
  adapter.rs         # 外部执行接入契约
  completion.rs      # 完成句柄与历史索引
  events.rs          # 快照和事件
  action.rs          # 可选投影
  error.rs
  config.rs
```

## 3. 对象、标识与生命周期

```mermaid
flowchart TD
    R[RuntimeId] --> E1[ExecutionId A]
    R --> E2[ExecutionId B]
    E1 --> S1[Submission 1] --> L1[RunId 1]
    E1 --> S2[Submission 2 / Followup] --> L2[RunId 2]
    E2 --> S3[Submission 3] --> L3[RunId 3]
    L1 -. 完全退出后 .-> L2
    E1 -. 终结后 .-> E2
```

| 标识 | 语义 |
|---|---|
| RuntimeId | 一个长期存在的 Runtime 实例 |
| ExecutionId | 一条外部任务链，包含初始提交及被归入该链的 Followup |
| SubmissionId | 每次输入的受理和处理标识 |
| RunId | 每条输入对应的一次实际运行尝试；与底层运行标识一致，不另造第二个同义 ID |
| RequestKey | 可选客户端幂等键，不等于 SubmissionId |

ExecutionId 不是 SessionId，不代表永久会话，也不是底层 RunId。若未来不需要任务链语义，可以另行简化，但 V1.1 保留该概念以提供整链 abort/wait。

每条被接受的 Submission 必须可追踪到最终结果；当前版本不自动重试，因此一条 Submission 至多对应一个 RunId。一个 Execution 可包含多条 Submission。RunId 在派发创建任务之前由 Coordinator 分配，以便拒绝过期回调。

## 4. 公共接口与受理契约

以下代码为 Rust 风格伪代码；省略 derive、具体 async trait 写法及通道类型细节。不是可直接编译的实现。

```rust
#[derive(Clone)]
struct RuntimeHandle {
    id: RuntimeId,
    commands: CommandSender,
    snapshots: watch::Receiver<RuntimeSnapshot>,
    events: EventSource,
}

impl RuntimeHandle {
    async fn submit(&self, req: SubmitRequest)
        -> Result<SubmitReceipt, SubmitError>;

    async fn abort(&self, target: ExecutionId)
        -> Result<AbortReceipt, RuntimeError>;

    fn status(&self) -> RuntimeSnapshot;

    async fn wait(&self, target: ExecutionId)
        -> Result<Arc<ExecutionReport>, WaitError>;

    fn subscribe_status(&self) -> StatusReceiver;
    fn subscribe_events(&self) -> EventReceiver;

    async fn shutdown(&self, mode: ShutdownMode)
        -> Result<ShutdownReport, RuntimeError>;
}

struct SubmitRequest {
    input: AgentInput,
    mode: SubmitMode,
    request_key: Option<RequestKey>,
}

enum SubmitMode {
    Auto,                    // Idle: 新链；Busy: 当前链 Followup
    NewExecution,            // 仅 Idle 时允许，不隐式创建第二条队列
    Followup(ExecutionId),   // 必须匹配活动链
}

struct SubmitReceipt {
    execution_id: ExecutionId,
    submission_id: SubmissionId,
    disposition: SubmitDisposition,
    execution: ExecutionHandle,
    submission: SubmissionHandle,
}

enum SubmitDisposition {
    AcceptedForStart,         // 已受理，尚不保证实际启动成功
    Queued { sequence: u64, position_at_accept: usize },
}
```

`submit` 返回的是受理结果，不是模型响应，也不是运行已启动的承诺。使用 AcceptedForStart 替代上一版 Started，避免创建失败或启动失败时语义不一致。调用方可通过 receipt 等待整链或单条输入的结果。

`abort` 必须绑定 ExecutionId。若 UI 提供“中断当前任务”按钮，应先读取快照获得目标 ID 再提交；不能把读取和实际 Abort 时的当前任务混为一谈。

```rust
enum AbortDisposition { Accepted, AlreadyAborting, AlreadyFinished }
struct AbortReceipt { execution_id: ExecutionId, disposition: AbortDisposition }

impl ExecutionHandle {
    async fn wait(&self) -> Result<Arc<ExecutionReport>, WaitError>;
}
impl SubmissionHandle {
    async fn wait(&self) -> Result<Arc<SubmissionReport>, WaitError>;
}
```

未知 ID 与已过期历史应明确返回 NotFoundOrExpired。持有 receipt 中完成句柄的调用方不受历史索引淘汰影响。Wait 被取消只取消等待者，不取消任务。

### 4.1 Submit 路由矩阵

| Runtime | Auto | NewExecution | Followup(id) |
|---|---|---|---|
| Idle / Open | 创建新 Execution | 创建新 Execution | 拒绝 StaleExecution |
| Busy / Open，活动链可入队 | 加入当前链 | 拒绝 Busy | ID 匹配则入队，否则拒绝 |
| Busy / Open，活动链 Aborting | 拒绝 ExecutionClosing | 拒绝 Busy | 拒绝 ExecutionClosing 或 StaleExecution |
| Closing / Closed / Faulted | 拒绝 | 拒绝 | 拒绝 |

已排队的普通输入不会自动变成其他输入类型。Auto 归属以 Coordinator 受理时的活动链为准；需要严格绑定任务链的调用方应使用 Followup(id)。

### 4.2 受理与幂等

受理线性化点是 Coordinator 成功插入初始 Submission 或 FIFO 条目并记录其完成句柄的时刻。调用方收到超时、断连或取消等待，不代表命令一定没有受理。

提供 request_key 时，在同一 Runtime 的保留窗口内，同键同内容返回原 receipt；同键不同内容（含目标和 mode）返回 Conflict。重试先查幂等记录，再执行当前状态路由。幂等记录与受理状态同一次提交；不能先发 reply 再建立记录。拒绝受理的请求不占用成功幂等键。默认不承诺进程重启后去重；记录淘汰后不能保证识别旧重试。无 request_key 的重复提交视为不同输入。

## 5. 状态模型

不把 Runtime 状态、Execution 状态、运行阶段与 Action 混成一个枚举。Runtime 开关状态与是否忙碌分离，避免 Shutdown 期间出现“已关闭但仍运行”的矛盾。

```rust
enum RuntimeLifecycle { Open, Closing, Closed, Faulted }
enum Activity { Idle, Busy }
enum ExecutionPhase { Starting, Running, Finishing, Aborting }
enum ExecutionOutcome { Completed, Interrupted, Failed, Stopped }
```

RuntimeLifecycle 是资源接收/关闭状态；Activity 从 active_execution 是否存在派生。ExecutionPhase 仅用于活动任务链，终态存入 ExecutionReport，不再留在 active_execution。Finishing 用于上一运行已退出、等待必要交接/结算的边界，不意味着已经发布整链完成。若没有异步交接，它只是一次同步迁移，不要求对外观察到。

```mermaid
stateDiagram-v2
    [*] --> Open
    Open --> Closing: shutdown accepted
    Closing --> Closed: all owned tasks reclaimed
    Open --> Faulted: supervision invariant lost
    Closing --> Faulted: unsafe cleanup / supervisor failure
    Faulted --> Closing: explicit recovery shutdown
    Closed --> [*]
```

```mermaid
stateDiagram-v2
    [*] --> Starting: first submit accepted
    Starting --> Running: start committed
    Running --> Finishing: run exited safely
    Finishing --> Starting: normal result + next followup
    Finishing --> Completed: normal result + empty queue
    Finishing --> Stopped: non-normal stop
    Finishing --> Failed: execution or handoff failure
    Starting --> Failed: create or start failure after cleanup
    Starting --> Aborting: abort accepted
    Running --> Aborting: abort accepted
    Finishing --> Aborting: abort accepted before terminal commit
    Aborting --> Interrupted: owned work reclaimed
    Completed --> [*]
    Stopped --> [*]
    Failed --> [*]
    Interrupted --> [*]
```

Starting 包含创建、准备和启动门禁；Running 表示启动许可已提交，不保证业务处理已经取得进展。运行是否已经退出，以受监督任务的退出证明为准。Aborting 表示中断意图已经受理，不代表退出完成。

不需要独立的 Execution.Queued：本版没有第二条等待启动的 Execution，只有 Submission 排队。也不需要把 Followup 调度建成永久状态：它是 Finishing 后的短事务。

## 6. 核心数据结构

```rust
struct RuntimeState {
    id: RuntimeId,
    lifecycle: RuntimeLifecycle,
    active: Option<Execution>,
    version: u64,
    event_seq: u64,
    shutdown: Option<ShutdownRequest>,
    completions: CompletionRegistry,
    dedup: DedupRegistry,
}

struct Execution {
    id: ExecutionId,
    phase: ExecutionPhase,
    cancel: CancellationToken,     // 整条任务链的取消信号
    current: Option<RunSlot>,
    followups: VecDeque<Submission>,
    next_sequence: u64,
    accepted_count: usize,
    ingress_open: bool,
    abort: Option<AbortFact>,
    report: ExecutionReportBuilder,
    completion: CompletionWriter<ExecutionReport>,
}

struct Submission {
    id: SubmissionId,
    sequence: u64,
    input: AgentInput,
    accepted_at: Instant,
    completion: CompletionWriter<SubmissionReport>,
}

struct RunSlot {
    id: RunId,
    submission: Submission,
    cancel: CancellationToken,     // Execution token 的 child token
    stage: RunStage,
    task_id: TaskId,
}

enum RunStage { Preparing, StartGranted, Reclaiming }
```

`RunSlot` 在实际创建之前先占位，确保创建中 Abort 有明确目标。Execution 生命周期状态只由 Coordinator 修改，不额外引入可被外部直接写入的 AtomicExecutionState。CancellationToken 是跨任务传递的取消信号，不是第二套权威状态机。

输入可使用 Arc 或移动所有权，避免大消息重复复制。Supervisor 持有实际 JoinHandle；RuntimeState 持有 TaskId 及业务归属。完成句柄是可重复读取的终态槽（例如 watch<Option<Arc<T>>>），而非只能被一个等待者消费的 oneshot。

## 7. Coordinator 与并发协调

### 7.1 单写者原则

所有会影响生命周期的事实统一进入 Coordinator：Submit、Abort、运行准备完成、运行退出、Shutdown。Action 和遥测不应堵塞这些控制消息。Coordinator 的处理函数不等待外部 I/O，不执行插件回调，不等待完整运行任务结束。

推荐实现为 Tokio 异步任务。公共命令使用有界 mailbox；受监督任务的 Ready/Exit 使用独立的控制结果通道或 JoinSet，保证终态消息不被用户输入挤掉。两类通道均需有明确生命周期，不能依赖可丢失的 broadcast 驱动任务回收。终态通道容量可按受监督任务数设计；实际任务数量受限。状态事件另走非阻塞通知通道。

```rust
enum Command {
    Submit(SubmitRequest, Reply<SubmitReceipt, SubmitError>),
    Abort(ExecutionId, Reply<AbortReceipt, RuntimeError>),
    LookupCompletion(ExecutionId, Reply<ExecutionHandle, WaitError>),
    Shutdown(ShutdownMode, Reply<ShutdownReport, RuntimeError>),
}

enum WorkerNotice {
    Ready { execution: ExecutionId, run: RunId, task: TaskId,
            permit: StartPermitSender },
    Exited { execution: ExecutionId, run: RunId, task: TaskId,
             result: WorkerExit },
}

async fn coordinator(mut c: Coordinator) {
    loop {
        let event = c.next_event().await; // mailbox + supervisor notices
        c.reduce(event);                 // 短同步事务，生成 effect
        c.publish_committed_state();     // 快照、完成槽、事件按约定发布
        c.dispatch_effects();            // 非阻塞派发，失败必须回流
        if c.shutdown_complete() { break; }
    }
}
```

`next_event` 对公共命令、内部终态和退出信号提供公平或有界优先级。不能让高频 Submit 饿死退出回收，也不能让高频 Action 事件饿死 Abort。可对 Action 状态使用合并快照。

### 7.2 线性化点

| 操作 | 权威提交点 |
|---|---|
| Submit | 插入输入、记录完成句柄及幂等记录 |
| Abort | 记录 AbortFact、关闭 Followup 入口、触发取消信号 |
| Start | 匹配 RunSlot 后发放唯一启动许可 |
| Run Exit | 接收并验证受监督任务的安全退出证明，记录结果 |
| Execution Finish | 原子判断队列及终止条件、移除活动链并写入终态 |
| Shutdown | 改变 RuntimeLifecycle 并关闭公共输入入口 |

“先发生”以这些提交点为准，不以 worker 完成的墙钟时间或客户端发包时间为准。所有外部调用可在多线程并发，但上述业务迁移保持串行。对于 Abort，取消信号应在返回 Accepted 之前触发；若 worker 在收到信号前已提交某个不可撤销操作，不能声称该操作没有发生。

## 8. 外部执行接入契约（仅接口）

Runtime 不需要知道执行实现的任何内部结构。通过一个适配器负责准备、启动、取消与安全退出即可。

```rust
struct RunRequest {
    runtime_id: RuntimeId,
    execution_id: ExecutionId,
    submission_id: SubmissionId,
    run_id: RunId,
    input: AgentInput,
    cancel: CancellationToken,
}

#[async_trait]
trait ExecutionAdapter: Send + Sync {
    async fn prepare(&self, req: RunRequest)
        -> Result<Box<dyn PreparedRun>, PrepareError>;
}

#[async_trait]
trait PreparedRun: Send {
    async fn execute(self: Box<Self>, cancel: CancellationToken)
        -> RunExit;
    async fn dispose(self: Box<Self>) -> CleanupResult;
}

struct RunExit {
    outcome: RunOutcome,
    cleanup: CleanupResult,
    report: OpaqueRunReport,
}

enum RunOutcome { Completed, Interrupted, Stopped(StopReason), Failed(RunError) }
enum CleanupResult { Safe, IsolatedWithWarnings(Vec<Error>), Unsafe(Error) }
```

约束：

- prepare 不启动业务执行；准备过程可取消或有界退出，失败时负责其已分配资源。
- PreparedRun 只有收到 Coordinator 的一次性启动许可才可 execute；许可发放前取消时走 dispose。
- 适配器使用同一个 RunId 与运行取消信号；现有 LoopFactory/LoopHandle 可在适配器内部桥接，不修改其内部设计。
- execute 返回前应完成本次运行必要的收尾及结果交接；只有安全退出或已可靠隔离才能启动下一运行。
- `Completed` 明确表示可正常推进 Followup；其他结果默认终止任务链。若要把某类 Stopped 视为可续接，应由明确配置决定，而非一概视为成功。
- Runtime 不负责保存执行上下文；若共享 Session 的下一次运行依赖前次结果可见性，适配器的安全退出契约必须覆盖此交接。具体持久化仍归外部服务。

## 9. 首次提交与任务监督

```mermaid
sequenceDiagram
    participant U as Caller
    participant C as Coordinator
    participant W as Supervisor/Worker
    U->>C: Submit
    C->>C: 创建 Execution、Submission、RunSlot
    C-->>U: AcceptedForStart + handles
    C->>W: prepare(request)
    W-->>C: Ready(run_id, permit)
    C->>C: 校验 ID、取消意图及启动资格
    C-->>W: Grant 或 Deny
    W->>W: execute 或 dispose
    W-->>C: Exited（含清理与结果）
    C->>C: 归档、调度 Followup 或提交终态
```

核心事务：

```rust
fn accept_submit(&mut self, req: SubmitRequest) -> Result<SubmitReceipt, SubmitError> {
    if let Some(old) = self.dedup.lookup_matching(&req)? { return Ok(old); }
    self.require_open()?;
    let target = self.resolve_submit_mode(&req.mode)?;
    self.check_capacity(&target, &req.input)?;

    let (submission, receipt) = self.make_submission(target, req)?;
    match target {
        Target::New => {
            self.install_execution(receipt.execution_id);
            self.reserve_run_and_enqueue_effect(submission); // Starting + RunSlot
        }
        Target::Existing(id) => self.enqueue_followup(id, submission),
    }
    self.record_accepted(&receipt); // same transaction
    Ok(receipt)
}
```

reserve_run_and_enqueue_effect 只占位并安排 Supervisor 创建任务，不等待 prepare。启动派发失败转换为受监督的失败结果，不得留下永久 Starting。提交成功的输入即使创建失败也拥有 SubmissionReport。

```rust
async fn worker(req: RunRequest, adapter: Arc<dyn ExecutionAdapter>, notices: NoticeSink)
    -> WorkerExit
{
    let prepared = match adapter.prepare(req.clone()).await {
        Ok(p) => p,
        Err(e) => return WorkerExit::prepare_failed(e),
    };
    let (grant, decision) = start_permit_channel();
    if notices.ready(req.ids(), grant).is_err() {
        return WorkerExit::not_started(prepared.dispose().await);
    }
    let allowed = select_grant_or_cancel(decision, req.cancel.clone()).await;
    if !allowed || req.cancel.is_cancelled() {
        return WorkerExit::not_started(prepared.dispose().await);
    }
    WorkerExit::from_run(prepared.execute(req.cancel).await)
}
```

Supervisor 通过 join 得到 WorkerExit，或将 panic/异常退出转换成失败事实；不能只依靠 worker 最后一行主动发送完成事件，否则 panic 会造成任务永不回收。Supervisor 应管理创建、准备、清理的截止时间与失败升级。对于不可安全取消的外部操作，必须等待退出或由适配器提供隔离证明；不得通过直接丢弃 Future 伪造安全完成。若既无法确认退出也无法隔离，进入 Faulted 并禁止启动新任务。

## 10. Followup 具体设计

### 10.1 队列与所有权

FollowupQueue 为 Execution 私有的有界 VecDeque<Submission>，只由 Coordinator 写入。sequence 在同一任务链内按受理顺序递增。每个 Submission 都有独立 ID 与结果句柄。队列容量不含当前活动输入，但任务链总受理数和输入字节数也应受限，避免连续补充造成无界任务链与报告内存增长。

Followup 不需要独立线程、轮询任务或每次入队就唤醒新的执行实例。队列由当前运行安全退出事件推进。

### 10.2 运行结束后的调度

```mermaid
flowchart TD
    A[Worker Exited] --> B{匹配当前 RunSlot?}
    B -->|否| X[忽略业务推进 / 监督者回收旧资源]
    B -->|是| C[归档结果与清理事实]
    C --> D{安全退出?}
    D -->|否| F[Faulted / 禁止新运行]
    D -->|是| E{已受理 Abort?}
    E -->|是| I[终结任务链 Interrupted]
    E -->|否| H{Outcome 可正常续接?}
    H -->|否| J[终结任务链 Stopped / Failed / Interrupted]
    H -->|是| K{Followup 非空?}
    K -->|是| L[取队首并占位新 RunId]
    K -->|否| M[关闭入口并提交 Completed]
    L --> N[派发准备任务]
```

```rust
fn on_exited(&mut self, ids: RunIdentity, exit: WorkerExit) {
    if !self.matches_active_slot(ids) { self.audit_stale_exit(ids); return; }
    if !exit.cleanup_safe() {
        self.enter_faulted_and_seal(exit);
        return; // 禁止将未知退出标记为已完成或 Idle
    }
    self.archive_and_resolve_submission(exit);
    if self.active_is_aborting() {
        self.finish_execution(Interrupted);
    } else if let Some(outcome) = self.non_continuable_outcome() {
        self.finish_execution(outcome);
    } else if let Some(next) = self.pop_followup() {
        self.reserve_run_and_enqueue_effect(next);
    } else {
        self.finish_execution(Completed);
    }
}
```

上例假设 WorkerExit 已包括必要交接；若交接需要额外异步任务，进入 Finishing，回传带 RunId 的交接结果后再执行同样的事务。

最后一次空队列检查、任务链 Seal、终态提交必须在同一 Coordinator 事务内完成；不在空检查后 await。若 Auto Submit 在终态提交前被受理，则归入原链；在终态后受理则创建新链。显式 Followup(old_id) 在终态后始终拒绝。出队后输入移动到 RunSlot，不因 prepare 失败而消失。

### 10.3 未执行输入处理

| 终止原因 | 当前 Submission | 队列中未执行 Submission |
|---|---|---|
| 正常完成 | Completed | 继续 FIFO |
| Abort | 按实际事实报告；未启动则 CancelledBeforeStart | CancelledBeforeStart(ExecutionAborted) |
| 非正常 Stop | Stopped | NotExecuted(PreviousRunStopped) |
| 失败 | Failed | NotExecuted(PreviousRunFailed) |
| 安全隔离但有警告 | 按实际结果并附警告 | 依 Outcome 决定 |
| 无安全退出证明 | 暂不宣告已完成；报告 Faulted 风险 | NotExecuted(RuntimeFaulted) |

默认不把取消/失败的条目自动迁移到新 Execution，也不静默重新执行。终态报告保存完整的 SubmissionId 与原因；是否保存原始输入内容应遵守数据保留配置。

## 11. Abort 详细协议

### 11.1 实现

```rust
fn abort(&mut self, target: ExecutionId) -> Result<AbortReceipt, RuntimeError> {
    if self.completions.is_terminal(target) { return Ok(already_finished(target)); }
    let e = self.active_for_mut(target)?;
    if e.abort.is_some() { return Ok(already_aborting(target)); }
    e.abort = Some(AbortFact::now());
    e.phase = ExecutionPhase::Aborting;
    e.ingress_open = false;
    e.cancel.cancel();
    self.resolve_pending_as_cancelled(target);
    Ok(accepted(target))
}
```

Abort 不需要当前运行句柄已存在：Execution token 在首次受理时就创建，子 token 在 RunSlot 占位时创建。适配器负责将信号桥接到实际执行取消。Abort 后不再发放新的启动许可。已发放许可的运行属于已启动或启动竞争窗口，仍需通过协作取消与退出证明收尾。

### 11.2 创建期间 Abort

```mermaid
sequenceDiagram
    participant U as Caller
    participant C as Coordinator
    participant W as Worker
    C->>W: prepare
    U->>C: abort(execution_id)
    C->>C: Aborting + seal + cancel token
    C-->>U: Accepted
    W-->>C: Ready (若准备仍返回成功)
    C-->>W: Deny
    W->>W: dispose prepared resources
    W-->>C: safe exit
    C->>C: Commit Interrupted
```

### 11.3 Finish 与 Abort 竞争

| 顺序 | 结果 |
|---|---|
| Abort 先于整链终态提交 | 整链 Interrupted；已完成的单条 Submission 仍保留真实 Completed |
| 整链终态先提交 | Abort 返回 AlreadyFinished |
| 上一 Run 已退出且下一 Run 已占位，随后 Abort | 整链 Aborting，新 Run 未获许可则不得启动 |
| 旧 Execution Abort 延迟到新链 | 按目标 ID 拒绝或返回旧链已结束，不影响新链 |
| Abort 与运行失败同时发生 | 若 Abort 已受理，整链主结果 Interrupted，真实错误另行保留 |
| Abort 后无法安全回收 | Faulted；不得伪造 Interrupted 已完成或允许下一次运行 |

Abort 的 Accepted 是控制请求确认。等待退出使用 ExecutionHandle.wait。取消不保证撤销已经发生的外部副作用。

## 12. 结果、等待与快照

```rust
struct ExecutionReport {
    execution_id: ExecutionId,
    outcome: ExecutionOutcome,
    submissions: Vec<SubmissionReport>,
    abort: Option<AbortFact>,
    errors: Vec<ErrorRecord>,
    finished_at: Instant,
}

struct SubmissionReport {
    submission_id: SubmissionId,
    run_id: Option<RunId>,
    outcome: SubmissionOutcome,
    run_report: Option<OpaqueRunReport>,
    errors: Vec<ErrorRecord>,
}

enum SubmissionOutcome {
    Completed, Stopped, Interrupted, Failed,
    CancelledBeforeStart, NotExecuted(NotExecutedReason),
}

struct RuntimeSnapshot {
    runtime_id: RuntimeId,
    lifecycle: RuntimeLifecycle,
    activity: Activity,
    execution: Option<ExecutionView>,
    version: u64,
}

struct ExecutionView {
    id: ExecutionId,
    phase: ExecutionPhase,
    active_run_id: Option<RunId>,
    current_submission_id: Option<SubmissionId>,
    queued_followups: usize,
    pending_actions: Option<usize>, // None = 未启用或暂不可确认
}
```

完成槽应在终态提交后可重复读取，注册与完成不能出现 lost wakeup。`wait(id)` 通过 Coordinator 或线程安全索引获取完成句柄，不阻塞 Coordinator。历史索引采用有界 TTL/LRU，活动 Execution 永不被淘汰；已持有的句柄继续有效。报告及历史保留需受条目数和字节数限制。

终态发布顺序建议：同步提交权威状态与报告索引 → 发布最新快照 → resolve 完成槽 → 发布生命周期事件 → 回复相关 API。它们不是跨通道的原子广播；订阅者以 version/ID 校验，不能要求所有通道同时到达。快照允许合并中间状态，故不保证观察到短暂 Starting/Finishing。

## 13. Action 可选状态聚合

ActionService 是外部服务，负责交互请求、回复匹配和取消；Runtime 不定义其内部协议。Runtime 只在需要对外展示时启用 ActionProjection，按当前 RunId 查询或订阅待反馈事实。

- 有待反馈 Action 时，ExecutionPhase 仍可为 Running；不增加 RequireAction 生命周期状态。
- 若产品需要展示 RequireAction，可由视图派生 `pending_actions > 0`，优先展示 Aborting/Closing 等控制状态；此派生值不参与调度。
- 待反馈数量来自权威 ActionService 快照，不单纯依靠 Ask/Reply 事件增减计数（避免漏事件、重复事件）。
- 订阅建立时读取带 revision 的快照并从相应 revision 接续；若服务不支持可靠接续，使用定期/事件触发全量重查并标记未知或陈旧状态。
- 忽略不匹配活动 RunId 的状态更新；旧 Action 事件可作为历史事件保留，不修改当前投影。
- Abort 信号由适配器/服务解除等待；Runtime 不直接修改交互请求结果。Reply 可由 Host 直接调用 ActionService，不强行加入 Runtime 核心 API。

## 14. 事件与扩展边界

```rust
struct EventEnvelope {
    runtime_id: RuntimeId,
    event_seq: u64,
    state_version: u64,
    execution_id: Option<ExecutionId>,
    run_id: Option<RunId>,
    submission_id: Option<SubmissionId>,
    event: RuntimeEvent,
}

enum RuntimeEvent {
    SubmissionAccepted, FollowupQueued, ExecutionStarted,
    RunStarting, RunStartGranted, RunExited,
    AbortAccepted, SubmissionFinished, ExecutionFinished,
    ActionChanged, RuntimeClosing, RuntimeClosed, RuntimeFaulted,
}
```

State version 对已提交的状态更新单调递增；event_seq 对事件单调递增，两者用途不同。事件可采用有界 broadcast，慢订阅者收到 Lagged 后重新读取快照，不能假设历史完整。完整审计如有需要，应另行接入事件存储，不作为第一版内存 Runtime 的保证。

Runtime 的第一版只提供观察型事件及依赖注入扩展（ExecutionAdapter、配置、ActionProjection）。不建议把所有状态迁移做成可变 Waterfall；普通扩展不拥有 Execution 可变引用，不允许阻塞 Abort、绕过启动许可或覆盖终态。未来如需输入转换或 Followup 策略，应在明确边界执行，异步结果带目标 ID/version 回传并重新校验，而不是在 Coordinator 内 await 插件。

## 15. Shutdown 与故障恢复边界

```rust
enum ShutdownMode { Graceful, AbortActive }
```

Graceful：提交 Closing、拒绝新输入、封闭当前链的入队入口，允许已接受的初始输入与 Followup 按正常规则处理完毕；若中途失败仍按失败策略终止。AbortActive：提交 Closing、执行整链 Abort，取消剩余队列。重复 Shutdown 共享同一完成槽；可从 Graceful 升级为 AbortActive，不允许降级。Idle 时无需创建任务即可关闭。

```mermaid
flowchart TD
    S[Shutdown] --> C[Closing / reject Submit]
    C --> M{Mode}
    M -->|Graceful| G[排空已接受输入]
    M -->|AbortActive| A[中断当前链]
    G --> W[等待必要回收]
    A --> W
    W --> Q{全部安全退出?}
    Q -->|是| D[关闭订阅与任务 / Closed]
    Q -->|否| F[Faulted / 返回关闭失败]
```

关闭过程不能在 Coordinator 内等待自身处理退出消息；保存 Shutdown waiter，继续事件循环，满足关闭条件后统一 resolve。已提交的公共命令在关闭时应被明确处理或拒绝，不能无声遗弃其 reply。关闭后持有的完成句柄仍可查询已完成报告。

超时只代表无法在期限内完成，不能宣告资源已经释放。Faulted 状态拒绝新输入；保留受监督任务及风险报告，允许显式再次 Shutdown 进行回收。若无法证明安全退出，ExecutionHandle 可返回独立的监督失败（通过 Result<Arc<ExecutionReport>, WaitError> 返回，而不是伪造业务终态），且后续仍可通过诊断接口检查回收情况。Runtime owner Drop 最多触发 best-effort 取消，不等价于已完成 shutdown。

## 16. 配置与限制

下列数值仅为可调整的工程建议，不是已经确认的产品要求：

| 配置 | 建议初值 | 目的 |
|---|---:|---|
| command_capacity | 128 | 公共请求背压 |
| max_pending_followups | 64 | 限制待处理输入数量 |
| max_submissions_per_execution | 256 | 限制任务链和报告增长 |
| max_input_bytes | 1 MiB | 单次输入保护 |
| max_queued_input_bytes | 8 MiB | 排队内存保护 |
| event_capacity | 256 | 非阻塞订阅缓存 |
| completion_history_limit | 128 | 近期报告索引 |
| completion_history_ttl | 30 min | 近期查询窗口 |
| prepare_timeout / cleanup_timeout | 按适配器配置 | 监督边界，不等同强制安全取消 |

队列达到限制时拒绝对应 Submit，已受理条目不受影响。终态报告大小及幂等索引另设字节数/条目数上限；若配置要求保留全部原始数据，应由外部服务承担，不将 Runtime 变为持久化系统。运行配置在创建 Runtime 或任务链时冻结，不能通过普通事件回调随意修改。

## 17. 错误模型

| 类别 | 示例 | 处理 |
|---|---|---|
| 受理拒绝 | Busy、QueueFull、ExecutionClosing、StaleExecution | 不创建 Submission，不产生业务终态 |
| 幂等冲突 | RequestKeyConflict | 返回冲突 |
| 输入已受理后失败 | PrepareFailed、StartFailed、RunFailed | Submission 及 Execution 报告可见 |
| 控制结果 | AlreadyAborting、AlreadyFinished | 正常控制返回，不伪装成异常 |
| 监督故障 | Worker panic、丢失所有权、UnsafeCleanup | 安全证明存在则失败收尾，否则 Faulted |
| 通道错误 | RuntimeUnavailable、AdmissionUnknown | 区分未入队与受理结果未知；允许带 key 重试 |
| 查询错误 | NotFoundOrExpired、SupervisionFailed | 不伪造终态 |

Runtime 的完成语义为进程内、受监督条件下的唯一终态提交；不保证进程崩溃后恢复，不保证外部业务副作用 exactly-once。

## 18. 核心不变量与测试

| ID | 不变量/测试场景 | 预期 |
|---|---|---|
| T01 | 并发首次 Submit | 只有一条活动 Execution；Auto 后续按受理顺序入队 |
| T02 | Busy 下 NewExecution | 明确拒绝，不创建第二条链 |
| T03 | Followup(old_id) | 拒绝过期目标 |
| T04 | 最后空队列检查与 Submit 竞争 | 输入要么归入旧链，要么创建新链，不丢失 |
| T05 | 多个 Followup | FIFO，每条拥有不同 SubmissionId 和 RunId |
| T06 | 准备期间 Abort | 未获许可的运行不会正常启动；等待 dispose |
| T07 | Ready 与 Abort 竞争 | 仅以启动许可提交顺序决定；取消意图不丢失 |
| T08 | 已发许可后 Abort | 协作取消，禁止下一次运行 |
| T09 | 当前 Run 结束与 Abort | 整链终态唯一，单条报告保留实际事实 |
| T10 | Followup 出队后创建失败 | 失败输入可追踪，其余输入明确未执行 |
| T11 | 重复/迟到 Exited | 不重复完成、不重复派发，不能污染新 Run |
| T12 | Worker panic | Supervisor 捕获退出；有安全证明则 Failed，否则 Faulted |
| T13 | 取消超时且无法隔离 | 不发布 Idle 或 Closed，不启动下一 Run |
| T14 | 队列满/总数超限 | 新提交拒绝，原输入不受影响 |
| T15 | Submit reply 丢失后同键重试 | 保留窗口内返回原 receipt |
| T16 | 同键不同内容 | Conflict |
| T17 | Wait 与快速新链启动 | 仍返回指定旧链报告 |
| T18 | 多个 Wait、历史淘汰 | 所有持有句柄者均能读取同一终态 |
| T19 | Action 重复或过期事件 | 不污染当前 Run 的待反馈数量 |
| T20 | 慢事件订阅者 | 允许 Lagged；不影响 Abort 或退出回收 |
| T21 | Graceful Shutdown | 关闭入口，排空已接受任务，安全后 Closed |
| T22 | AbortActive Shutdown 与 Submit | 以 Closing 提交点划分受理与拒绝 |
| T23 | Graceful 升级 AbortActive | 取消剩余工作，不降级回 Graceful |
| T24 | 适配器派发失败 | 退出事实回流，不永久 Starting |
| T25 | 业务结果非 Completed | 默认不启动 Followup |
| T26 | 旧任务延迟 Abort | 不影响新链 |

建议将 Coordinator 的状态迁移实现为可单测的同步 reducer，使用可控 fake adapter、启动许可 barrier 和模拟时钟验证竞态，而不是依靠 sleep 构造不稳定测试。并发测试之外，对所有受理路径验证输入守恒：已接受输入最终必须有结果或明确处于未安全回收的监督故障中。

## 19. 实施顺序与待确认决策

第一阶段：RuntimeHandle、Coordinator、单活动 Execution、RunSlot、Supervisor、Submit/Abort/Wait、启动许可与安全回收。

第二阶段：有界 Followup FIFO、输入级完成句柄、整链报告、幂等和终态事务。

第三阶段：Shutdown、Faulted、超时监督、快照与事件、可选 ActionProjection。

评审时需确认的产品决策：

- 是否确实需要 Execution 任务链，还是每条输入就是独立任务？本文保留任务链以兼容上一版。
- Auto Submit 是否默认加入当前链？本文保留该行为，同时提供显式目标与 NewExecution。
- Abort 是否取消所有已排队 Followup？本文默认整链取消。
- Graceful 是否排空所有已接受输入？本文选择排空，与上一版仅等待当前运行的语义不同。
- 哪些非正常 Stop 原因允许推进 Followup？本文默认全部不续接，避免无意绕过运行限制或错误。
- Runtime 与 Session/Agent 实例绑定方式、报告保留期限与队列上限，需要由 Host 的实际使用方式确认。

**总结：** Runtime 的核心是一个单写者调度器、一个活动任务链、一个有界输入队列和一个受监督运行槽。它负责受理、调度、取消、回收与对外观察，不包含任何执行引擎内部业务逻辑。
