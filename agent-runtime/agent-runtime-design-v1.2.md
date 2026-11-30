# AgentRuntime 详细设计 V1.2

> Rust 风格架构设计 · 多 Session 实例管理 · 进程内运行 · 评审稿
>
> 基于 V1.1 增量演进：以 AgentInstance 替代强制 Execution 任务链，引入 AgentContext 与 Session 注册中心，明确 Runtime 与执行引擎的状态权威边界。本文只设计 AgentRuntime，不展开执行引擎内部实现。

## 1. 定位与设计决策

AgentRuntime 是 Agent 的实例管理与运行控制层。它维护 Session 与活跃 Agent 的映射，提供统一的 Submit、Abort、Status、Wait、Dispose 等入口，并负责 Agent 级上下文装配、后续输入调度、任务监督和资源回收。

| 决策 | V1.2 基线 |
|---|---|
| 实例模型 | 一个 SessionId 在同一 Runtime 内最多对应一个活跃 AgentInstance |
| 并发模型 | 不同 Agent 可以并发；同一 Agent 最多一个活动 Run |
| 上下文 | AgentContext 在实例创建时构造，整个执行链显式传递，跨 Run 保留 |
| 注册中心 | SessionId → AgentInstance；通过实例访问 AgentContext，不维护第二张独立映射 |
| 输入调度 | 空闲时 Submit 启动 Run；忙碌时默认加入该 Agent 的 Followup FIFO |
| Followup | 前一个 Run 安全退出后启动新 Run，使用新的 RunId、相同 AgentContext |
| Abort | 中断当前调度批次，默认取消未启动的 Followup，不销毁 Agent |
| 状态权威 | Runtime 管理实例生命周期和调度事实；执行引擎管理 LoopStatus；AgentStatus 由 Runtime 派生 |
| 用户反馈 | 可选 Action 状态聚合，RequireAction 不属于执行引擎状态机 |
| 任务链 | 不强制 ExecutionId；未来按需扩展追踪和任务链预算 |
| 生命周期 | 进程内；不支持跨进程恢复或外部副作用 exactly-once |

这些设计以此前确认的分层、状态归属为基线。队列关闭策略、资源限额、关闭超时等工程默认值在本文中显式给出，便于继续评审。

### 1.1 非目标

不设计 Turn、Phase、模型请求、工具调度、Steer 消费、续跑策略、LoopContext 具体字段或 Session 内部持久化。Runtime 只通过最小执行接入契约传递 AgentContext、发起运行、请求取消并取得最终退出报告。

## 2. 整体架构

```mermaid
flowchart TD
    H[Application / Host] --> R[AgentRuntime API]
    R --> REG[AgentRegistry]
    R --> F[AgentFactory]
    F --> REG
    REG --> A[AgentInstance A · Session A]
    REG --> B[AgentInstance B · Session B]
    subgraph S[Agent Instance Scope]
        A --> CTX[AgentContext]
        A --> C[AgentCoordinator]
        C --> ST[AgentState]
        ST --> RUN[ActiveRunSlot]
        ST --> Q[FollowupQueue]
        C --> SUP[TaskSupervisor]
        C --> OBS[Snapshot / Event / Completion]
        CTX --> SC[AgentScope / Services]
    end
    SUP --> AD[ExecutionAdapter]
    CTX --> AD
    AD -->|Ready / Started / Exited / Status| C
```

| 模块 | 具体职责 |
|---|---|
| AgentRuntime | 全局入口、实例路由、Runtime 关闭 |
| AgentRegistry | SessionId 与实例映射；创建占位、发布、注销 |
| AgentFactory | 构造 AgentContext、作用域、执行依赖和 Coordinator |
| AgentInstance | Agent 的所有权主体，封装 Context 和控制句柄 |
| AgentContext | 实例级身份、配置、服务访问和扩展能力 |
| AgentScope | Agent 级注册与资源释放边界 |
| AgentCoordinator | 单实例状态写入、输入调度、Abort、Dispose |
| AgentState | 实例生命周期、活动 Run、Followup 等权威调度事实 |
| TaskSupervisor | 运行任务的准备、启动、监督和安全退出证明 |
| CompletionRegistry | 指定输入或 Run 的完成报告及有限历史 |
| Snapshot / Event Publisher | 快照与有序事件发布 |
| ActionProjection | 可选用户反馈事实聚合 |

Registry 不执行 Agent 的运行调度；每个 Agent 自己拥有协调任务。不同 Session 的执行不需要经过一个全局串行调度器。

## 3. 对象、标识与生命周期

| 标识 | 用途 |
|---|---|
| RuntimeId | 标识 Runtime 实例 |
| SessionId | 外部路由键，关联 Session |
| AgentInstanceId | 同一 Session 不同实例的代际隔离 |
| RunId | 单次运行隔离；每次 Followup 重新生成 |
| SubmissionId | 每条已受理输入的标识、等待及追踪 |
| ActionId | 单次交互请求标识 |

```mermaid
flowchart TD
    R[Runtime] --> S[SessionId]
    S --> A[AgentInstanceId = I1]
    A --> C[AgentContext · 跨 Run]
    A --> R1[RunId = R1 / Submission S1]
    A --> R2[RunId = R2 / Submission S2]
    R1 -->|退出后调度| R2
```

Session 可以比 AgentInstance 存活更久。Agent Dispose 不等于删除 Session。之后重新创建同一 Session 的 Agent 时生成新的 AgentInstanceId 和 AgentContext。RunId 在 Runtime 和执行接入层共享同一语义，不重复定义两个运行 ID。ExecutionId 不作为本版核心结构；如需批次追踪可在扩展元数据中引入。

## 4. AgentContext 与作用域

### 4.1 生命周期

| 对象 | 创建 | 释放 | 是否跨 Run |
|---|---|---|---|
| Global services | Runtime 或宿主启动 | 其所有者关闭 | 是 |
| AgentContext | AgentFactory 创建 | 实例关闭后释放所有权 | 是 |
| Run-local context | 每次运行准备 | 运行安全退出 | 否 |

