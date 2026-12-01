# AgentRuntime 详细设计 V1.2

> Rust 风格架构设计 · AgentRuntime 与 Loop 双模块插件 · 多 Session 实例管理 · 进程内运行 · 评审稿
>
> 基于 V1.1 增量演进：以 AgentInstance 管理 Loop 实例，引入 AgentContext 与 Session 注册中心，明确 AgentRuntime 与 Loop 模块的职责边界。本文设计同一插件中的 AgentRuntime 管理模块与 Loop 执行模块，不展开 Loop 内部执行算法。

## 1. 定位与设计决策

AgentRuntime 是插件中的 Agent 管理模块，Loop 是同一插件中的执行模块。Runtime 通过 `runAgent` 作为主入口，按 `sessionId` 获取或创建 AgentInstance，调用会话插件的 `createOrResumeSession` 加载会话数据，再把 AgentContext 和本次 prompt 交给 Loop 的 `runLoop`。Runtime 只持有运行中的实例、上下文和控制事实，会话历史仍由会话插件持有。

| 决策 | V1.2 基线 |
|---|---|
| 实例模型 | 一个 SessionId 在同一 Runtime 内最多对应一个活跃 AgentInstance |
| 并发模型 | 不同 Agent 可以并发；同一 Agent 最多一个活动 Run |
| 上下文 | AgentContext 在实例创建时构造，整个执行链显式传递，跨 Run 保留 |
| 注册中心 | Runtime 内维护 `sessionId → AgentInstance`；实例内部持有 AgentContext，不复制会话插件的持久化数据 |
| 输入调度 | `runAgent` 取得实例后调用 Loop `runLoop`；同一 Agent 的并发与 Followup 由 AgentCoordinator 串行协调 |
| Followup | 前一个 Run 安全退出后启动新 Run，使用新的 RunId、相同 AgentContext |
| Abort | 中断当前调度批次，默认取消未启动的 Followup，不销毁 Agent |
| 状态权威 | Runtime 管理 AgentInstance 生命周期和调度事实；Loop 模块管理 LoopStatus；AgentStatus 由 Runtime 派生 |
| 用户反馈 | 可选 Action 状态聚合，RequireAction 不属于Loop 模块状态机 |
| 任务链 | 不强制 ExecutionId；未来按需扩展追踪和任务链预算 |
| 生命周期 | 进程内；不支持跨进程恢复或外部副作用 exactly-once |

这些设计以此前确认的分层、状态归属为基线。队列关闭策略、资源限额、关闭超时等工程默认值在本文中显式给出，便于继续评审。

### 1.1 非目标

不设计 Turn、Phase、模型请求、工具调度、Steer 消费、续跑策略或 Loop 内部状态机。Runtime 不加载或保存 Session 历史，只调用会话插件的 `createOrResumeSession`，通过 AgentContext 调用 Loop `runLoop`，并取得运行结果。

## 2. 整体架构

![Agent Runtime 整体架构](./agent-runtime-design-v1.2-architecture.svg)

<details>
<summary>Mermaid 源码</summary>

```text
flowchart TD
    H["Host"] -->|runAgent| R
    subgraph P["Agent 插件"]
        subgraph RM["AgentRuntime 模块"]
            R["AgentRuntime"] --> REG["Registry · SessionId → AgentInstance"]
            R --> F["AgentFactory"]
            REG --> A["AgentInstance"]
            A --> CTX["AgentContext"]
            A --> C["AgentCoordinator"]
            C --> ST["RunSlot / FollowupQueue"]
            C --> SUP["TaskSupervisor"]
        end
        subgraph LM["Loop 模块"]
            L["实例级 LoopEngine / LoopControl"]
        end
        A -->|持有| L
        CTX -->|共享上下文| L
        SUP -->|runLoop| L
        L -->|状态与退出结果| SUP
    end
    R -->|createOrResumeSession| S["会话插件 · 内存 Session"]
    L -->|按 SessionId 装配上下文| S
```

</details>

