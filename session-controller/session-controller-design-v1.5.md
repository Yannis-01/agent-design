# Session State 插件与 Session Work 调度开发设计 V1.5

> X-Agent Session 级状态、客户端 Work 排队、Runtime 输入接管和互斥命令调度
>
> 文档类型：开发指导与接口契约
>
> 版本：V1.5
>
> 本文在 V1.4 基础上补充 `session-state` 插件的完整职责、依赖关系、数据结构、服务方法、事件协议、调度状态机、Prompt 和 Compact 端到端流程，以及实现和测试要求。

---

## 1. 设计目标

本设计的目标是提供一个所有业务插件都可以依赖的 Session 级底层能力。它统一管理：

- SessionStatus。
- 客户端 Prompt 和互斥命令的 FIFO 排队。
- Work 的 Pending、Running 生命周期。
- Runtime 对客户端 Prompt 的领取和接管。
- Compact 等互斥命令的执行资格。
- CancellationToken 的创建和取消。
- SessionWorkReadyEvent 和 SessionWorkConsumedEvent。
- 队列快照、事件事实、重试和恢复所需的状态。

本设计同时保留 Runtime 的 SteeringQueue。两类队列有明确边界：

- `SessionWorkQueue` 是客户端 Work 的权威队列。
- `Runtime SteeringQueue` 是 Runtime 的输入缓冲。

客户端 Prompt 必须先进入 SessionWorkQueue。只有被 Runtime `acquire` 后，才允许进入 SteeringQueue。子代理返回、Goal 唤醒和 Runtime 内部消息不创建客户端 Work，直接进入 Runtime。

---

## 2. 最终生命周期模型

所有客户端 Work 使用以下生命周期：

```text
enqueue
  -> Pending
  -> acquire
  -> Running + Reserved
  -> Runtime 接管并放入 SteeringQueue
  -> consume
  -> Running + Consumed
  -> release
  -> 删除
```

异常路径：

```text
Running + Reserved
  -> requeue
  -> Pending
```

### 2.1 方法语义

| 方法 | 语义 | 是否发送 Consumed |
|---|---|---:|
| `enqueue` | 创建 Pending Work | 否 |
| `acquire` | 领取 Work，Pending 变为 Running | 否 |
| `consume` | Work 进入 Loop 或正式执行上下文 | 是，一次 |
| `release` | 执行责任结束，删除 Work | 否 |
| `requeue` | 未消费 Work 恢复 Pending | 否 |
| `remove_pending` | 删除尚未领取的 Pending Work | 否 |

`Running` 不等于 `Consumed`。Work 可能已经被 Runtime 领取，但还停留在 SteeringQueue 中。此时当前 Run 可能在最后一个 Turn 结束，Work 仍然需要恢复为 Pending。

### 2.2 Consumed 定义

Consumed 表示客户端 Work 已经正式移交给目标执行上下文。

- Prompt 在成功加入 LoopContext 或当前 Turn 的输入集合后调用 `consume`。
- Compact 在业务插件正式开始执行时调用 `consume`。
- `acquire` 不发送 Consumed。
- 仅进入 SteeringQueue 不发送 Consumed。
- `release` 不发送 Consumed。

Prompt 的 Consumed 事件用于通知客户端将消息从排队区域移动到正式显示区域。

---

## 3. 新增插件：session-state

### 3.1 插件定位

`session-state` 是底层公共能力插件。它不执行 Prompt、Compact 或其他业务操作，只提供 Session 级状态和 Work 调度能力。

它是一个状态协调服务，不是 AgentRuntime，也不是通用任务执行器。

### 3.2 session-state 自身依赖

`session-state` 只依赖基础设施和基础类型，不依赖任何业务插件：

```text
core plugin/runtime contract
SessionId、RunId、PluginId、PrincipalId 等基础类型
EventBus / Waterfall 基础设施
Cancellation 基础设施
SessionStateStore
              │
              ▼
      ┌─────────────────┐
      │  session-state  │
      │ Service / Queue │
      └─────────────────┘
```

`session-state` 不依赖：

- AgentRuntime。
- AgentLoop。
- SessionController。
- Compact 插件。
- 子代理插件。
- Goal 插件。
- 任意具体 Command 实现。

### 3.3 业务插件依赖关系

依赖方向统一为“业务插件依赖 session-state”。箭头指向被依赖方：