AgentContext 是实例级上下文载体，而不是单次运行状态的容器。AgentInstance 拥有 Context；运行任务、Handler、Tool、Hook 可通过显式参数取得同一个 Arc。实例 Dispose 必须关闭作用域，即使外部仍持有 Arc；不能依赖 Arc 引用计数实现异步资源回收。

```rust
pub type AgentCtx = Arc<AgentContext>;

pub struct AgentContext {
    identity: AgentIdentity,
    config: Arc<AgentConfig>,
    scope: Arc<AgentScope>,
    services: Arc<AgentServices>,
    extensions: ExtensionStore,
}

pub struct AgentIdentity {
    pub session_id: SessionId,
    pub instance_id: AgentInstanceId,
}

impl AgentContext {
    pub fn identity(&self) -> &AgentIdentity;
    pub fn config(&self) -> &AgentConfig;
    pub fn scope(&self) -> &AgentScope;
    pub fn services(&self) -> &AgentServices;
    pub fn extensions(&self) -> &ExtensionStore;
}
```

字段保持私有并通过受控接口访问。身份不可修改；配置第一版采用不可变快照；扩展数据按插件命名空间隔离，使用类型化访问与局部同步。禁止用一把 `Mutex<AgentContext>` 包裹全部字段并跨 await 持锁。运行控制、活动任务和队列不直接存入 Context 的可变业务字段；由 Coordinator 管理，必要时通过只读视图或受控能力提供。

### 4.2 上下文传递

```mermaid
sequenceDiagram
    participant H as Host
    participant R as Runtime
    participant A as AgentInstance
    participant E as ExecutionAdapter
    participant S as Handler / Service / Hook
    H->>R: submit(session_id, input)
    R->>A: route input
    A->>E: prepare(agent_ctx.clone(), request)
    E->>S: pass same AgentCtx
    E-->>A: terminal report
```

每次运行使用同一个 AgentCtx，不从全局变量推断当前 Session，不重复创建实例上下文。RunId 等单次执行标识由 RunRequest 或 RunScope 传递，而不是修改 AgentContext 的身份字段。

### 4.3 AgentScope

AgentScope 提供 Agent 级能力隔离，可包括事件监听、工具集合、权限配置、Prompt 扩展、Waterfall 注册以及资源释放回调。Runtime 只负责作用域的创建、封闭、清理，不设计这些能力在执行过程中的内部协议。

```rust
#[async_trait]
pub trait AgentSetup: Send + Sync {
    async fn setup(&self, ctx: AgentCtx, scope: &mut ScopeBuilder)
        -> Result<(), AgentError>;
}
```

Setup 在实例发布前完成，失败则撤销已注册资源。ScopeBuilder 只允许构建期注册，不能通过公开 Registry 对尚未发布的实例发起 Submit；避免 Setup 与实例创建互相等待。运行时动态扩展如有需要，另行定义注册与注销协议。Scope 关闭后，旧 Context 的活动能力必须返回已关闭错误；只读身份仍可访问。

## 5. AgentRegistry 与 AgentFactory

### 5.1 注册表数据结构

```rust
struct AgentRegistry {
    entries: RwLock<HashMap<SessionId, RegistryEntry>>,
}

enum RegistryEntry {
    Creating { instance_id: AgentInstanceId, ready: CreationSignal },
    Live(Arc<AgentInstance>),
}
```

Registry 对外只返回已成功初始化的实例。Creating 是内部占位，用于避免并发创建相同 Session；Disposing 的实例保留 Live 映射直到必要资源释放完成，防止新旧实例同时访问同一 Session 资源。若必要资源未能安全隔离，则保留不可复用的阻塞记录，不允许直接覆盖。

### 5.2 创建与查找协议

```mermaid
sequenceDiagram
    participant H as Host
    participant R as AgentRuntime
    participant G as Registry
    participant F as AgentFactory
    H->>R: create(session_id, options)
    R->>G: reserve(session_id, instance_id)
    G-->>R: reserved / already exists
    R->>F: construct context + scope + coordinator
    F-->>R: initialized instance
    R->>G: publish if reservation matches and runtime open
    R-->>H: AgentHandle
```

- 创建占位与 Runtime 接收门禁通过统一短临界区协调；不持 Registry 锁执行异步构造。
- `create` 遇到已存在的活跃实例返回 AlreadyExists，遇到创建中返回 Creating；显式 `get_or_create` 可选择等待同一占位的结果，但本版不强制提供。
- 初始化失败或 Runtime 关闭期间创建完成时，关闭尚未发布的实例，再按代际删除占位；失败原因对等待者可见。
- `remove_if_same(session_id, instance_id)` 必须核对代际，避免旧实例的迟到清理删除新实例。
- `get_context` 通过 `get` 取得实例后返回 Arc，不维护第二张 Map。
- 若同一 Session 可由其他 Runtime 或进程访问，必须由宿主提供跨实例资源互斥；本地 Registry 不提供跨进程锁。

```rust
impl AgentRegistry {
    fn get(&self, session: &SessionId) -> Option<Arc<AgentInstance>>;
    fn reserve(&self, session: SessionId, id: AgentInstanceId)
        -> Result<CreationPermit, AgentError>;
    fn publish(&self, permit: CreationPermit, agent: Arc<AgentInstance>)
        -> Result<(), AgentError>;
    fn remove_if_same(&self, session: &SessionId, id: AgentInstanceId) -> bool;
    fn list(&self) -> Vec<Arc<AgentInstance>>;
}
```

## 6. 公共 API

### 6.1 Runtime 级接口