| 模块 | 具体职责 |
|---|---|
| AgentRuntime | `runAgent` 入口、实例路由、Session 插件协调、Runtime 关闭 |
| AgentRegistry | SessionId 与实例映射；创建占位、发布、注销 |
| AgentFactory | 构造 AgentContext、作用域、Loop 依赖和 Coordinator |
| AgentInstance | Agent 的所有权主体，封装 Context 和控制句柄 |
| AgentContext | 实例级身份、配置、服务访问和扩展能力 |
| SessionPlugin | 通过 `createOrResumeSession` 加载和持有 Session 内存数据 |
| Loop | 接收 AgentContext 和 prompt，执行 Loop 内部流程 |
| AgentScope | Agent 级注册与资源释放边界 |
| AgentCoordinator | 单实例状态写入、输入调度、Abort、Dispose |
| AgentState | 实例生命周期、活动 Run、Followup 等权威调度事实 |
| TaskSupervisor | 运行任务的准备、启动、监督和安全退出证明 |
| CompletionRegistry | 指定输入或 Run 的完成报告及有限历史 |
| Snapshot / Event Publisher | 快照与有序事件发布 |
| ActionProjection | 可选用户反馈事实聚合 |

Registry 不执行 Agent 的运行调度；每个 Agent 自己拥有协调任务。不同 Session 的执行不需要经过一个全局串行调度器。AgentRuntime 与 Loop 共同组成同一个插件，Runtime 管理实例和入口，Loop 负责单次 Agent 执行。

## 3. 对象、标识与生命周期

| 标识 | 用途 |
|---|---|
| RuntimeId | 标识 Runtime 实例 |
| SessionId | 外部路由键，关联 Session |
| AgentInstanceId | 同一 Session 不同实例的代际隔离 |
| RunId | 单次运行隔离；每次 Followup 重新生成 |
| SubmissionId | 每条已受理输入的标识、等待及追踪 |
| ActionId | 单次交互请求标识 |

![Run 调度流程](./agent-runtime-design-v1.2-run-scheduling.svg)

<details>
<summary>Mermaid 源码</summary>

```text
flowchart TD
    R[Runtime] --> S[SessionId]
    S --> A[AgentInstanceId = I1]
    A --> C[AgentContext · 跨 Run]
    A --> R1[RunId = R1 / Submission S1]
    A --> R2[RunId = R2 / Submission S2]
    R1 -->|退出后调度| R2
```

</details>

Session 数据由会话插件持有，可以比 AgentInstance 存活更久。Agent Dispose 不等于删除 Session。之后重新运行同一 Session 时，Runtime 重新从 `sessionId → AgentInstance` 映射获取实例，缺失时创建新实例并再次调用 `createOrResumeSession`。RunId 在 Runtime 和 Loop 模块之间共享同一语义，不重复定义两个运行 ID。ExecutionId 不作为本版核心结构；如需批次追踪可在扩展元数据中引入。

## 4. AgentContext 与作用域

### 4.1 生命周期

| 对象 | 创建 | 释放 | 是否跨 Run |
|---|---|---|---|
| Global services | Runtime 或宿主启动 | 其所有者关闭 | 是 |
| AgentContext | AgentFactory 创建 | 实例关闭后释放所有权 | 是 |
| Run-local context | 每次运行准备 | 运行安全退出 | 否 |

AgentContext 是实例级上下文载体，而不是单次运行状态或 Session 历史的容器。AgentInstance 拥有 Context；Loop、Handler、Tool、Hook 可通过显式参数取得同一个 Arc。实例 Dispose 必须关闭作用域，即使外部仍持有 Arc；不能依赖 Arc 引用计数实现异步资源回收。

```rust
pub type AgentCtx = Arc<AgentContext>;

pub struct AgentContext {
    pub agent_id: AgentId,
    pub parent_agent_id: Option<AgentId>,
    pub agent_name: String,
    pub agent_type: AgentType,
    pub can_use_tools: bool,
    pub system_prompt: String,
    pub session_id: SessionId,
    pub extras: AgentExtras,

    // Runtime 生成的代际身份和执行依赖。
    pub agent_instance_id: AgentInstanceId,
    pub runtime_id: RuntimeId,
    loop_limits: LoopLimits,
    scope: Arc<AgentScope>,
    services: Arc<AgentServices>,
}

pub type AgentExtras = BTreeMap<String, Value>;

pub struct AgentIdentity {
    pub agent_id: AgentId,
    pub agent_instance_id: AgentInstanceId,
    pub session_id: SessionId,
}

impl AgentContext {
    pub fn identity(&self) -> AgentIdentity;
    pub fn scope(&self) -> &AgentScope;
    pub fn services(&self) -> &AgentServices;
    pub fn loop_limits(&self) -> &LoopLimits;
}
```

业务字段在工厂中规范化，由 `Arc<AgentContext>` 跨 Run 共享。`extras` 保存按模块命名空间划分的 JSON 扩展数据，默认空对象。`sessionId` 来自 `runAgent` 路由参数，`agentInstanceId` 和 `runtimeId` 由 Runtime 分配。Coordinator 单独持有运行控制和排队状态。