```text
┌──────────────────┐       ┌──────────────────┐       ┌──────────────────┐
│  agent-runtime   │       │ compact/plugin   │       │ other commands   │
│ Run/Steer/Ready  │       │ acquire/release  │       │ acquire/release  │
└────────┬─────────┘       └────────┬─────────┘       └────────┬─────────┘
         │                          │                          │
         └──────────────────────────┼──────────────────────────┘
                                    ▼
                         ┌─────────────────────┐
                         │    session-state    │
                         │ Service / Queue     │
                         │ Status / Events     │
                         └─────────────────────┘

┌──────────────────┐
│ session-controller│ ────────────────────────────────┘
│ API / SSE         │
└──────────────────┘

┌──────────────────┐       ┌──────────────────┐
│   subagent/goal  │ ─────>│  agent-runtime   │
│ internal inputs   │       │ internal wakeup  │
└──────────────────┘       └──────────────────┘

┌──────────────────┐
│    agent-loop    │ ─────>│ loop contracts   │
│ LoopContext/Turn │       │ and LLM Delegate │
└──────────────────┘
```

`agent-runtime` 同时依赖 `agent-loop` 的 Loop 契约。`agent-loop` 不依赖 `session-state`，Runtime 在 Loop 扩展点调用 SessionStateService。

### 3.4 依赖方向

| 模块 | 依赖 | 主要职责 |
|---|---|---|
| `session-state` | 基础类型、Store、EventBus、Cancellation | Session 状态、Work 队列、Token 和事件 |
| `session-controller` | `session-state`、API 契约 | HTTP/API 受理和状态查询 |
| `agent-runtime` | `session-state`、AgentLoop 契约、Runtime 输入队列 | Run、Ready 调度、SteeringQueue、状态更新 |
| `compact` | `session-state`、Compact 执行服务 | Compact 参数校验、执行和安全释放 |
| 其他互斥命令插件 | `session-state` | Command 入队、领取、执行和释放 |
| 子代理/Goal | `agent-runtime` | 内部消息投递和内部唤醒 |
| `agent-loop` | Loop contracts、LLM Delegate | Loop、Turn、上下文和模型调用 |

### 3.5 反向依赖禁止

以下依赖必须禁止：

```text
session-state -> agent-runtime
session-state -> compact
session-state -> session-controller
session-state -> agent-loop
```

否则 SessionState 无法作为底层公共能力复用，也无法独立测试。

---

## 4. 插件职责边界

### 4.1 session-state

负责：

1. 每个 Session 的 SessionState。
2. SessionStatus 查询和状态事实保存。
3. SessionWorkQueue 的 FIFO 管理。
4. Command 未完成唯一性检查。
5. Prompt 连续兼容前缀的领取。
6. WorkToken 和 CancellationToken 创建。
7. acquire、consume、release、requeue 原子操作。
8. ReadyEvent 和 ConsumedEvent 的事实登记。
9. 队列快照和可见事件投影。
10. 内部 Run 的最小执行占用记录。
11. Abort 的取消信号触发。
12. 旧 Token、旧 RunId 和旧 generation 校验。

不负责：

- 启动 AgentLoop。
- 解析 Prompt。
- 执行 Compact。
- 调用 LLM。
- 操作 Runtime SteeringQueue。
- 发送业务结果。
- 决定子代理如何唤醒主 Agent。

### 4.2 session-controller

负责：

- HTTP/SDK 请求入口。
- 鉴权和参数校验。
- 将客户端 Prompt、Compact 和其他 Command 转换为 `EnqueueRequest`。
- 查询 Session 状态和队列快照。
- 保持现有 `/compact` 入参兼容。
- 将 SessionState 的事件转换为现有 SSE 协议。

不负责：

- 自己维护另一份队列。
- 自己标记 Work Running。
- 自己发送 Prompt Consumed。
- 绕过 SessionState 直接执行互斥命令。

### 4.3 agent-runtime

负责：

- 监听 SessionWorkReadyEvent。
- 在 Runtime 串行调度边界调用 `acquire`。
- 决定 Prompt 进入当前 Run 的 SteeringQueue，还是启动新 Run。
- 维护 SteeringQueue。
- 在 Loop 输入边界调用 `consume`。
- 在 Run 结束时对未消费输入调用 `requeue`。
- 在 Run 安全结束时释放或结束 Runtime 执行占用。
- 更新 SessionStatus。
- 投递子代理和 Goal 内部消息。

不负责：

- 直接修改 SessionWorkQueue 内部字段。
- 自己发送 SessionWorkConsumedEvent。
- 让 Prompt 越过 Command 屏障。
- 让内部 Run 与 Compact 并行。

### 4.4 Compact 插件

负责：

- 接收现有 `/compact` 请求。
- 校验请求主体。
- 调用 `session_state.acquire(Command("compact"))`。
- Compact 正式开始时调用 `consume`。
- 执行 Compact。
- 在安全收尾后调用 `release`。