```rust
pub struct AgentRuntime {
    registry: Arc<AgentRegistry>,
    factory: Arc<AgentFactory>,
    lifecycle: Arc<RuntimeLifecycleControl>,
}

impl AgentRuntime {
    pub async fn create(&self, session: SessionId, options: AgentOptions)
        -> Result<AgentHandle, AgentError>;
    pub fn get(&self, session: &SessionId) -> Option<AgentHandle>;
    pub fn get_context(&self, session: &SessionId) -> Option<AgentCtx>;
    pub async fn submit(&self, session: SessionId, input: AgentInput)
        -> Result<SubmitReceipt, AgentError>;
    pub async fn abort(&self, session: SessionId)
        -> Result<AbortReceipt, AgentError>;
    pub fn status(&self, session: &SessionId)
        -> Result<AgentSnapshot, AgentError>;
    pub fn list(&self) -> Vec<AgentSnapshot>;
    pub async fn dispose(&self, session: SessionId) -> Result<(), AgentError>;
    pub async fn shutdown(&self, mode: ShutdownMode) -> Result<(), AgentError>;
}
```

Runtime 按 Session 路由。默认 Submit 不隐式创建 Agent；由调用方先 create，避免错误 SessionId 导致意外创建。API 取得实例后固定该代际，不因 Registry 更新而改投新实例。Runtime 关闭时拒绝新建和新提交；仍允许查询及受控清理。

### 6.2 AgentHandle

```rust
#[derive(Clone)]
pub struct AgentHandle {
    identity: AgentIdentity,
    ctx: AgentCtx,
    control: AgentCoordinatorHandle,
}

impl AgentHandle {
    pub fn context(&self) -> AgentCtx;
    pub async fn submit(&self, input: AgentInput) -> Result<SubmitReceipt, AgentError>;
    pub async fn followup(&self, target: RunId, input: AgentInput)
        -> Result<SubmitReceipt, AgentError>;
    pub async fn abort(&self) -> Result<AbortReceipt, AgentError>;
    pub async fn abort_run(&self, run_id: RunId) -> Result<AbortReceipt, AgentError>;
    pub fn status(&self) -> AgentSnapshot;
    pub async fn wait(&self, submission_id: SubmissionId) -> Result<SubmissionReport, AgentError>;
    pub async fn wait_run(&self, run_id: RunId) -> Result<RunReport, AgentError>;
    pub async fn wait_idle(&self) -> Result<(), AgentError>;
    pub fn subscribe_status(&self) -> StatusReceiver;
    pub fn subscribe_events(&self) -> EventReceiver;
    pub async fn dispose(&self) -> Result<(), AgentError>;
}
```

`abort(session_id)` 表达中断 Coordinator 受理时该实例的当前调度批次；若调用方必须中断确定的旧 Run，使用绑定实例代际和 RunId 的 `abort_run`，不得将过期目标重定向到新 Run。

`wait_idle` 等待当前快照满足 Idle；可能错过短暂空闲，不用于判断特定输入已完成。确定任务完成应使用 `wait` 或 `wait_run`。

## 7. 状态模型：唯一权威与派生状态

### 7.1 实例生命周期（Runtime 权威）

```rust
enum AgentLifecycle { Active, Disposing, Disposed }
```

```mermaid
stateDiagram-v2
    [*] --> Active: setup + publish
    Active --> Disposing: dispose accepted
    Disposing --> Disposed: safe cleanup confirmed
    Disposed --> [*]
```

创建中的占位不属于已发布 Agent 的生命周期。Active 可以是空闲或执行中。Disposed 表示实例作用域已关闭且必要清理完成；若退出安全性无法证明，保持 Disposing 并报告错误，不发布虚假 Disposed。

### 7.2 执行状态（外部执行引擎权威）

Runtime 读取外部 LoopControl 提供的 `LoopStatus::{Idle, Running, Interrupting}`，不直接写入，不重新实现其状态机。Runtime 持有的观察值仅用于快照聚合；是否可以启动下一次运行，必须依据安全退出证明和 RunSlot 回收结果，而不是单独读取 LoopStatus::Idle。

### 7.3 对外 AgentStatus（Runtime 派生）

```rust
enum AgentStatus {
    Idle, Running, Interrupting, RequireAction, Disposing, Disposed,
}
```

AgentStatus 不作为第二套主动迁移的运行状态机，也不单独存储可写状态。它由 AgentLifecycle、活动 Run、调度事实、Abort 意图与 Action 投影计算。

```rust
fn derive_agent_status(s: &AgentState) -> AgentStatus {
    match s.lifecycle {
        AgentLifecycle::Disposed => return AgentStatus::Disposed,
        AgentLifecycle::Disposing => return AgentStatus::Disposing,
        AgentLifecycle::Active => {}
    }
    if let Some(run) = &s.active_run {
        if run.abort_requested || run.observed_status == Some(LoopStatus::Interrupting) {
            return AgentStatus::Interrupting;
        }
        if s.actions.pending_for(run.id) > 0 {
            return AgentStatus::RequireAction;
        }
        return AgentStatus::Running;
    }
    if s.scheduling_followup { return AgentStatus::Running; }
    AgentStatus::Idle
}
```

默认不启用 Action 投影时不会产生 RequireAction。启用后它只是可观察的派生值，不阻止其他兼容工作继续运行。状态优先级：Disposed > Disposing > Interrupting > RequireAction > Running > Idle。

| 事实 | 所属层 | 权威写入者 |
|---|---|---|
| AgentLifecycle | Runtime | AgentCoordinator |
| ActiveRunSlot、Followup、AbortRequested | Runtime | AgentCoordinator |
| LoopStatus | 执行引擎 | LoopControl |
| PendingActions | ActionService | ActionService；Runtime 只投影 |
| AgentStatus | Runtime 对外视图 | 纯派生计算 |

### 7.4 状态观察示例

| 场景 | LoopStatus（观察值） | AgentStatus |
|---|---|---|
| 创建 Run，尚未启动 | None / Idle | Running |
| 正常执行 | Running | Running |
| 等待反馈 | Running | RequireAction（启用投影时） |
| Runtime 接受 Abort，尚未传达 | Running | Interrupting |
| 执行引擎结束，资源尚在回收 | Idle | Running 或 Interrupting |
| Run 结束，下一 Followup 已保留运行资格 | None / Idle | Running |
| 所有工作结束，安全回收完成 | None | Idle |
| Dispose 进行中 | 任意 | Disposing |