| AgentContext 字段 | 来源与语义 |
|---|---|
| `agentId`、`parentAgentId` | 来自 `agentOptions`，表示业务身份和可选父 Agent |
| `agentName`、`agentType` | 来自 `agentOptions`，表示名称和类型 |
| `canUsetools`、`systemPrompt` | 来自 `agentOptions`，Rust 对应 `can_use_tools` 和 `system_prompt` |
| `sessionId` | 来自运行入口，同时用作会话插件查找键 |
| `extras` | 来自 `agentOptions`，缺省为空对象 `{}` |

### 4.2 上下文传递

![AgentContext 上下文传递](./agent-runtime-design-v1.2-context-passing.svg)

<details>
<summary>Mermaid 源码</summary>

```text
sequenceDiagram
    participant A as AgentInstance
    participant S as TaskSupervisor
    participant L as LoopEngine
    participant P as Session Plugin
    S->>A: Read shared AgentCtx
    S->>L: runLoop(AgentCtx, RunRequest)
    L->>P: Assemble context by SessionId
    P-->>L: Model context
    L-->>S: RunReport
```

</details>

每次运行使用同一个 AgentCtx，不从全局变量推断当前 Session，不重复创建实例上下文。RunId 等单次执行标识由 RunRequest 或 RunScope 传递，而不是修改 AgentContext 的身份字段。Loop 的 Context Assembly 使用 `sessionId` 从会话服务取得装配结果。

### 4.3 AgentScope

AgentScope 提供 Agent 级能力隔离，可包括事件监听、工具集合、权限配置、Prompt 扩展、Waterfall 注册以及资源释放回调。Runtime 只负责作用域的创建、封闭、清理，不设计这些能力在执行过程中的内部协议。

```rust
#[async_trait]
pub trait AgentSetup: Send + Sync {
    async fn setup(&self, ctx: AgentCtx, scope: &mut ScopeBuilder)
        -> Result<(), AgentError>;
}
```

Setup 在实例发布前完成，失败则撤销已注册资源。ScopeBuilder 只允许构建期注册，不能通过公开 Registry 对尚未发布的实例发起 runAgent；避免 Setup 与实例创建互相等待。运行时动态扩展如有需要，另行定义注册与注销协议。Scope 关闭后，旧 Context 的活动能力必须返回已关闭错误；只读身份仍可访问。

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

Registry 对外只返回已成功初始化的实例。Creating 是内部占位，用于避免并发 `runAgent` 为相同 Session 重复创建；Disposing 的实例保留 Live 映射直到必要资源释放完成，防止新旧实例同时访问同一 Session 资源。Session 历史由会话插件独立持有。若必要资源未能安全隔离，则保留不可复用的阻塞记录，不允许直接覆盖。

### 5.2 runAgent 端到端流程

![runAgent 实例创建与复用](./agent-runtime-design-v1.2-registry-creation.svg)

<details>
<summary>Mermaid 源码</summary>

```text
sequenceDiagram
    participant H as Host
    participant R as AgentRuntime
    participant G as Registry
    participant F as AgentFactory
    participant S as Session Plugin
    participant C as AgentCoordinator
    H->>R: runAgent(sessionId, prompt, agentOptions)
    R->>G: lookup or reserve SessionId
    alt New instance
        R->>F: Build unpublished instance
        F-->>R: AgentInstance
        R->>S: createOrResumeSession(sessionId)
        S-->>R: Session ready
        R->>G: Publish instance
    else Existing instance
        G-->>R: Existing AgentInstance
        R->>S: createOrResumeSession(sessionId)
        S-->>R: Session already loaded
    end
    R->>C: Admit prompt on fixed instance
    C-->>R: Starting or Queued
    R-->>H: RunAgentReceipt
```

</details>

1. 校验 `sessionId`、`prompt` 和 `agentOptions`，在 Registry 的短临界区内取得已有实例或建立 `Creating` 占位。创建者通过 Factory 构造未发布的 AgentInstance，装配 AgentContext、实例级 LoopEngine 和控制句柄。构建阶段只初始化本地结构和依赖。
2. 调用会话插件的 `createOrResumeSession(sessionId)` 并等待就绪。已有内存对象时复用，只有缺失时才从持久化加载或创建。会话插件负责同一 Session 的并发加载合并。并发请求遇到 `Creating` 时等待这一轮创建完成，成功后共享就绪结果。
3. 新实例在会话就绪和作用域初始化成功后，按占位代际发布到同一张 Map。已有实例保持原映射。Runtime 固定此次请求的实例代际，等待结束后重新检查 Runtime 门禁、实例代际与实例入口，再交给 Coordinator 受理。
4. Coordinator 在空闲时分配 RunSlot，由 Supervisor 获得许可后调用该实例的 `runLoop`。同一实例有活动 Run 时先排队，安全退出后再启动下一项。详见第 11、12 节。