不负责：

- 自己查找并修改队列元素。
- 自己发 ReadyEvent。
- 自己决定是否可以越过 Prompt。
- 修改 SessionStatus。

### 4.5 agent-loop

负责：

- LoopContext。
- Turn 和 Phase。
- Model Request Before Waterfall。
- LLM 请求。
- 工具执行和结果处理。

AgentLoop 不直接依赖 SessionWorkQueue。Runtime 通过 Loop 扩展点将已准备好的输入加入 LoopContext，并在成功接管后调用 session-state Service。

---

## 5. 核心数据结构

### 5.1 SessionState

```rust
struct SessionState {
    session_id: SessionId,
    status: SessionStatus,
    queue: SessionWorkQueue,
    active_run: Option<ActiveRun>,
    version: u64,
}

enum SessionStatus {
    Idle,
    Busy,
    RequiresAction,
}

struct ActiveRun {
    run_id: RunId,
    owner: PluginId,
    accepting_input: bool,
    cancellation: CancellationSource,
}
```

`active_run` 解决 Prompt 被 consume 后 Run 仍未结束的问题。Prompt Work 可以删除，ActiveRun 仍然阻止 Compact 获取执行资格。

`version` 用于状态变化检测和事件顺序检查。

### 5.2 SessionWorkQueue

```rust
struct SessionWorkQueue {
    works: VecDeque<SessionWork>,
    pending_command: Option<WorkId>,
    running_work: HashMap<WorkId, RunningWorkRecord>,
}

struct RunningWorkRecord {
    work_id: WorkId,
    generation: u64,
    owner: PluginId,
    handoff: HandoffState,
    cancellation: CancellationSource,
}
```

这里的 `pending_command` 和 `running_work` 是索引，不是第二个队列。权威顺序仍然由 `works` 保证。

### 5.3 SessionWork

```rust
struct SessionWork {
    work_id: WorkId,
    session_id: SessionId,
    owner: PluginId,
    kind: WorkKind,
    status: WorkStatus,
    handoff: HandoffState,
    payload: WorkPayload,
    display: Option<WorkDisplay>,
    queued_at: Timestamp,
    generation: u64,
    principal: PrincipalId,
}

enum WorkKind {
    Prompt,
    Command(CommandName),
}

struct CommandName(String);

enum WorkStatus {
    Pending,
    Running,
}

enum HandoffState {
    Reserved,
    Consumed {
        consumed_at: Timestamp,
        run_id: Option<RunId>,
    },
}
```

### 5.4 SteeringInput

```rust
struct SteeringInput {
    input_id: InputId,
    prompt: Prompt,
    source: InputSource,
    work_ref: Option<WorkRef>,
    work_token: Option<WorkToken>,
}

struct WorkRef {
    session_id: SessionId,
    work_id: WorkId,
    generation: u64,
}

enum InputSource {
    Client,
    Subagent,
    Goal,
    Internal,
}
```

### 5.5 Token

```rust
struct WorkToken {
    session_id: SessionId,
    work_id: WorkId,
    generation: u64,
    owner: PluginId,
}

struct CancellationToken {
    session_id: SessionId,
    work_id: WorkId,
    generation: u64,
}
```

Token 的字段应为私有字段。业务插件只能使用 Service 返回的 Token。

---

## 6. SessionStatus 和执行占用

### 6.1 状态含义

| SessionStatus | 含义 |
|---|---|
| `Idle` | 没有正在执行的 Agent Run |
| `Busy` | Agent Run 正在执行 |
| `RequiresAction` | Agent Run 正在等待外部反馈 |

`SessionStatus` 表示 AgentRuntime 的运行事实，不等价于 WorkStatus。

例如 Compact 正在执行时，SessionStatus 可以仍为 Idle，因为 Compact 不属于 Agent Run。Compact 的互斥性由 Running Command 记录保证。

### 6.2 Agent Run 启动

客户端 Prompt 启动新 Run 时，Runtime 必须在 acquire 和 Run 启动边界登记 active_run。

内部子代理或 Goal 启动新 Run 时，必须调用：

```rust
fn begin_internal_run(
    &self,
    request: BeginInternalRunRequest,
) -> Result<RunLease, RunAcquireError>;
```

```rust
struct BeginInternalRunRequest {
    session_id: SessionId,
    run_id: RunId,
    owner: PluginId,
}
```

SessionState 在原子边界内检查：

- 当前没有 active_run。
- 当前没有 Running Command。
- 当前没有更早的客户端 Command 需要优先执行。

### 6.3 Agent Run 结束