普通 Followup 切换不应发布虚假的 Agent Idle。状态通知使用派生快照，不由调用方发送任意 set_status 命令。

## 8. 核心数据结构与所有权

```rust
struct AgentInstance {
    context: AgentCtx,
    coordinator: AgentCoordinatorHandle,
}

struct AgentState {
    lifecycle: AgentLifecycle,
    active_run: Option<RunSlot>,
    followups: VecDeque<AcceptedInput>,
    scheduling_followup: bool,
    ingress: IngressMode,
    actions: ActionProjection,
    version: u64,
    next_sequence: u64,
}

enum IngressMode { Open, AbortSealed, Closing }

enum RunStage { Preparing, Ready, Launched, Reaping }

struct RunSlot {
    id: RunId,
    input: AcceptedInput,
    stage: RunStage,
    cancellation: CancellationToken,
    abort_requested: bool,
    observed_status: Option<LoopStatus>,
    observed_version: u64,
    handle: Option<RunControlHandle>,
    task: TaskId,
}

struct AcceptedInput {
    id: SubmissionId,
    sequence: u64,
    payload: AgentInput,
}
```

RunStage 表示 Runtime 任务监督进度，不是执行引擎的状态机。Coordinator 独占 AgentState；跨线程读取使用不可变快照。取消令牌与 RunId 绑定，在 RunSlot 建立时就创建。Supervisor 持有实际任务 JoinHandle；Coordinator 只记录任务标识及接入控制句柄。AgentContext 不持有 AgentInstance 强引用，避免 Arc 环；需要回调时采用弱引用或受控消息发送句柄。

## 9. AgentCoordinator 与并发协调

### 9.1 命令模型

```rust
enum AgentCommand {
    Submit { input: AgentInput, mode: SubmitMode, reply: Reply<SubmitReceipt> },
    Abort { target: AbortTarget, reply: Reply<AbortReceipt> },
    Prepared { run: RunId, control: RunControlHandle, permit: StartPermitSender },
    Started { run: RunId },
    Exited { run: RunId, report: RunExitReport },
    ObservedStatus { run: RunId, version: u64, status: LoopStatus },
    ActionsChanged(ActionSnapshot),
    Dispose { mode: DisposeMode, reply: Reply<()> },
    ScopeClosed(Result<(), AgentError>),
}
```

命令信封携带 AgentInstanceId；任何运行级通知携带 RunId。所有改变调度事实的命令通过同一 Coordinator 串行提交。命令提交成功的线性化点为 Coordinator 接受并更新权威状态的时刻，不是客户端发送消息的时刻。

### 9.2 调度原则

- 用户命令采用有界 mailbox；容量不足时提供明确 backpressure 或 Busy 错误。
- Abort、Dispose 与 Supervisor 完成通知使用受保护的控制通道或保留容量，不能因普通 Submit 填满队列而永久阻塞。多通道竞争仍以 Coordinator 实际处理顺序为准，并保证普通命令不会无限饥饿。
- Coordinator 只执行短同步状态变更，不 await Factory、运行任务、用户 Hook 或事件订阅者。
- 每个命令处理完成后生成一致快照；同一命令内的 Run 回收和下一 Run 预留不可被其他命令观察到中间 Idle。
- 启动/取消/清理任务由受监督的 effect 执行；异步完成结果通过内部消息回传。
- 通知重复或代际不匹配时不得推进当前运行；迟到的资源持有对象仍需安全释放。

### 9.3 Rust 调度骨架

```rust
async fn coordinator(mut state: AgentState, mut inbox: AgentInbox, deps: AgentDeps) {
    while let Some(cmd) = inbox.recv().await {
        // 不执行外部 await；reduce 独占 AgentState。
        let transition = reduce(&mut state, cmd, &deps);
        // 先提交快照、报告与必要的控制意图，再回复调用者。
        deps.publisher.commit(&state, &transition);
        deps.supervisor.dispatch(transition.effects);
        transition.reply();
        if state.lifecycle == AgentLifecycle::Disposed { break; }
    }
}
```

以上为协议伪代码。Supervisor 的取消与许可发送必须是非阻塞且可靠的；若派发失败，要形成明确的内部故障通知，不能让已受理输入悬挂。终态报告、快照发布和等待者唤醒按同一提交顺序组织，事件广播失败不回滚状态。

## 10. 外部执行接入契约（仅接口）

```rust
struct RunRequest {
    identity: AgentIdentity,
    run_id: RunId,
    submission_id: SubmissionId,
    input: AgentInput,
    cancellation: CancellationToken,
}

#[async_trait]
trait ExecutionAdapter: Send + Sync {
    async fn prepare(&self, ctx: AgentCtx, req: RunRequest)
        -> Result<PreparedRun, PrepareError>;
}

struct PreparedRun {
    control: RunControlHandle,
    task: Box<dyn PreparedExecution>,
}

#[async_trait]
trait PreparedExecution: Send {
    async fn execute(self: Box<Self>) -> RunReport;
    async fn cleanup_unstarted(self: Box<Self>) -> CleanupReport;
}

struct RunReport {
    run_id: RunId,
    outcome: RunOutcome,
    errors: Vec<RunError>,
    safe_to_release: bool,
}

enum RunOutcome { Completed, Stopped(StopReason), Interrupted, Failed }
```

契约：prepare 不得启动正常业务执行；只有 Supervisor 获得单次启动许可后才能调用 execute。取消令牌在 prepare 前已存在；准备和执行均须遵守取消协议。启动前再次检查令牌，执行入口也要检查，不能仅凭异步通知判断取消。实际执行状态由执行引擎发布。

Supervisor 负责将 prepare 失败、未启动资源清理、执行异常、正常结果和任务 Join 结果归并为 RunExitReport。只有任务已退出且必要资源安全隔离后，才将 safe_to_release 标记为真。禁止用普通生命周期事件或 LoopStatus::Idle 代替这一证明。Runtime 不负责执行引擎内部如何完成清理。