Runtime 等待会话插件就绪，持有 SessionId 和会话服务依赖。会话对象、消息历史、加载缓存和持久化均由会话插件管理。以下 Rust 端口把会话插件的成功响应映射为就绪信号。

```rust
#[async_trait]
trait SessionPlugin: Send + Sync {
    async fn create_or_resume_session(&self, session_id: &SessionId)
        -> Result<(), SessionError>;
}
```

构建或会话加载失败时返回对应错误，清理未发布实例并唤醒同一占位的等待者。仅在确认资源隔离后才释放占位，允许后续重试。已有实例遇到会话就绪失败时，本次请求返回错误，原实例继续由 Registry 管理。Shutdown 关闭门禁后，创建任务完成清理和占位结算。Runtime 拥有在途初始化任务，调用方断开只结束自身等待。Registry 锁在每次异步调用前释放，注销须通过 `remove_if_same(session_id, instance_id)` 校验代际。

## 6. 公共 API

### 6.1 Runtime 级接口

对外协议使用 `runAgent(sessionId, prompt, agentOptions)`，Rust 方法使用 `run_agent`。调用成功返回受理回执，最终执行结果通过 `AgentHandle::wait(submission_id)` 获取。

```rust
pub struct AgentRuntime {
    registry: Arc<AgentRegistry>,
    factory: Arc<AgentFactory>,
    session_plugin: Arc<dyn SessionPlugin>,
    lifecycle: Arc<RuntimeLifecycleControl>,
}

impl AgentRuntime {
    pub async fn run_agent(
        &self,
        session_id: SessionId,
        prompt: Prompt,
        agent_options: AgentOptions,
    ) -> Result<RunAgentReceipt, AgentError>;

    pub fn get(&self, session_id: &SessionId) -> Option<AgentHandle>;
    pub fn get_context(&self, session_id: &SessionId) -> Option<AgentCtx>;
    pub async fn abort(&self, session_id: SessionId) -> Result<AbortReceipt, AgentError>;
    pub fn status(&self, session_id: &SessionId) -> Result<AgentSnapshot, AgentError>;
    pub fn list(&self) -> Vec<AgentSnapshot>;
    pub async fn dispose(&self, session_id: SessionId) -> Result<(), AgentError>;
    pub async fn shutdown(&self, mode: ShutdownMode) -> Result<(), AgentError>;
}

pub struct AgentOptions {
    pub agent_id: AgentId,
    pub parent_agent_id: Option<AgentId>,
    pub agent_name: String,
    pub agent_type: AgentType,
    pub can_use_tools: bool,
    pub system_prompt: String,
    pub extras: AgentExtras,
    pub loop_limits: Option<LoopLimits>,
}

pub struct Prompt {
    pub text: String,
    pub client_request_id: Option<ClientRequestId>,
}
```

`prompt` 可直接传字符串，也可传带 `text` 和可选 `clientRequestId` 的对象。协议层统一转换为 Rust 的 `Prompt`，其中 `clientRequestId` 用于请求去重。`loopLimits` 提供可选的轮次与 Token 预算，沿用 Loop 的限制类型，缺省使用插件配置。根 Agent 的 `parentAgentId` 为空。`canUsetools` 表达 Agent 的工具能力上限，实际工具执行仍经过工具和权限服务检查。

同一 `sessionId` 的实例配置在发布后固定。后续调用在触发会话加载前比较规范化的 `agentOptions`，冲突返回 `AgentOptionsConflict`。更新配置通过 `dispose` 后重新运行。同一插件内需要并发运行的父 Agent 与子 Agent 使用不同的 `sessionId`，通过 `parentAgentId` 关联。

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
    pub async fn followup(&self, target: RunId, prompt: Prompt)
        -> Result<RunAgentReceipt, AgentError>;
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

![Agent 实例生命周期](./agent-runtime-design-v1.2-instance-lifecycle.svg)

<details>
<summary>Mermaid 源码</summary>

```text
stateDiagram-v2
    [*] --> Active: setup + publish
    Active --> Disposing: dispose accepted
    Disposing --> Disposed: safe cleanup confirmed
    Disposed --> [*]
```

</details>