```rust
fn finish_run(
    &self,
    request: FinishRunRequest,
) -> Result<(), RunFinishError>;

struct FinishRunRequest {
    session_id: SessionId,
    run_id: RunId,
}
```

Runtime 必须先关闭输入、drain 未消费 SteeringInput、requeue 未消费 Work，再调用 `finish_run` 清除 active_run。

清除 active_run 后，SessionState 重新检查 FIFO 队首并按需发送 ReadyEvent。

---

## 7. SessionStateService 方法签名

### 7.1 Service 定义

```rust
trait SessionStateService: Send + Sync {
    fn enqueue(
        &self,
        request: EnqueueRequest,
    ) -> Result<WorkId, EnqueueError>;

    fn acquire(
        &self,
        request: AcquireRequest,
    ) -> Result<Vec<AcquiredWork>, AcquireError>;

    fn consume(
        &self,
        token: WorkToken,
        context: ConsumeContext,
    ) -> Result<(), ConsumeError>;

    fn consume_many(
        &self,
        tokens: Vec<WorkToken>,
        context: ConsumeContext,
    ) -> Result<(), ConsumeError>;

    fn release(
        &self,
        token: WorkToken,
    ) -> Result<(), ReleaseError>;

    fn requeue(
        &self,
        token: WorkToken,
    ) -> Result<(), RequeueError>;

    fn remove_pending(
        &self,
        request: RemovePendingRequest,
    ) -> Result<(), RemoveError>;

    fn abort(
        &self,
        request: AbortRequest,
    ) -> Result<AbortResult, AbortError>;

    fn snapshot(
        &self,
        session_id: SessionId,
    ) -> Result<SessionWorkSnapshot, SnapshotError>;

    fn get_status(
        &self,
        session_id: SessionId,
    ) -> Result<SessionStatus, StatusError>;
}
```

### 7.2 请求结构

```rust
struct EnqueueRequest {
    session_id: SessionId,
    owner: PluginId,
    kind: WorkKind,
    payload: WorkPayload,
    display: Option<WorkDisplay>,
    principal: PrincipalId,
}

struct AcquireRequest {
    session_id: SessionId,
    owner: PluginId,
    target: AcquireTarget,
    principal: PrincipalId,
}

enum AcquireTarget {
    Prompt {
        run_id: RunId,
        compatibility_key: PromptCompatibilityKey,
    },
    Command {
        name: CommandName,
    },
}

struct AcquiredWork {
    work: SessionWork,
    work_token: WorkToken,
    cancellation_token: CancellationToken,
}
```

### 7.3 ConsumeContext

```rust
struct ConsumeContext {
    session_id: SessionId,
    run_id: Option<RunId>,
    phase: ConsumePhase,
}

enum ConsumePhase {
    LoopInputAccepted,
    CommandExecutionStarted,
}
```

### 7.4 队列查询结构

```rust
struct SessionWorkSnapshot {
    session_id: SessionId,
    session_status: SessionStatus,
    works: Vec<WorkSnapshotItem>,
    version: u64,
}

struct WorkSnapshotItem {
    work_id: WorkId,
    owner: PluginId,
    kind: WorkKind,
    status: WorkStatus,
    display: Option<WorkDisplay>,
    queued_at: Timestamp,
}
```

公开 Snapshot 应隐藏 Token、CancellationSource、payload 中的敏感字段和内部 generation。

### 7.5 错误类型

```rust
enum AcquireError {
    SessionNotFound,
    OwnerMismatch,
    PrincipalMismatch,
    SessionBusy,
    RunNotAcceptingInput,
    CommandAlreadyRunning,
    CommandNotAtHead,
    WorkNotFound,
    NoMatchingWork,
    IncompatiblePrompt,
    AlreadyAcquired,
}

enum ConsumeError {
    TokenExpired,
    WorkNotFound,
    WorkAlreadyConsumed,
    InvalidPhase,
    RunMismatch,
}

enum ReleaseError {
    TokenExpired,
    WorkNotFound,
    WorkNotConsumed,
    OwnerMismatch,
}

enum RequeueError {
    TokenExpired,
    WorkNotFound,
    AlreadyConsumed,
    OwnerMismatch,
}
```

错误必须能区分“尚未到执行条件”和“请求非法”。HTTP 层按照现有协议映射错误，不在 acquire 失败时自动重新 enqueue。

---

## 8. 状态迁移和原子规则

### 8.1 Work 状态机

```text
                 acquire
Pending --------------------------> Running + Reserved
   ^                                      |
   |                                      | consume
   | requeue                              v
   +------------------------------ Running + Consumed
                                          |
                                          | release
                                          v
                                       Removed
```