## 11. Submit 与任务启动

```rust
enum SubmitMode { Auto, FollowupOf(RunId) }
struct SubmitReceipt {
    submission_id: SubmissionId,
    instance_id: AgentInstanceId,
    disposition: SubmitDisposition,
}
enum SubmitDisposition { Starting { run_id: RunId }, Queued { sequence: u64 } }
```

Starting 表示已保留运行资格，不承诺执行任务已经进入 Running。Queued 表示 Runtime 已接收并拥有输入。默认 Auto：无活动运行则启动，有活动运行则排队。显式 FollowupOf 只在目标 Run 是当前活动 Run 且入口开放时接受，旧 Run 返回 StaleRun。

```mermaid
sequenceDiagram
    participant H as Host
    participant C as AgentCoordinator
    participant S as Supervisor
    participant E as ExecutionAdapter
    H->>C: Submit
    C->>C: validate + reserve RunSlot + token
    C-->>H: Starting(run_id)
    C->>S: prepare task
    S->>E: prepare(AgentCtx, RunRequest)
    E-->>S: PreparedRun
    S->>C: Prepared(run_id, control, permit)
    alt current run valid and no abort
        C-->>S: grant start permit
        S->>E: execute (recheck cancellation)
        S-->>C: Started / status observations
    else cancelled or stale
        C-->>S: deny start permit
        S->>E: cleanup_unstarted
    end
    S-->>C: Exited after join + cleanup proof
```

```rust
fn accept_submit(s: &mut AgentState, input: AgentInput, mode: SubmitMode)
    -> Result<Transition, AgentError> {
    ensure_active_and_open(s)?;
    validate_target(s, mode)?;
    if s.active_run.is_some() || s.scheduling_followup {
        ensure_queue_capacity(s)?;
        return enqueue_accepted_input(s, input);
    }
    let accepted = allocate_submission(s, input);
    Ok(reserve_run_and_prepare(s, accepted))
}
```

每个接受的输入建立完成记录；请求方取消等待接收回执不撤销已经提交的输入。可使用客户端幂等键查询原受理记录，避免网络重试导致重复执行。

## 12. Followup 具体设计

FollowupQueue 属于 AgentInstance，与其他 Session 完全隔离。每条输入使用独立 SubmissionId，按接收顺序 FIFO；出队时建立新的 RunSlot 并分配新 RunId，AgentCtx 保持不变。

```mermaid
flowchart TD
    A[RunExitReport] --> B{当前实例与 RunId 匹配?}
    B -->|否| Z[隔离迟到通知及资源]
    B -->|是| C{安全退出已证明?}
    C -->|否| K[保留占位 / 隔离 / 报告故障]
    C -->|是| D[归档 Run + Submission 结果]
    D --> E{允许调度 Followup?}
    E -->|否| F[取消或报告未处理队列]
    E -->|是| G{FIFO 非空?}
    G -->|是| H[原子取队首并预留新 RunSlot]
    H --> I[异步 prepare · 相同 AgentCtx]
    G -->|否| J[发布 Idle 或继续 Dispose]
    F --> J
```

| 前一 Run 退出情况 | 默认调度 |
|---|---|
| Completed 且安全退出 | 继续 FIFO |
| Stopped（明确允许后续输入的停止原因） | 继续 FIFO |
| 预算停止、内部强停止、未知停止原因 | 默认不继续；记录剩余输入未处理 |
| Interrupted 或 Runtime 已受理 Abort | 不继续，取消未执行输入 |
| Failed | 不继续，报告未执行输入 |
| 清理不安全 | 保留 RunSlot，禁止任何新 Run |

Stopped 不统一当作成功处理，避免通过 Followup 绕过停止约束。未来可添加纯决策 FollowupPolicy，但不能绕过安全退出、关闭和取消门禁。

```rust
fn on_safe_exit(s: &mut AgentState, exit: RunExitReport) -> Transition {
    let old = s.active_run.take().expect("validated current run");
    let allow = !old.abort_requested && outcome_allows_followup(&exit)
        && s.ingress.allows_drain();
    let mut tx = complete_submission_and_run(&old, exit);
    if allow {
        if let Some(next) = s.followups.pop_front() {
            // 与回收旧 Run 在同一 Coordinator 命令中提交。
            tx.merge(reserve_run_and_prepare(s, next));
            return tx;
        }
    } else {
        tx.merge(settle_unstarted_followups(s));
    }
    if s.lifecycle == AgentLifecycle::Active && s.ingress == IngressMode::AbortSealed {
        s.ingress = IngressMode::Open;
    }
    tx.merge(finish_idle_or_dispose(s));
    tx
}
```

伪代码仅处理已验证安全退出的情况。队列元素从入队到出队、准备及终态均有明确所有者；准备失败时也必须生成 SubmissionReport。队列长度有上限；满时拒绝当前新输入，不丢弃既有输入。Abort 期间普通 Submit 默认返回 Interrupting，不加入下一批次；待安全退出后重新打开入口。

## 13. Abort 详细协议

### 13.1 语义

Abort 是中断当前运行和未启动 Followup 的请求，不等于销毁实例。AgentContext、SessionId 映射和 AgentScope 保持有效。外部执行引擎负责实际执行状态迁移；Runtime 负责登记调度级中断意图、取消后续调度、传递控制请求并等待退出。

```rust
enum AbortTarget { Current, Run(RunId) }
enum AbortDisposition { Accepted, AlreadyInterrupting, NotRunning, StaleRun }
struct AbortReceipt { instance_id: AgentInstanceId, run_id: Option<RunId>, disposition: AbortDisposition }
```

### 13.2 调用链

```mermaid
sequenceDiagram
    participant H as Host
    participant R as Runtime / Registry
    participant C as AgentCoordinator
    participant E as Execution Control
    H->>R: abort(session_id)
    R->>C: Abort(Current), fixed instance
    C->>C: validate + abort_requested + seal queue
    C->>E: cancel token / abort bound run
    C-->>H: Accepted
    Note over E: Execution owner controls actual status transition
    E-->>C: terminal exit + safety proof (via Supervisor)
    C->>C: settle pending inputs + reap slot
    Note over C: AgentStatus derives Idle; context retained
```