创建中的占位不属于已发布 Agent 的生命周期。Active 可以是空闲或执行中。Disposed 表示实例作用域已关闭且必要清理完成；若退出安全性无法证明，保持 Disposing 并报告错误，不发布虚假 Disposed。

### 7.2 执行状态（Loop 模块权威）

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
| LoopStatus | Loop 模块 | LoopControl |
| PendingActions | ActionService | ActionService；Runtime 只投影 |
| AgentStatus | Runtime 对外视图 | 纯派生计算 |

### 7.4 状态观察示例

| 场景 | LoopStatus（观察值） | AgentStatus |
|---|---|---|
| 创建 Run，尚未启动 | None / Idle | Running |
| 正常执行 | Running | Running |
| 等待反馈 | Running | RequireAction（启用投影时） |
| Runtime 接受 Abort，尚未传达 | Running | Interrupting |
| Loop 模块结束，资源尚在回收 | Idle | Running 或 Interrupting |
| Run 结束，下一 Followup 已保留运行资格 | None / Idle | Running |
| 所有工作结束，安全回收完成 | None | Idle |
| Dispose 进行中 | 任意 | Disposing |

普通 Followup 切换不应发布虚假的 Agent Idle。状态通知使用派生快照，不由调用方发送任意 set_status 命令。

## 8. 核心数据结构与所有权

```rust
struct AgentInstance {
    context: AgentCtx,
    coordinator: AgentCoordinatorHandle,
    loop_engine: Arc<LoopEngine>,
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
    accepted: AcceptedInput,
    stage: RunStage,
    cancellation: CancellationToken,
    abort_requested: bool,
    observed_status: Option<LoopStatus>,
    observed_version: u64,
    task: TaskId,
}

struct AcceptedInput {
    id: SubmissionId,
    sequence: u64,
    prompt: Prompt,
}
```

RunStage 记录 Runtime 对 Loop 任务的监督进度。Coordinator 独占 AgentState，跨线程读取使用不可变快照。RunSlot 建立时创建与 RunId 绑定的取消令牌。Supervisor 持有 JoinHandle，Coordinator 记录任务标识并通过实例的 LoopControl 传递取消。AgentContext 使用弱引用或受控消息句柄访问实例侧能力，避免 Arc 环。

## 9. AgentCoordinator 与并发协调

### 9.1 命令模型

```rust
enum AgentCommand {
    RunAgent { prompt: Prompt, mode: RunMode, reply: Reply<RunAgentReceipt> },
    Abort { target: AbortTarget, reply: Reply<AbortReceipt> },
    ReadyToStart { run: RunId, permit: StartPermitSender },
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
- Abort、Dispose 与 Loop 完成通知使用受保护的控制通道或保留容量，不能因普通 `runAgent` 填满队列而永久阻塞。多通道竞争仍以 Coordinator 实际处理顺序为准，并保证普通命令不会无限饥饿。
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

## 10. Loop 模块接入契约

每个 AgentInstance 拥有同一插件内的一个 LoopEngine 及其 LoopControl。`runLoop(agentContext)` 表达共享 AgentContext 的调用关系。Rust 接口另外传入本次 prompt、RunId、SubmissionId 和取消令牌，由 Loop 为这次运行建立独立的 LoopContext。

```rust
struct RunRequest {
    run_id: RunId,
    submission_id: SubmissionId,
    prompt: Prompt,
    cancellation: CancellationToken,
}