`Running + Consumed` 不允许回到 Pending。

### 8.2 ReadyEvent 触发

以下操作完成后重新计算可执行队首：

- enqueue。
- release。
- requeue。
- remove_pending。
- SessionStatus 从 Busy 或 RequiresAction 变为 Idle。
- internal Run 完成。

ReadyEvent 只是唤醒提示。业务插件必须重新调用 acquire。

### 8.3 原子临界区

同一 Session 下以下操作必须原子化：

- Command 唯一性检查和 enqueue。
- FIFO 检查和 acquire。
- Work 状态修改和 Token 生成。
- consume 状态修改和 Consumed 事实登记。
- release 和下一队首检查。
- requeue 和 generation 更新。
- active_run 与 SessionStatus 迁移。

业务执行、LLM 请求、网络调用和事件监听器必须在锁外运行。

### 8.4 事件发布顺序

```text
锁内修改权威状态
  -> 记录事件事实和版本
  -> 释放锁
  -> 按顺序发布事件
```

事件发送失败不能回滚 Work 状态。重连时通过 Snapshot 和事件事实补发。

---

## 9. 事件结构

### 9.1 SessionWorkReadyEvent

```rust
struct SessionWorkReadyEvent {
    event_id: EventId,
    session_id: SessionId,
    work_id: WorkId,
    owner: PluginId,
    kind: WorkKind,
    generation: u64,
    queue_version: u64,
}
```

ReadyEvent 允许重复。监听方不能直接执行事件中的 Work，必须用 Service acquire。

### 9.2 SessionWorkConsumedEvent

```rust
struct SessionWorkConsumedEvent {
    event_id: EventId,
    session_id: SessionId,
    run_id: Option<RunId>,
    work_ids: Vec<WorkId>,
    generation: u64,
    phase: ConsumePhase,
    consumed_at: Timestamp,
    queue_version: u64,
}
```

Prompt 使用 `LoopInputAccepted`。Command 使用 `CommandExecutionStarted`。

同一 Work 的 Consumed 事实只能登记一次。批量 Prompt 事件按原 FIFO 顺序携带多个 WorkId。

### 9.3 SessionCommandReadyEvent

```rust
struct SessionCommandReadyEvent {
    event_id: EventId,
    session_id: SessionId,
    work_id: WorkId,
    command: CommandName,
    generation: u64,
    queue_version: u64,
}
```

Compact 到达队首且当前 Session 可以执行时发送该事件。

现有客户端事件 `session.queued_command_consumed` 作为兼容投影继续发送，但内部语义必须标记为 `command_ready`。如果可以升级客户端协议，应改成独立的命令就绪事件。

### 9.4 SessionStatusChangedEvent

```rust
struct SessionStatusChangedEvent {
    event_id: EventId,
    session_id: SessionId,
    run_id: Option<RunId>,
    previous: SessionStatus,
    current: SessionStatus,
    session_version: u64,
}
```

只有 AgentRuntime 可以主动更新 Agent Run 对应的 SessionStatus。SessionState 负责校验、保存和发布。

---

## 10. Prompt 端到端流程

### 10.1 空闲 Session 的首条 Prompt

```text
1. 客户端调用 Prompt API。
2. session-controller 鉴权并调用 enqueue。
3. Prompt 创建为 Pending。
4. SessionState 发送 SessionWorkReadyEvent。
5. agent-runtime 调用 acquire(Prompt)。
6. Prompt 变为 Running + Reserved。
7. Runtime 将 Prompt 放入 SteeringQueue。
8. Runtime 启动 Run，建立 active_run。
9. Loop 首轮输入装配成功，将 Prompt 加入 LoopContext。
10. Runtime 调用 consume(token)。
11. SessionState 发布 SessionWorkConsumedEvent。
12. 客户端将 Prompt 移入正式显示区。
13. Runtime 调用 release(token)，删除 Prompt Work。
14. Run 继续执行，active_run 仍保持占用。
15. Run 安全结束后更新 SessionStatus 为 Idle。
```

首条 Prompt 和后续 Prompt 使用完全相同的方法和事件。

### 10.2 Busy Run 中的 Prompt

队列顺序：

```text
Prompt1 -> Prompt2 -> Compact -> Prompt3
```

Run A 正在处理 Prompt1：

```text
Prompt2、Compact、Prompt3 依次 enqueue
Runtime 确认 Run A 仍接收输入
acquire Prompt2
Prompt2 进入 SteeringQueue
下一次 Loop 输入边界取得 Prompt2
Prompt2 加入 LoopContext
consume Prompt2，发送 consumed
release Prompt2
Compact 保持 Pending，作为 FIFO 屏障
Prompt3 不能越过 Compact
```