### 13.3 线性化与竞争

| 场景 | 处理 |
|---|---|
| Prepare 尚未完成 | 记录取消意图，触发已有 token；拒绝后续启动许可 |
| Prepared 到达但未批准启动 | 拒绝许可，监督未启动资源清理 |
| 启动许可已发出 | 立即传递协作取消；执行入口检查 token；不保证已经授权的业务从未开始 |
| Running | 对绑定的 RunControlHandle 请求 Abort |
| 外部执行已结束但 Runtime 尚未回收 | 可接受调度级 Abort，保留真实 RunOutcome，禁止继续 Followup |
| Runtime 已处理退出且预留下一 Run | Current 作用于新 Run；指定旧 RunId 返回 StaleRun |
| Idle | NotRunning |
| Disposing / Disposed | 由关闭流程管理，返回 Closing / Disposed 或已有中断结果 |

关键区分：Runtime 接受 Abort 并不要求把已经真实完成的执行结果改写成 Interrupted。RunReport 记录执行引擎的实际结果；SubmissionReport 另外记录 Runtime 是否接受过 Abort、何时取消待处理输入。Runtime 与执行引擎各自在线性化边界提交其职责范围内的事实。

```rust
fn accept_abort(s: &mut AgentState, target: AbortTarget) -> Transition {
    let Some(run) = s.active_run.as_mut() else { return not_running(); };
    if !matches_target(target, run.id) { return stale_run(); }
    if run.abort_requested { return already_interrupting(run.id); }
    run.abort_requested = true;
    s.ingress = IngressMode::AbortSealed;
    // 返回 effect，由可靠非阻塞控制路径触发取消并结算待执行输入。
    abort_transition(run, &mut s.followups)
}
```

取消受理时不持外部锁等待。Abort Accepted 仅代表已登记且取消控制已派发，不代表完成清理；使用 wait_run / wait 等待实际结果。

## 14. 结果、等待与状态快照

```rust
struct AgentSnapshot {
    session_id: SessionId,
    instance_id: AgentInstanceId,
    lifecycle: AgentLifecycle,
    status: AgentStatus,
    active_run_id: Option<RunId>,
    loop_status: Option<LoopStatus>,
    abort_requested: bool,
    pending_followups: usize,
    pending_actions: usize,
    version: u64,
}

struct SubmissionReport {
    submission_id: SubmissionId,
    run_id: Option<RunId>,
    outcome: SubmissionOutcome,
    abort_requested: bool,
    errors: Vec<AgentError>,
}

enum SubmissionOutcome {
    Executed(RunReport),
    CancelledBeforeStart,
    NotProcessed(StopReason),
    PreparationFailed,
}
```

状态快照通过 watch 或等价机制发布。LoopStatus 是带来源版本的观测值，可能比执行引擎权威值稍迟；禁止将其作为启动门禁。AgentStatus 在同一快照内派生，不能与快照中事实自相矛盾。

CompletionRegistry 按 AgentInstanceId + SubmissionId / RunId 保存运行中完成通知和有限终态历史。Wait 先检查终态，再在同一同步边界注册等待，避免错过完成。历史回收后返回 ReportExpired 或 UnknownId，不把未知标识解释成已经成功。报告保留量和 TTL 可配置；存在活动等待者的记录不能被回收。旧 AgentHandle 在实例 Dispose 后可读取其尚未过期的历史，不能控制新实例。

## 15. Action 聚合与 RequireAction

ActionService 是交互事实的权威来源，按 RunId（必要时附实例代际）隔离。工具负责 Ask/Reply 和等待；Runtime 不实现具体工具协议。当前设计为内存运行，不支持跨进程恢复。

```rust
struct ActionSnapshot {
    instance_id: AgentInstanceId,
    run_id: RunId,
    revision: u64,
    pending: Vec<ActionInfo>,
}
```

ActionProjection 只接受当前 Run 的最新 revision；重复及旧 Run 事件不得影响当前 AgentStatus。以权威快照为准，事件丢失时重新读取 ActionService 快照，不能只用加减计数恢复状态。运行安全退出后清除该 Run 的投影。Ask/Reply 仍独立发事件。

`pending > 0` 且实例 Active、当前 Run 未处于取消流程时，可以派生 RequireAction。RequireAction 不意味着整个 Agent 停止执行，也不改变 LoopStatus。是否显示该派生枚举值由宿主是否启用 ActionProjection 决定；即使禁用也不改变工具模块自身行为。

## 16. 事件、扩展与可观测性

```rust
enum AgentEventKind {
    Registered, StatusChanged(AgentStatus), SubmissionAccepted,
    FollowupQueued, RunReserved, RunStarted, RunFinished,
    AbortAccepted, SubmissionFinished, ActionChanged,
    Disposing, Disposed, Faulted,
}

struct AgentEvent {
    identity: AgentIdentity,
    sequence: u64,
    snapshot_version: u64,
    run_id: Option<RunId>,
    submission_id: Option<SubmissionId>,
    kind: AgentEventKind,
}
```

状态和事件分离。先提交权威状态，再发布事件；事件不得承担核心状态迁移。状态 watch 允许合并中间变化，事件流使用单调 sequence 检测缺口；慢订阅者可能掉队，应从最新快照恢复，不能阻塞 Coordinator。完整持久化事件审计不在本版范围。

Setup 是实例级受控扩展点。其他生命周期事件默认只读、异步观察，不强制为每个 Runtime 操作增加 Before/After Waterfall。若未来允许可变扩展，必须定义权限、超时和失败语义，并禁止绕过调度不变量。

日志建议字段：runtime_id、session_id、instance_id、run_id、submission_id、sequence、snapshot_version、queue_depth、status、outcome、error_code、duration。避免默认记录完整用户输入及敏感 Context 内容。