impl LoopEngine {
    pub(crate) async fn run_loop(&self, ctx: AgentCtx, req: RunRequest)
        -> Result<RunReport, LoopError>;
}
```

Supervisor 接收 Coordinator 的单次启动许可后检查取消令牌，再调用 `run_loop`。Loop 入口检查取消状态并通过 `LoopControl::begin_run` 取得运行资格，绑定 Runtime 已分配的 RunId。同步发布绑定时复查取消状态。若取消与绑定竞争，由入口复查或针对 RunId 的 `LoopControl::abort` 接力处理。实际 LoopStatus 迁移由 LoopControl 维护。

Loop 的 Context Assembly 按 SessionId 请求会话服务装配当前模型上下文。Loop 返回其 `RunReport` 和 `LoopOutcome`，最后一轮结果的持久化时机由外层与会话服务另行约定。Supervisor 在 Loop 完成必要收尾且任务 Join 完成后生成 `RunExitReport`，Coordinator 据此结算报告和回收 RunSlot。清理无法确认时保留占位并阻止新 Run。

## 11. runAgent 与 Loop 启动

```rust
enum RunMode { Auto, FollowupOf(RunId) }
pub struct RunAgentReceipt {
    pub submission_id: SubmissionId,
    pub instance_id: AgentInstanceId,
    pub disposition: RunAgentDisposition,
}
pub enum RunAgentDisposition { Starting { run_id: RunId }, Queued { sequence: u64 } }
```

`Starting` 表示已预留 RunId 和 RunSlot，`Queued` 表示输入已受理并分配队列序号，待出队时分配 RunId。两者均返回 SubmissionId。默认 `Auto` 在空闲时发起 Loop 任务，忙碌时排入 FIFO。`AgentHandle::followup` 只在目标 Run 仍是当前活动 Run 且入口开放时受理。

![runAgent 与 Loop 启动](./agent-runtime-design-v1.2-submit-start.svg)

<details>
<summary>Mermaid 源码</summary>

```text
sequenceDiagram
    participant R as AgentRuntime
    participant C as AgentCoordinator
    participant S as TaskSupervisor
    participant L as LoopEngine
    R->>C: Admit prompt on ready instance
    alt Active Run exists
        C-->>R: Queued(submissionId)
    else Run slot available
        C->>C: Reserve RunSlot and cancellation token
        C-->>R: Starting(runId, submissionId)
        C->>S: Dispatch task
        S->>C: Request start permit
        alt Start permitted
            C-->>S: Grant permit
            S->>L: runLoop(AgentCtx, RunRequest)
            L-->>S: RunReport
        else Cancelled before start
            C-->>S: Deny permit
        end
        S-->>C: Exited after join and cleanup
    end
```

</details>

```rust
fn accept_run_agent(s: &mut AgentState, prompt: Prompt, mode: RunMode)
    -> Result<Transition, AgentError> {
    ensure_active_and_open(s)?;
    validate_target(s, mode)?;
    if s.active_run.is_some() || s.scheduling_followup {
        ensure_queue_capacity(s)?;
        return enqueue_accepted_input(s, prompt);
    }
    let accepted = allocate_submission(s, prompt);
    Ok(reserve_run_and_start(s, accepted))
}
```

Coordinator 受理时建立完成记录。在检查队列容量和分配新 SubmissionId 之前，先处理客户端幂等键的命中与冲突。请求方取消等待回执时，已受理输入继续执行。调用方通过回执中的 `instance_id` 将后续等待绑定到原实例。

## 12. Followup 具体设计

FollowupQueue 属于 AgentInstance，与其他 Session 完全隔离。每条输入使用独立 SubmissionId，按接收顺序 FIFO；出队时建立新的 RunSlot 并分配新 RunId，AgentCtx 保持不变。

![Followup 调度流程](./agent-runtime-design-v1.2-followup.svg)

<details>
<summary>Mermaid 源码</summary>

```text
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
    H --> I[异步 runLoop · 相同 AgentCtx]
    G -->|否| J[发布 Idle 或继续 Dispose]
    F --> J
```

</details>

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
            tx.merge(reserve_run_and_start(s, next));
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

伪代码仅处理已验证安全退出的情况。队列元素从入队到出队、Loop 调用及终态均有明确所有者；Loop 启动或执行失败时也必须生成 SubmissionReport。队列长度有上限；满时拒绝当前新 prompt，不丢弃既有输入。Abort 期间普通 `runAgent` 默认返回 Interrupting，不加入下一批次；待安全退出后重新打开入口。

## 13. Abort 详细协议

### 13.1 语义

Abort 是中断当前运行和未启动 Followup 的请求，不等于销毁实例。AgentContext、SessionId 映射和 AgentScope 保持有效。外部Loop 模块负责实际执行状态迁移；Runtime 负责登记调度级中断意图、取消后续调度、传递控制请求并等待退出。

```rust
enum AbortTarget { Current, Run(RunId) }
enum AbortDisposition { Accepted, AlreadyInterrupting, NotRunning, StaleRun }
struct AbortReceipt { instance_id: AgentInstanceId, run_id: Option<RunId>, disposition: AbortDisposition }
```

### 13.2 调用链

![Abort 调用链](./agent-runtime-design-v1.2-abort.svg)

<details>
<summary>Mermaid 源码</summary>

```text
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
    Note over C: AgentStatus derives Idle#59; context retained