当前 Run 已关闭输入时，Prompt2 不 acquire，等 Run 结束后由新 Run 处理。

### 10.3 连续 Prompt 批量处理

```rust
let acquired = session_state.acquire(AcquireRequest {
    session_id,
    owner: AGENT_RUNTIME,
    target: AcquireTarget::Prompt {
        run_id,
        compatibility_key,
    },
    principal,
})?;

runtime.steering.push_batch(acquired.clone());

// Loop 输入边界
session_state.consume_many(
    acquired.iter().map(|x| x.work_token.clone()).collect(),
    ConsumeContext {
        session_id,
        run_id: Some(run_id),
        phase: ConsumePhase::LoopInputAccepted,
    },
)?;
```

批量消费成功后，按每条 Work 的 Token 执行 release，或提供内部优化的 `consume_and_release_many`。公共语义仍然是先 consume，再 release。

### 10.4 Run 结束前未进入 Loop

```text
Prompt 已 acquire 并进入 SteeringQueue
Run 到达最后一个 Turn
Prompt 尚未进入 LoopContext
Runtime 关闭输入并 drain 未消费输入
对每个 WorkToken 调用 requeue
不发送 consumed
finish_run 清除 active_run
SessionState 检查队首并发送 ReadyEvent
```

未消费 Work 保持原 FIFO 位置。旧 Token 失效，下一次 acquire 生成新 Token。

### 10.5 Consume 后失败或 Abort

```text
Prompt 已进入 LoopContext
consume 已完成
客户端已收到 consumed
LLM 请求失败或 Run 被 Abort
安全收尾后 release
按现有报告机制记录失败或取消
```

Consume 后不能 requeue。

---

## 11. Compact 端到端流程

### 11.1 客户端排队

```rust
session_state.enqueue(EnqueueRequest {
    session_id,
    owner: COMPACT_PLUGIN,
    kind: WorkKind::Command(CommandName("compact".into())),
    payload: compact_intent,
    display: Some(WorkDisplay::command("/compact")),
    principal,
})?;
```

同一 Session 已存在未完成 Command 时返回 `CommandAlreadyQueued`。

Compact 不进入 SteeringQueue。

### 11.2 到达队首

Compact 必须满足：

```text
SessionStatus == Idle
active_run == None
没有 Running Work
Compact 是 FIFO 队首
```

SessionState 发送 `SessionCommandReadyEvent`。兼容层向旧客户端发送 `session.queued_command_consumed`。Compact 仍然保持 Pending。

### 11.3 `/compact` 调用和 Acquire

```rust
async fn compact_api(request: CompactRequest) -> Result<CompactResult> {
    authorize_compact(&request)?;

    let items = session_state.acquire(AcquireRequest {
        session_id: request.session_id,
        owner: COMPACT_PLUGIN,
        target: AcquireTarget::Command {
            name: CommandName("compact".into()),
        },
        principal: request.principal,
    })?;

    let item = exactly_one(items)?;

    session_state.consume(
        item.work_token.clone(),
        ConsumeContext {
            session_id: request.session_id,
            run_id: None,
            phase: ConsumePhase::CommandExecutionStarted,
        },
    )?;

    let result = compact_service.execute(
        request,
        item.cancellation_token,
    ).await;

    session_state.release(item.work_token)?;
    result
}
```

`/compact` 不需要 WorkId。SessionState 通过 SessionId、owner 和 CommandName 定位当前唯一的未完成 Command。

Acquire 失败时不能自动 enqueue。提前调用、重复调用或命令不匹配都返回明确错误。

### 11.4 Compact 完成

```text
Compact 安全结束
→ release(token)
→ 删除 Compact Work
→ 检查下一 FIFO Work
→ Prompt 出现时发送 SessionWorkReadyEvent
→ agent-runtime acquire 并启动下一 Run
```

Compact 的 SessionStatus 可以保持 Idle。Compact 的互斥由 Running Command 和 active_run 检查保证。

---

## 12. 子代理、Goal 和内部唤醒

### 12.1 主 Agent 正在运行

子代理返回不创建 SessionWork：

```rust
runtime.steering.push(SteeringInput {
    input_id,
    prompt,
    source: InputSource::Subagent,
    work_ref: None,
    work_token: None,
});
```

下一次 Loop 输入边界直接消费，不发送客户端 queued 或 consumed。

### 12.2 主 Agent 空闲

Runtime 可以使用：

```rust
session_execution.begin_internal_run(BeginInternalRunRequest {
    session_id,
    run_id,
    owner: AGENT_RUNTIME,
})?;
```