## 17. Dispose、Shutdown 与故障边界

### 17.1 Dispose

Dispose 与 Abort 不同：它关闭 Agent 实例和作用域，不删除 Session 持久数据。

```mermaid
flowchart TD
    A[Dispose accepted] --> B[Lifecycle = Disposing]
    B --> C[Close ingress + cancel queued inputs]
    C --> D[Cancel active run if any]
    D --> E{Safe run exit?}
    E -->|否| K[Remain Disposing / report blocked cleanup]
    E -->|是| F[Close scope + release owned resources]
    F --> G{Safe cleanup?}
    G -->|否| K
    G -->|是| H[Commit Disposed]
    H --> I[Registry remove_if_same]
    I --> J[Complete Dispose waiters]
```

重复 Dispose 加入同一完成等待；不得重复释放资源。Registry 注销完成后才返回 Dispose 成功。Dispose 过程中拒绝 Submit；旧句柄不能复活实例。外部 Arc 仍可存在，但作用域活动能力必须关闭。

### 17.2 Runtime Shutdown

```rust
enum RuntimeLifecycle { Open, Closing, Closed }
enum ShutdownMode { Graceful, AbortActive }
```

Runtime 的实例级生命周期与各 AgentLifecycle 分离。Shutdown 首先原子关闭全局创建和提交入口，等待在途创建安全完成或回滚，然后对 Registry 内各 Agent 并发发出关闭请求。Graceful 默认排空已受理的输入后关闭；AbortActive 取消活动 Run 和未执行队列。Graceful 下 Agent 进入 Disposing，入口 Closing，但内部允许已接受 FIFO drain；显式 Agent Dispose 默认立即取消。需将内部关闭模式与接收门禁分开保存，不能仅按 Disposing 判定是否允许 drain。

Runtime Closed 仅在所有实例和在途创建完成安全清理后发布。超时返回 CleanupBlocked，保留 Closing 和监督任务，不谎报资源已释放。后续 Shutdown 可重试等待或将 Graceful 升级为 AbortActive，不重新开放入口。

### 17.3 故障监督

| 故障 | 行为 |
|---|---|
| Setup 或 Factory 失败 | 清理部分资源，撤销对应注册占位 |
| Prepare 失败 | 归集错误与安全退出证明，终结该输入 |
| 任务 panic / Join 失败 | Supervisor 形成异常退出报告；未能证明安全则阻塞新运行 |
| 清理超时 | 保留 RunSlot 或 Disposing 占位，报告阻塞，不自动重启 |
| Coordinator 异常退出 | 外部监督者关闭命令入口、触发取消，完成或失败等待者；保留注册隔离直至安全 |
| Event 订阅者故障 | 不影响核心调度 |

正常 Abort 不使用强制 Drop 整个 Future。进程崩溃、资源耗尽或不可取消外部副作用可能使安全退出不可证明；本版不承诺跨进程恢复。

## 18. 配置与错误模型

```rust
struct RuntimeConfig {
    max_agents: usize,
    max_concurrent_runs: Option<usize>,
    agent: AgentRuntimeConfig,
}
struct AgentRuntimeConfig {
    followup_capacity: usize,
    mailbox_capacity: usize,
    completion_retention: Duration,
    completion_capacity: usize,
    prepare_timeout: Duration,
    cleanup_timeout: Duration,
    action_projection_enabled: bool,
}

enum AgentError {
    NotFound, AlreadyExists, Creating, Closing, Disposed,
    RuntimeClosed, StaleInstance, StaleRun, QueueFull, Busy,
    Interrupting, InvalidInput, IdempotencyConflict,
    SetupFailed, PrepareFailed, StartFailed, CleanupBlocked,
    CoordinatorUnavailable, ReportExpired, UnknownId,
}
```

全局并发限制如启用，Supervisor 使用可取消的许可等待；不能阻塞 Coordinator。排队等待全局许可期间 RunSlot 仍然存在，AgentStatus 为 Running，Abort 能立即取消许可等待。默认限额数值由宿主配置，不在架构层写死。

幂等键建议按 AgentInstanceId + 客户端键作用域保存；相同键及相同输入返回原回执，相同键不同输入返回冲突。幂等历史有界，过期后不保证去重。所有已接受输入必须有确定的终态或明确的仍待清理状态。

## 19. Rust 工程目录

```text
agent-runtime/
└── src/
    ├── lib.rs
    ├── runtime.rs          # 全局入口与关闭
    ├── registry.rs         # Session 注册映射
    ├── factory.rs          # 实例创建、setup、发布
    ├── agent.rs            # AgentInstance / AgentHandle
    ├── context.rs          # AgentContext / identity / services
    ├── scope.rs            # AgentScope / resource ownership
    ├── coordinator.rs      # 命令 reduce、状态协调
    ├── state.rs            # AgentState / RunSlot
    ├── control.rs          # Abort intent / cancellation binding
    ├── followup.rs         # FIFO 与输入结算
    ├── adapter.rs          # 最小执行接入契约
    ├── supervisor.rs       # task preparation / join / cleanup
    ├── completion.rs       # Wait / report retention
    ├── action.rs           # 可选 Action 投影
    ├── status.rs           # 派生状态与快照
    ├── event.rs            # 非阻塞事件流
    ├── types.rs
    └── error.rs
```

以上是逻辑模块划分，不意味着每个模块都需要独立 Service 或线程。第一版建议将 state、control、followup 作为 Coordinator 内部普通结构与函数；需要时再拆分。

## 20. 核心不变量与测试

### 20.1 不变量