```

</details>

### 13.3 线性化与竞争

| 场景 | 处理 |
|---|---|
| Prepare 尚未完成 | 记录取消意图，触发已有 token；拒绝后续启动许可 |
| ReadyToStart 到达但未批准启动 | 拒绝许可，监督未启动资源清理 |
| 启动许可已发出 | 立即传递协作取消；执行入口检查 token；不保证已经授权的业务从未开始 |
| Running | 调用该实例的 `LoopControl::abort(run_id)` |
| Loop 已结束但 Runtime 尚未回收 | 可接受调度级 Abort，保留真实 RunOutcome，禁止继续 Followup |
| Runtime 已处理退出且预留下一 Run | Current 作用于新 Run；指定旧 RunId 返回 StaleRun |
| Idle | NotRunning |
| Disposing / Disposed | 由关闭流程管理，返回 Closing / Disposed 或已有中断结果 |

关键区分：Runtime 接受 Abort 并不要求把已经真实完成的执行结果改写成 Interrupted。RunReport 记录 Loop 模块的实际结果；SubmissionReport 另外记录 Runtime 是否接受过 Abort、何时取消待处理输入。Runtime 与 Loop 模块各自在线性化边界提交其职责范围内的事实。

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

状态快照通过 watch 或等价机制发布。LoopStatus 是带来源版本的观测值，可能比Loop 模块权威值稍迟；禁止将其作为启动门禁。AgentStatus 在同一快照内派生，不能与快照中事实自相矛盾。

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

![Dispose 流程](./agent-runtime-design-v1.2-dispose.svg)

<details>
<summary>Mermaid 源码</summary>

```text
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

</details>

重复 Dispose 加入同一完成等待；不得重复释放资源。Registry 注销完成后才返回 Dispose 成功。Dispose 过程中拒绝 runAgent；旧句柄不能复活实例。外部 Arc 仍可存在，但作用域活动能力必须关闭。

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
| 会话准备失败 | 返回 SessionUnavailable，结算创建占位，停止本次输入进入 Coordinator |
| 运行准备或启动失败 | 归集错误与安全退出证明，终结该输入 |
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
    loop_start_timeout: Duration,
    cleanup_timeout: Duration,
    action_projection_enabled: bool,
}

enum AgentError {
    NotFound, Closing, Disposed,
    RuntimeClosed, StaleInstance, StaleRun, QueueFull, Busy,
    Interrupting, InvalidInput, IdempotencyConflict,
    AgentOptionsConflict, SessionUnavailable, SetupFailed, StartFailed, CleanupBlocked,
    CoordinatorUnavailable, ReportExpired, UnknownId,
}
```

全局并发限制如启用，Supervisor 使用可取消的许可等待；不能阻塞 Coordinator。排队等待全局许可期间 RunSlot 仍然存在，AgentStatus 为 Running，Abort 能立即取消许可等待。默认限额数值由宿主配置，不在架构层写死。

幂等记录以 AgentInstanceId 和客户端键为索引，比较 prompt 内容和请求模式。同键同请求返回原回执，同键异请求返回 IdempotencyConflict。幂等历史按实例有界保留，超过保留期的请求按新请求处理。所有已接受输入必须有确定的终态或明确的仍待清理状态。

## 19. Rust 模块划分

```text
agent-plugin/
└── src/
    ├── lib.rs            # 统一插件注册与卸载
    ├── runtime/
    │   ├── mod.rs        # AgentRuntime 公共 API
    │   ├── registry.rs   # SessionId → AgentInstance
    │   ├── agent.rs      # AgentInstance / AgentHandle
    │   ├── context.rs    # AgentOptions / AgentContext
    │   └── coordinator.rs
    └── agent_loop/
        ├── mod.rs        # LoopEngine / run_loop
        ├── control.rs    # LoopControl / RunGuard
        └── context.rs    # 每次 Run 的 LoopContext