SessionState 在原子边界内检查没有 active_run、没有 Running Command，也没有更早的客户端 Command 需要优先执行。

### 12.3 Compact 执行期间

内部消息可以暂存在 Runtime 内部缓冲，但不能启动与 Compact 并行的新 Run。Compact release 后，Runtime 重新检查内部缓冲并决定是否启动。

---

## 13. Abort、失败和恢复

### 13.1 Abort

Abort 只触发取消信号，不代表执行已经结束：

```text
Abort API
→ SessionState 查找 ActiveRun 或 Running Work
→ 锁外触发 CancellationToken.cancel
→ 业务停止和清理
→ 未 consume Work 调用 requeue
→ 已 consume Work 调用 release
```

### 13.2 acquire 后投递失败

```text
acquire 成功
→ SteeringQueue 投递失败
→ requeue(token)
→ 不发送 consumed
```

### 13.3 LoopContext 装配失败

如果 Prompt 尚未进入 LoopContext，移除 SteeringInput 并 requeue。已经进入 LoopContext 后按已 consume 处理。

### 13.4 进程恢复

- Pending Work 继续调度。
- Running + Reserved Work 如果无法确认 Runtime 仍持有，恢复为 Pending。
- Running + Consumed Work 根据业务执行记录完成 release，或进入受控恢复。
- SSE 失败不能回滚事实。
- 事件重投必须按 event_id、work_id、generation 去重。
- 恢复不能重复执行已 consume 的 Prompt。

---

## 14. 对外事件和客户端显示

### 14.1 Prompt

```text
enqueue
→ 客户端排队区显示
→ consume
→ SessionWorkConsumedEvent
→ 客户端移动到正式显示区
```

Prompt 进入 SteeringQueue 时不移动显示区。

### 14.2 Compact

```text
enqueue
→ 客户端排队区显示
→ SessionCommandReadyEvent
→ 兼容投影为 session.queued_command_consumed
→ 客户端调用 /compact
→ Compact 执行
```

如果协议可以升级，应使用独立的 `session.command_ready` 事件。旧事件名只能作为兼容别名，不能继续在内部表示所有类型的真实消费。

### 14.3 快照

公开快照只返回客户端需要的信息：

- SessionId。
- WorkId 或现有 commandUuid。
- WorkKind。
- Pending/Running 的公开状态。
- display。
- queued_at。
- SessionStatus。

不得返回：

- WorkToken。
- CancellationSource。
- 原始权限主体。
- 内部 payload。
- 内部 generation，除非协议明确需要。

---

## 15. 实施顺序

### 阶段一，公共契约

1. 创建 `session-state` 插件。
2. 定义 SessionId、WorkId、RunId、PluginId 和 PrincipalId 依赖。
3. 定义 WorkKind、WorkStatus、HandoffState、Token 和错误类型。
4. 定义 Ready、Consumed、CommandReady 和 StatusChanged 事件。

### 阶段二，队列状态机

1. 实现 SessionStateStore。
2. 实现单 Session 原子修改。
3. 实现 FIFO 和 Command 唯一性。
4. 实现 acquire、consume、release、requeue。
5. 实现 generation 和旧 Token 校验。
6. 实现 Snapshot 和事件事实记录。

### 阶段三，Prompt 接入

1. Prompt API 统一调用 enqueue。
2. AgentRuntime 监听 ReadyEvent。
3. Runtime 将 acquire 结果投递 SteeringQueue。
4. Loop 输入边界调用 consume。
5. Run 收尾对未消费输入调用 requeue。
6. 迁移 SessionStatus 和 active_run 更新。

### 阶段四，Compact 接入

1. Compact 排队接口调用 enqueue。
2. Compact 队首时发送 CommandReady。
3. 兼容投影现有 `session.queued_command_consumed`。
4. `/compact` 调用 acquire。
5. Compact 正式开始时 consume。
6. 安全完成后 release。

### 阶段五，内部输入和恢复

1. 子代理和 Goal 直接进入 Runtime SteeringQueue。
2. 内部 Run 使用 begin_internal_run 和 finish_run。
3. 接入 Abort。
4. 接入事件重投、快照恢复和进程恢复。
5. 关闭旧的重复状态和队列事件源。

---

## 16. 验收测试

### 16.1 队列和 Token

- Prompt 入队生成 Pending。
- 同一 Session 第二个未完成 Command 被拒绝。
- 连续兼容 Prompt 批量 acquire。
- 批量 acquire 遇到 Command 停止。
- acquire 成功不发送 Consumed。
- SteeringQueue 投递成功不发送 Consumed。
- LoopContext 接管后 consume 发送一次。
- consume 后 release 删除 Work。
- 未 consume 的 Running Work 可以 requeue。
- 已 consume 的 Work 不能 requeue。
- 旧 generation Token 不能操作新一轮 Work。