1. 同一 Runtime、同一 Session 同时最多一个有效实例；创建与销毁占位也必须排他。
2. AgentContext 具有稳定实例身份，跨 Run 保持相同引用；所有运行显式传递 Context。
3. 同一 Agent 同时最多一个 RunSlot；只有安全退出才允许下一 Run。
4. Runtime 不写 LoopStatus；AgentStatus 只派生，不主动迁移。
5. Coordinator 是 AgentState 唯一写入者，所有调度操作具有明确提交顺序。
6. Abort 在 RunSlot 创建前不存在运行目标，但从 RunSlot 建立起即具备取消能力；不能漏掉准备阶段。
7. 已受理 Abort 后禁止自动启动该批次剩余 Followup；待回收后可重新接收新输入。
8. 每个已接收 Submission 均有可查询结果，或明确尚未安全终结。
9. InstanceId + RunId 隔离迟到通知、旧控制句柄和旧清理操作。
10. Dispose 必须关闭作用域；仅持有 Arc 不代表实例仍可运行。
11. 不持全局 Registry 锁或整个 Context 锁跨越 await。
12. 不使用事件送达、观察到 Idle 或客户端断开作为运行安全退出证明。

### 20.2 测试矩阵

| ID | 场景 | 预期 |
|---|---|---|
| T01 | 并发 create 同一 Session | 只有一个初始化占位成功 |
| T02 | 不同 Session 并发运行 | Context、Run、队列互相隔离 |
| T03 | Setup 失败 | 不发布实例；部分资源回收 |
| T04 | 同一实例跨三个 Run | AgentCtx 引用一致，RunId 各不相同 |
| T05 | Idle Submit | 返回 Starting 并建立可取消 RunSlot |
| T06 | 忙碌 Submit | FIFO 排队，不启动第二个活动 Run |
| T07 | Followup 切换 | 不发布虚假 Idle |
| T08 | 最后退出与 Submit 并发 | 按提交顺序继续 FIFO 或新建 Run，不丢输入 |
| T09 | Prepare 期间 Abort | 拒绝正常启动，执行未启动清理 |
| T10 | Prepared 与 Abort 竞争 | 先提交者决定许可；已受理取消可见 |
| T11 | 启动许可后 Abort | token 传递有效，禁止继续 Followup |
| T12 | 执行完成与 Abort 竞争 | 保留实际 RunOutcome，调度按受理顺序处理 |
| T13 | 旧 RunId Abort | 不影响下一 Run |
| T14 | 旧实例 Handle Abort | 不影响同 Session 新实例 |
| T15 | 旧实例注销延迟 | 不删除新实例 |
| T16 | Abort 期间 Submit | 明确拒绝，安全回收后重新开放 |
| T17 | Abort 后再次 Submit | Context 保留，新 Run 正常启动 |
| T18 | Dispose 期间 create | 禁止新旧实例重叠 |
| T19 | Dispose 后仍有 Context Arc | 活动作用域能力已关闭 |
| T20 | QueueFull | 已接受输入不丢失 |
| T21 | 非正常停止 / Failed | 默认不继续 Followup，剩余输入有报告 |
| T22 | LoopStatus 先变 Idle | 未证明安全退出前禁止下一 Run |
| T23 | Prepare 或任务 panic | Supervisor 归集故障，等待者不悬挂 |
| T24 | 清理不安全 | 保留占位，拒绝启动和新实例替换 |
| T25 | Action pending | 派生 RequireAction；执行状态不被 Runtime 修改 |
| T26 | Action 与 Abort 并发 | Interrupting 优先，旧 Action 投影无污染 |
| T27 | 状态通知乱序 | 旧 Run / revision 不覆盖当前快照 |
| T28 | Wait 在完成前后注册 | 均获得对应报告，无丢失唤醒 |
| T29 | Shutdown 与 create 并发 | 创建结果发布受全局门禁约束 |
| T30 | Graceful Shutdown | 排空已受理输入，不接收新输入 |
| T31 | AbortActive Shutdown | 所有实例关闭入口并协作取消 |
| T32 | 控制通道与普通队列饱和 | Abort / 退出通知仍能推进 |
| T33 | 幂等 Submit 重试 | 相同键不重复入队，冲突明确拒绝 |
| T34 | Coordinator 故障 | 外部监督关闭入口并隔离遗留资源 |

## 21. 实施顺序与评审事项

第一阶段：AgentContext、AgentInstance、Registry、Factory、Handle；验证 Session 映射、并发创建、作用域初始化与销毁。

第二阶段：单 Agent Coordinator、RunSlot、ExecutionAdapter、Supervisor；实现 Submit、Abort、Wait、状态派生以及安全退出协议。

第三阶段：Followup FIFO、完成记录、事件发布、ActionProjection；验证状态切换和 Run 隔离。

第四阶段：Shutdown、异常监督、资源限制、幂等和并发压力测试。

尚需工程评审的具体默认值：Agent 实例及队列容量、空闲实例淘汰策略（本版默认不自动淘汰）、可变配置协议、允许继续 Followup 的 StopReason 白名单、清理失败后的资源隔离与运维处置、事件保留及幂等记录期限。本文的 Rust 为架构级伪代码，未进行编译或并发测试；外部执行接入需在实现阶段验证实际接口契约。

## 22. V1.1 → V1.2 变更摘要

| 项目 | V1.1 | V1.2 |
|---|---|---|
| Runtime | 单任务链协调 | 多 Session Agent 实例管理 |
| 核心对象 | Execution | AgentInstance |
| AgentContext | 未作为核心实例对象 | 显式全链路传递、跨 Run |
| Registry | 无 | SessionId → AgentInstance |
| 调度器 | RuntimeCoordinator | 每 Agent 一个 AgentCoordinator |
| Followup | Execution 级 | Agent 实例级 FIFO |
| ExecutionId | 强制 | 可选扩展 |
| Abort | ExecutionId | SessionId 路由，可指定 RunId |
| 生命周期 | 任务链状态 | AgentLifecycle + RunSlot 事实 |
| 执行状态 | 与调度边界尚需明确 | 执行引擎唯一权威 |
| AgentStatus | 独立状态表达 | Runtime 派生快照 |
| Scope | 未明确 | Agent 级创建与关闭 |

**最终结论：Runtime 管理 Agent 实例、上下文、调度与控制；执行引擎负责实际执行状态迁移；AgentStatus 是 Runtime 基于各权威事实计算的外部视图。**