```

宿主注册一个 Agent 插件并注入会话服务。`runtime` 管理实例创建、运行调度、生命周期和退出等待，`agent_loop` 提供实例级执行入口。插件卸载通过 Runtime 的 `shutdown` 等待实例清理。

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
| T01 | 并发 `runAgent` 同一 Session | 只构建并发布一个实例，会话历史只加载一次 |
| T02 | 不同 Session 并发运行 | Context、Run、队列互相隔离 |
| T03 | Setup 失败 | 不发布实例；部分资源回收 |
| T04 | 同一实例跨三个 Run | AgentCtx 引用一致，RunId 各不相同 |
| T05 | Idle runAgent | 返回 Starting 并建立可取消 RunSlot |
| T06 | 忙碌 runAgent | FIFO 排队，不启动第二个活动 Run |
| T07 | Followup 切换 | 不发布虚假 Idle |
| T08 | 最后退出与 runAgent 并发 | 按提交顺序继续 FIFO 或新建 Run，不丢输入 |
| T09 | Prepare 期间 Abort | 拒绝正常启动，执行未启动清理 |
| T10 | ReadyToStart 与 Abort 竞争 | 先提交者决定许可；已受理取消可见 |
| T11 | 启动许可后 Abort | token 传递有效，禁止继续 Followup |
| T12 | 执行完成与 Abort 竞争 | 保留实际 RunOutcome，调度按受理顺序处理 |
| T13 | 旧 RunId Abort | 不影响下一 Run |
| T14 | 旧实例 Handle Abort | 不影响同 Session 新实例 |
| T15 | 旧实例注销延迟 | 不删除新实例 |
| T16 | Abort 期间 runAgent | 明确拒绝，安全回收后重新开放 |
| T17 | Abort 后再次 runAgent | Context 保留，新 Run 正常启动 |
| T18 | Dispose 期间 `runAgent` | 禁止新旧实例重叠 |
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
| T29 | Shutdown 与首次 `runAgent` 并发 | 创建结果发布受全局门禁约束 |
| T30 | Graceful Shutdown | 排空已受理输入，不接收新输入 |
| T31 | AbortActive Shutdown | 所有实例关闭入口并协作取消 |
| T32 | 控制通道与普通队列饱和 | Abort / 退出通知仍能推进 |
| T33 | 幂等 runAgent 重试 | 相同键不重复入队，冲突明确拒绝 |
| T34 | Coordinator 故障 | 外部监督关闭入口并隔离遗留资源 |
| T35 | 新实例会话加载失败 | 未发布实例，释放安全占位，不调用 Loop，后续可重试 |
| T36 | 同 Session 不同 AgentOptions | 返回 AgentOptionsConflict，原上下文保持有效 |
| T37 | 再次运行已加载 Session | 会话插件复用内存对象，Runtime 复用同一实例 |
| T38 | 会话就绪等待期间开始 Shutdown | 请求无法越过关闭门禁，未发布实例统一清理 |

### 20.3 接口覆盖核对

| 边界 | Rust 责任锚点 | 验收场景 |
|---|---|---|
| Host 统一运行入口、实例配置冲突和请求幂等 | `runtime::AgentRuntime::run_agent`、`runtime::coordinator::accept_run_agent` | T05、T06、T33、T36 |
| Session 就绪与实例发布 | `runtime::SessionPlugin::create_or_resume_session`、`runtime::registry::AgentRegistry` | T01、T35、T37、T38 |
| 同一实例共享上下文、每次运行独立结算 | `runtime::agent::AgentInstance`、`agent_loop::LoopEngine::run_loop` | T04、T07、T22 |
| 启动与取消的竞争 | `runtime::coordinator::AgentCommand::ReadyToStart`、`agent_loop::control::LoopControl::abort` | T09–T13 |

## 21. 实施顺序与评审事项

第一阶段实现 AgentContext、AgentInstance、Registry、Factory 和会话就绪端口，验证并发创建、加载失败回滚和作用域销毁。

第二阶段接通 Coordinator、Supervisor 和实例级 LoopEngine，实现 runAgent、Abort、Wait、状态派生以及退出结算。

第三阶段：Followup FIFO、完成记录、事件发布、ActionProjection；验证状态切换和 Run 隔离。

第四阶段：Shutdown、异常监督、资源限制、幂等和并发压力测试。

工程评审项包括实例与队列容量、允许继续 Followup 的 StopReason、清理失败的资源隔离，以及事件和幂等记录保留期。Rust 片段用于表达接口和并发约束，实际接口与竞态测试在实施联调时验证。

## 22. V1.1 → V1.2 变更摘要

| 项目 | V1.1 | V1.2 |
|---|---|---|
| Runtime | 单任务链协调 | runAgent 按 Session 创建或复用 AgentInstance |
| 核心对象 | Execution | AgentInstance |
| AgentContext | 未作为核心实例对象 | 显式全链路传递、跨 Run |
| Registry | 无 | SessionId → AgentInstance，会话插件持有历史数据 |
| 调度器 | RuntimeCoordinator | 每 Agent 一个 AgentCoordinator |
| Followup | Execution 级 | Agent 实例级 FIFO |
| ExecutionId | 强制 | 可选扩展 |
| Abort | ExecutionId | SessionId 路由，可指定 RunId |
| 生命周期 | 任务链状态 | AgentLifecycle + RunSlot 事实 |
| 执行状态 | 与调度边界尚需明确 | Loop 模块唯一权威 |
| AgentStatus | 独立状态表达 | Runtime 派生快照 |
| Scope | 未明确 | Agent 级创建与关闭 |