### 16.2 Prompt

- Idle 时首条 Prompt 与后续 Prompt 使用同一流程。
- Busy 时可接收输入的 Run 可以 acquire Prompt。
- Run 已关闭输入时 Prompt 保持 Pending。
- `Prompt1 -> Prompt2 -> Compact -> Prompt3` 中 Prompt3 不能越过 Compact。
- 批量 Prompt 保留 WorkId 和 SubmissionId 顺序。
- Run 结束时未消费 Prompt 恢复 Pending。
- Consume 后 LLM 失败不重新入队。
- Abort 前未 consume 的 Prompt requeue。
- Abort 后已 consume 的 Prompt release。

### 16.3 Compact

- Compact 排队时不进入 SteeringQueue。
- Compact 到达队首且 Session 可执行时发送 CommandReady。
- `/compact` 未到队首时 acquire 失败。
- `/compact` 不需要 WorkId。
- 重复 `/compact` 不重复执行。
- Compact 执行期间不能启动新的 Agent Run。
- Compact release 后可以唤醒后续 Prompt。

### 16.4 内部输入和恢复

- 子代理输入不创建客户端 Work。
- 子代理输入不发送客户端 Consumed。
- 内部 Run 不能与 Compact 并行。
- SSE 发送失败不改变队列事实。
- 事件重投可以按 event_id 去重。
- 恢复不会重复执行已经 consume 的 Prompt。
- SessionStatus 旧 Run 的迟到更新不能覆盖新 Run。

---

## 17. 开发约束总结

1. 所有客户端 Prompt 和 Command 必须先进入 SessionWorkQueue。
2. SessionWorkQueue 是客户端 Work 的唯一权威来源。
3. SteeringQueue 只保存已 acquire 的客户端输入和内部输入。
4. acquire 只表示领取，不发送 Consumed。
5. 进入 LoopContext 后才调用 consume。
6. consume 只发送一次真实的 Prompt Consumed。
7. release 表示执行责任结束并删除 Work。
8. 未进入 Loop 的 Work 使用 requeue。
9. 已 consume 的 Work 不允许 requeue。
10. Command 不能注入当前 Loop，必须等待 Agent Run 完整结束。
11. 子代理和 Goal 不创建客户端 Work。
12. 内部 Run 必须经过 Session 级执行占用检查。
13. SessionState 不依赖任何具体业务插件。
14. 业务执行和网络调用必须在 SessionState 原子锁外执行。
15. 事件发送失败不能回滚已经提交的队列事实。

---

## 18. 已知限制

- Rust 代码是接口级伪代码，实际生命周期、错误类型和异步 trait 需要结合项目框架调整。
- Cordis Service 注册、Waterfall、EventBus 的具体注册方式需要在实现阶段核对现有插件规范。
- 现有 `session.queued_command_consumed` 对 Compact 的语义是命令就绪，建议后续升级为独立 `session.command_ready`。
- `/compact` 不携带 WorkId 时，无法完全区分跨批次的迟到同名请求。当前方案依赖同一 Session 同时最多一个未完成 Command 和调用主体校验。
- 进程恢复是否能恢复 Running + Consumed Work，取决于 Runtime 执行记录和现有 recovery 机制。

---

## 19. 最终方案

```text
客户端 Prompt
  -> session-state.enqueue
  -> SessionWorkQueue Pending
  -> SessionWorkReadyEvent
  -> agent-runtime.acquire
  -> Runtime SteeringQueue
  -> Loop 输入边界
  -> session-state.consume
  -> SessionWorkConsumedEvent
  -> session-state.release
  -> Work 删除
```

```text
客户端 Compact
  -> session-state.enqueue
  -> SessionWorkQueue Pending
  -> SessionCommandReadyEvent
  -> 兼容 session.queued_command_consumed
  -> 客户端调用 /compact
  -> session-state.acquire
  -> session-state.consume
  -> Compact 执行
  -> session-state.release
  -> 后续 Work Ready
```

```text
子代理或 Goal 内部输入
  -> Runtime SteeringQueue
  -> Loop 输入边界
  -> 不创建 SessionWork
  -> 不发送客户端 Consumed
```

这套方案通过 `session-state` 提供统一底层能力，同时保留 Runtime 的现有输入缓冲和内部唤醒机制。最关键的统一边界是：

```text
acquire = 领取
consume = 进入执行上下文并通知客户端
release = 责任结束并删除 Work
requeue = 未接管时恢复排队
```
