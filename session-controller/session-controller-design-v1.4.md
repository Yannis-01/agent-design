# SessionState 与 SessionWorkQueue 开发设计 V1.4

> X-Agent Session 级客户端排队、Runtime 输入接管与互斥命令调度设计
>
> 版本：V1.4，开发指导稿
>
> 本版基于 V1.3 的 SessionWorkQueue 方案，补齐 Runtime SteeringQueue、Work 接管、Loop 消费、Consumed 事件和 Run 收尾之间的契约。代码使用 Rust 概要伪代码，名称和字段用于指导实现，最终类型以项目公共契约为准。

## 1. 目标和范围

本设计解决以下问题：

- 所有客户端 Prompt 和互斥命令统一进入 SessionWorkQueue。
- Runtime 保留 SteeringQueue，承载已接管的客户端 Prompt 和内部输入。
- Prompt 被 Runtime 真正放入 Loop 上下文时发送 Consumed，客户端据此把消息移入显示区。
- Compact 等互斥命令等待当前 Run 完整结束后执行。
- 获取、接管、完成、撤回都由 session-state 插件服务提供。
- 内部子代理和 Goal 消息不创建客户端 Work，也不发送公开 Consumed。
- 覆盖 acquire 后未进入 Loop、Run 提前结束、Abort、重复通知和并发竞争。

本设计不改变现有 `/compact` 入参，不要求客户端提交 WorkId，也不要求 AgentLoop 直接依赖 SessionStateService。

## 2. 核心结论

### 2.1 两个队列

`SessionWorkQueue` 是客户端 Work 的权威队列，负责 FIFO、互斥、Work 生命周期和队列事件。

`Runtime SteeringQueue` 是 Runtime 输入缓冲，负责保存已经被 Runtime 接管、等待 Loop 输入边界消费的 Prompt，以及子代理、Goal 和其他内部输入。

SteeringQueue 不负责 FIFO、Command 屏障、Consumed 事件或 Work 删除。

### 2.2 统一 Work 生命周期

```text
enqueue
  -> Pending
  -> acquire
  -> Running + Reserved
  -> 投递 Runtime SteeringQueue
  -> consume
  -> Running + Consumed
  -> release
  -> 删除
```

- `enqueue` 创建排队记录。
- `acquire` 表示业务插件领取了 Work，不能发送 Consumed。
- `consume` 表示 Work 已进入目标执行上下文，发送一次 Consumed。
- `release` 表示业务责任结束，删除 Work。
- `requeue` 只处理已 acquire、但尚未 consume 的 Work。

`Running` 不等于 `Consumed`。Work 可能已经被 Runtime 领取，但仍停留在 SteeringQueue 中。

### 2.3 Consumed 定义

Consumed 表示客户端 Work 已经正式移交给目标执行上下文。

Prompt 的发送边界是成功加入当前 LoopContext 或当前 Turn 的输入集合之后，通常位于 Model Request Before Waterfall。

Compact 没有 Loop 输入边界。Compact 的客户端兼容事件表示“命令已就绪，可以调用 `/compact`”，它不是 Prompt 的实际 Loop 消费事件。

## 3. 系统架构和依赖

```text
Client / HTTP / SDK
        |
        v
SessionController / 业务入口
        |
        | enqueue、命令接口
        v
session-state
  SessionStateService
  SessionStatus
  SessionWorkQueue
        |
        | SessionWorkReadyEvent
        v
AgentRuntime
  Run 调度
  Runtime SteeringQueue
        |
        | Loop 输入边界
        v
AgentLoop
```

依赖方向：

```text
AgentRuntime ─────┐
Compact ──────────┼──> session-state
其他业务插件 ─────┘
```

`session-state` 不反向依赖 AgentRuntime、Compact 或 SessionController。

## 4. 两个队列的职责

### 4.1 SessionWorkQueue

负责：

- 客户端 Prompt 和 Command 入队。
- 每个 Session 独立 FIFO。
- Prompt 和 Command 的顺序屏障。
- 同一 Session 未完成 Command 的唯一性。
- Work 的 Pending、Running 状态。
- acquire、consume、release、requeue 的原子状态变更。
- SessionWorkReadyEvent 和 SessionWorkConsumedEvent 的事实登记。
- 对外队列快照和事件投影。

不负责执行业务、解析 Prompt、操作 SteeringQueue 或直接启动 AgentLoop。

### 4.2 Runtime SteeringQueue

负责：

- 保存已被 Runtime acquire 的客户端 Prompt。
- 保存子代理返回和 Goal 内部唤醒消息。
- 在下一次 Loop 输入边界提供待注入内容。
- 运行中缓存不能立即进入当前 Turn 的输入。

不负责 FIFO、跨越 Command、判断 Compact 是否可以执行、发送客户端 Consumed 或删除 SessionWork。

客户端 Prompt 放入 SteeringQueue 时必须携带 `WorkRef` 和 `WorkToken`。内部消息的 `work_token` 为 `None`。

```rust
struct SteeringInput {
    input_id: InputId,
    prompt: Prompt,
    source: InputSource,
    work_ref: Option<WorkRef>,
    work_token: Option<WorkToken>,
}

enum InputSource {
    Client,
    Subagent,
    Goal,
    Internal,
}
```

## 5. 核心数据结构

### 5.1 SessionWork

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

字段约束：

| 字段 | 约束 |
| --- | --- |
| `work_id` | 稳定的内部唯一标识，不能冒充 RunId |
| `session_id` | 所属 Session |
| `owner` | 负责领取和执行的业务插件 |
| `kind` | Prompt 或可扩展 CommandName |
| `status` | 只公开 Pending 和 Running |
| `handoff` | 内部记录是否已经进入执行上下文 |
| `payload` | 原始业务数据，由业务插件解释 |
| `display` | 脱敏的客户端排队展示数据 |
| `generation` | 防止旧 Token 误操作重新领取的 Work |

`Consumed` 不作为第三种公开 WorkStatus。它是 Running Work 的内部接管事实。

### 5.2 SessionState 和执行占用

```rust
struct SessionState {
    session_id: SessionId,
    status: SessionStatus,
    queue: SessionWorkQueue,
    active_run: Option<ActiveRun>,
}

enum SessionStatus {
    Idle,
    Busy,
    RequiresAction,
}

struct ActiveRun {
    run_id: RunId,
    owner: PluginId,
    cancellation: CancellationSource,
}
```

Prompt 被 consume 后可以释放其 Work，但当前 Run 仍由 `active_run` 和 SessionStatus 占用 Session，避免 Compact 提前执行。

### 5.3 Token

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

Token 由 session-state 创建和验证，业务插件不能自行构造有效 Token。

## 6. 调度规则

### 6.1 入队

所有客户端 Prompt 和 Command 都必须先进入 SessionWorkQueue。Session 为 Idle、Busy 或 RequiresAction 时都先入队。

```text
客户端请求 -> authorize -> session_state.enqueue -> Pending
```

### 6.2 Prompt

Prompt 可以在当前 Run 仍可接收后续输入时被 acquire，并投递到 SteeringQueue。必须满足：

- Work 位于当前允许消费的 FIFO 前缀。
- 不能跨越 Command。
- owner、权限主体和输入配置兼容。
- Runtime 确认当前 Run 仍接收输入。

当前 Run 已关闭输入时，Prompt 保持 Pending，等待下一个 Run。

### 6.3 Command

Command 是执行屏障，必须满足：

```rust
status == SessionStatus::Idle
&& active_run.is_none()
&& queue.has_no_running_work()
&& queue.head_is_requested_command()
```

Command 不能注入当前 Loop，也不能与 Run 并行执行。同一 Session 最多一个未完成 Command。第二个 Command 无论前一个处于 Pending 还是 Running，都返回明确冲突。

### 6.4 Prompt 批量

Runtime 可以一次 acquire 队首连续、兼容的 Prompt。遇到 Command、不兼容 Prompt 或当前 Run 不再接收输入时停止。

```text
Prompt1 -> Prompt2 -> Compact -> Prompt3
一次最多 acquire Prompt1、Prompt2
Compact 阻挡 Prompt3
```

## 7. SessionStateService 接口

### 7.1 公共 Service

```rust
trait SessionStateService {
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

### 7.2 请求和结果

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

Prompt Acquire 返回连续兼容的多个 Work，Command 只能返回一个。Compact 不需要客户端 WorkId，使用 SessionId、owner 和 CommandName 定位当前唯一的未完成 Command。

### 7.3 Acquire 原子操作

1. 校验 Session、owner 和 principal。
2. 校验 FIFO 位置。
3. 校验 SessionStatus、active_run 和互斥规则。
4. 找出连续兼容 Prompt，或确认单个 Command。
5. Pending 修改为 Running + Reserved。
6. 生成带 generation 的 Token。
7. 返回 Work 和 Token。

Acquire 成功不发送 Consumed。

### 7.4 Consume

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

`consume` 只允许 `Running + Reserved` 使用。它校验 Token，修改为 `Running + Consumed`，登记一次 consumed 事实并发布事件。

重复 consume 推荐返回幂等成功，不重复发送事件。

### 7.5 Release

```rust
fn release(
    &self,
    token: WorkToken,
) -> Result<(), ReleaseError>;
```

`release` 只允许已经 consume 的 Work 使用：

```text
Running + Consumed -> 删除
```

release 不发送 Consumed。删除后重新计算队首并按需发送 ReadyEvent。

Prompt 在 Loop 成功接管后调用 consume，之后可以立即 release。Command 在正式开始执行时调用 consume，在业务安全结束时调用 release。

### 7.6 Requeue

```rust
fn requeue(
    &self,
    token: WorkToken,
) -> Result<(), RequeueError>;
```

只允许尚未 consume 的 `Running + Reserved` 使用：

```text
Running + Reserved -> Pending
```

requeue 保持原 FIFO 位置，增加 generation，使旧 Token 失效，并重新检查 Ready 条件。已 consume 的 Work 不允许 requeue。

### 7.7 内部 Run 占用接口

没有客户端 WorkToken 的内部 Run 需要最小占用服务：

```rust
trait SessionExecutionService {
    fn begin_internal_run(
        &self,
        request: BeginInternalRunRequest,
    ) -> Result<RunLease, RunAcquireError>;

    fn finish_run(
        &self,
        request: FinishRunRequest,
    ) -> Result<(), RunFinishError>;

    fn set_runtime_status(
        &self,
        request: SetRuntimeStatusRequest,
    ) -> Result<(), StatusError>;
}

struct BeginInternalRunRequest {
    session_id: SessionId,
    run_id: RunId,
    owner: PluginId,
}

struct RunLease {
    session_id: SessionId,
    run_id: RunId,
    cancellation_token: CancellationToken,
}

struct FinishRunRequest {
    session_id: SessionId,
    run_id: RunId,
}
```

这组方法只用于内部 Run。客户端 Prompt 启动 Run 时，在 acquire Prompt 的调度路径中登记 active_run。

## 8. 事件契约

### 8.1 ReadyEvent

```rust
struct SessionWorkReadyEvent {
    event_id: EventId,
    session_id: SessionId,
    work_id: WorkId,
    owner: PluginId,
    kind: WorkKind,
    generation: u64,
}
```

ReadyEvent 是调度提示，不是执行令牌。监听方必须重新 acquire，不能直接使用事件中的 WorkId 执行。

以下情况触发 Ready 检查：

- 新 Work 入队且出现可执行队首。
- Work release 后出现可执行队首。
- Work requeue 后出现可执行队首。
- Pending Work 被 remove 后出现可执行队首。
- SessionStatus 从 Busy 或 RequiresAction 变为 Idle。
- 内部 Run 完成后重新检查队列。

事件允许重复发送，acquire 必须保证竞争安全。

### 8.2 ConsumedEvent

```rust
struct SessionWorkConsumedEvent {
    event_id: EventId,
    session_id: SessionId,
    run_id: Option<RunId>,
    work_ids: Vec<WorkId>,
    generation: u64,
    phase: ConsumePhase,
    consumed_at: Timestamp,
}
```

Prompt 进入 LoopContext 或当前 Turn 输入后发送 `LoopInputAccepted`。Command 正式开始执行后记录 `CommandExecutionStarted`。事件事实在 Session 原子临界区内登记，然后锁外发布。

重连和重投使用 `event_id`、`work_id`、`generation` 去重。

### 8.3 Compact 兼容事件

现有 `session.queued_command_consumed` 对 Compact 表示命令已就绪，客户端可以调用 `/compact`。规范名称应为 `SessionCommandReadyEvent`：

```rust
struct SessionCommandReadyEvent {
    event_id: EventId,
    session_id: SessionId,
    work_id: WorkId,
    command: CommandName,
    generation: u64,
}
```

兼容层可以继续发送旧事件名，但内部必须标记为 `command_ready`，不能把它当作 Prompt 进入 Loop 的真实 consumed。

如果协议可升级，推荐区分：

```json
{ "phase": "command_ready" }
{ "phase": "entered_loop" }
```

## 9. Prompt 端到端流程

### 9.1 空闲 Session 的首条 Prompt

```text
1. 客户端调用 Prompt API。
2. API 调用 session_state.enqueue。
3. Prompt 创建为 Pending。
4. SessionState 发送 SessionWorkReadyEvent。
5. AgentRuntime 调用 acquire(Prompt)。
6. Prompt 变为 Running + Reserved。
7. Runtime 将 Prompt 放入 SteeringQueue，并启动 Run。
8. Loop 首轮输入装配成功，将 Prompt 加入 LoopContext。
9. Runtime 调用 consume(token)。
10. SessionState 发送 SessionWorkConsumedEvent。
11. 客户端将 Prompt 移入显示区。
12. Runtime 调用 release(token)，删除 Prompt Work。
13. Run 继续执行，active_run 仍保持占用。
14. Run 安全结束，SessionStatus 更新为 Idle。
```

首条 Prompt 和后续 Prompt 使用完全相同的队列和 Service 方法。

### 9.2 Busy Run 中的 Prompt

队列顺序为：

```text
Prompt1 -> Prompt2 -> Compact -> Prompt3
```

Run A 正在处理 Prompt1 时：

```text
Prompt2、Compact、Prompt3 依次 enqueue
Runtime 判断当前 Run 仍可接收输入
acquire Prompt2
Prompt2 进入 SteeringQueue
下一次 Loop 输入边界取得 Prompt2
Prompt2 成功加入 LoopContext
consume Prompt2，发送 consumed
release Prompt2
Compact 继续作为 FIFO 屏障
Prompt3 不能跨过 Compact acquire
```

如果当前 Run 已关闭输入，Prompt2 保持 Pending，等待新的 Run。

### 9.3 连续 Prompt 批量处理

```rust
let acquired = session_state.acquire(AcquireRequest::Prompt {
    session_id,
    run_id,
    compatibility_key,
})?;

runtime.steering.push_batch(acquired);

session_state.consume_many(
    tokens,
    ConsumeContext {
        session_id,
        run_id: Some(run_id),
        phase: ConsumePhase::LoopInputAccepted,
    },
)?;
```

事件按 WorkId 和 SubmissionId 原顺序发送。批量消费失败时，尚未接管的 Work 分别 requeue。

### 9.4 Run 结束前未进入 Loop

```text
Prompt 已 acquire 并进入 SteeringQueue
当前 Run 到达最后一个 Turn
SteeringQueue 中 Prompt 尚未进入 LoopContext
Runtime 关闭输入并 drain 未消费输入
对每个 WorkToken 调用 requeue
不发送 consumed
finish_run 清除 active_run
SessionState 重新检查队首并发送 ReadyEvent
下一 Run 重新 acquire
```

未消费 Work 保持原 FIFO 位置，旧 Token 失效。

### 9.5 Consume 后 LLM 失败或 Abort

```text
Prompt 已进入 LoopContext
→ consume 已完成
→ 客户端已收到 consumed
→ LLM 请求失败或 Run 被 Abort
→ 不 requeue
→ 安全收尾后 release
→ 按现有报告机制记录失败或取消
```

## 10. Compact 端到端流程

### 10.1 入队

```rust
let work_id = session_state.enqueue(EnqueueRequest {
    session_id,
    owner: COMPACT_PLUGIN,
    kind: WorkKind::Command(CommandName("compact".into())),
    payload: compact_intent,
    display: Some(WorkDisplay::command("/compact")),
    principal,
})?;
```

如果 Session 已存在未完成 Command，返回 `CommandAlreadyQueued`。

### 10.2 等待前序 Run 完成

Compact 必须等待：

```text
SessionStatus == Idle
active_run == None
没有 Running Work
Compact 位于 FIFO 队首
```

SessionState 发送内部 `SessionCommandReadyEvent`，兼容层向旧客户端发送 `session.queued_command_consumed`。此时 Compact 仍为 Pending。

### 10.3 调用原有 `/compact`

```rust
async fn compact_api(request: CompactRequest) -> Result<CompactResult> {
    authorize_compact(&request)?;

    let acquired = session_state.acquire(AcquireRequest {
        session_id: request.session_id,
        owner: COMPACT_PLUGIN,
        target: AcquireTarget::Command {
            name: CommandName("compact".into()),
        },
        principal: request.principal,
    })?;

    let item = exactly_one(acquired)?;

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

Acquire 失败时不能自动重新 enqueue。重复调用、提前调用或命令不匹配都返回明确错误。

### 10.4 Compact 完成

```text
Compact 安全结束
→ release(token)
→ 删除 Compact Work
→ 检查下一个 FIFO Work
→ 若是 Prompt，发送 SessionWorkReadyEvent
→ AgentRuntime acquire 并启动下一 Run
```

## 11. 内部子代理和 Goal 输入

内部输入不属于客户端 Work：

```rust
runtime.steering.push(SteeringInput {
    input_id,
    prompt,
    source: InputSource::Subagent,
    work_ref: None,
    work_token: None,
});
```

主 Agent 正在运行时，内部输入可直接进入 SteeringQueue，等待下一次 Loop 输入边界。

主 Agent 空闲时，Runtime 可以通过 `begin_internal_run` 启动新 Run。该方法必须原子检查没有 active_run、没有 Running Command，并且没有需要优先执行的客户端 Command。

内部输入不发送客户端 queued 或 consumed 事件。

如果 Compact 正在执行，内部输入可以保存在 Runtime 内部缓冲中，但不能启动与 Compact 并行的新 Run。

## 12. Abort、异常和恢复

Abort 只触发 CancellationToken，不代表 Work 已结束：

```text
Abort API
→ SessionState 找到当前 Running Work 或 ActiveRun
→ 锁外 cancel
→ 业务停止并清理资源
→ 未 consume 的 Work requeue
→ 已 consume 的 Work release
```

Acquire 后无法投递 SteeringQueue，或 LoopContext 尚未接收 Prompt 时，调用 requeue，不发送 consumed。

已经进入 LoopContext 的 Prompt 按已 consume 处理，不能 requeue。

恢复时：

- Pending Work 继续调度。
- Running + Reserved Work 需要确认 Runtime 是否仍持有。无法确认时恢复为 Pending。
- Running + Consumed Work 根据业务执行记录完成 release 或进入受控恢复。
- SSE 发送失败不能回滚队列事实，也不能重新执行 Work。

## 13. 并发和原子性要求

同一 Session 的以下操作必须在同一原子协调边界内完成：

- enqueue 与 Command 唯一性检查。
- acquire 与 FIFO 检查。
- consume 与 consumed 事实登记。
- release 与下一个 Ready 判断。
- requeue 与 FIFO 恢复。
- active_run 与 SessionStatus 迁移。

业务代码、网络调用和事件监听器必须在锁外执行。

推荐顺序：

```text
锁内修改状态并登记事实
→ 锁外发布事件
```

ReadyEvent 可重复，监听方必须重新 acquire。旧 Token 不能释放或 requeue 新一轮 Work。

## 14. 客户端显示规则

Prompt：

```text
enqueue
→ 客户端显示在排队区
→ consume
→ SessionWorkConsumedEvent
→ 客户端移动到正式显示区
```

进入 SteeringQueue 不移动显示区。

Compact：

```text
enqueue
→ 客户端显示排队状态
→ command-ready
→ 客户端调用 /compact
→ 业务执行
```

旧协议中的 `session.queued_command_consumed` 可以继续承担 command-ready 兼容投影，但必须在内部和客户端协议说明中明确其语义。

## 15. 模块和实施顺序

建议新增模块：

```text
session-state/
├── src/
│   ├── lib.rs
│   ├── plugin.rs
│   ├── service.rs
│   ├── session.rs
│   ├── queue.rs
│   ├── work.rs
│   ├── token.rs
│   ├── execution.rs
│   └── events.rs
```

实施顺序：

1. 定义公共 contracts、WorkKind、Token、错误类型和事件结构。
2. 实现 SessionWorkQueue 单 Session 原子状态机。
3. 实现 acquire、consume、release、requeue 和 Command 唯一性。
4. 接入 Prompt API，让所有客户端 Prompt 先 enqueue。
5. 接入 Runtime ReadyEvent、SteeringQueue WorkRef 和 Loop 输入消费边界。
6. 接入 Compact 排队、command-ready 兼容事件和 `/compact` acquire。
7. 迁移 SessionStatus 和 active_run 的原子更新。
8. 接入子代理、Goal 和恢复路径。
9. 关闭旧的重复队列事件源，完成并发和恢复测试。

## 16. 验收测试

### 队列和令牌

- Prompt 入队生成 Pending Work。
- 连续 Prompt 批量 acquire，遇到 Command 停止。
- 同一 Session 第二个未完成 Command 被拒绝。
- acquire 成功不发送 consumed。
- SteeringQueue 投递成功不发送 consumed。
- LoopContext 接管后 consume 发送一次 consumed。
- consume 后 release 删除 Work。
- 未 consume 的 Running Work 可以 requeue。
- 已 consume 的 Work 不能 requeue。
- 旧 generation Token 不能操作新一轮 Work。

### Prompt

- Idle 时首条 Prompt 进入同一套队列流程。
- Busy 时兼容 Prompt 可以进入 SteeringQueue。
- Busy 时已关闭输入的 Prompt 保持 Pending。
- `Prompt1 -> Prompt2 -> Compact -> Prompt3` 不允许 Prompt3 越过 Compact。
- 批量 Prompt 的 WorkId 和 SubmissionId 顺序保持不变。
- Run 结束时未消费 Prompt 恢复 Pending。
- Consume 后 LLM 失败不会重新入队。
- Abort 前未 consume 的 Prompt requeue。
- Abort 后已 consume 的 Prompt release。

### Compact

- Compact 排队时不进入 SteeringQueue。
- Compact 到达队首且 Session Idle 时发送 command-ready。
- `/compact` 未到队首时 acquire 失败。
- `/compact` 不需要 WorkId。
- 重复 `/compact` 不重复执行。
- Compact 执行期间不能启动新的 Run。
- Compact release 后唤醒后续 Prompt。

### 内部输入和恢复

- 子代理输入不产生客户端 Work。
- 子代理输入不发送客户端 consumed。
- 内部 Run 不能与 Compact 并行。
- SSE 发送失败不改变队列事实。
- 重连可以补发未确认事件并按 event_id 去重。
- 恢复不会重复执行已经 consume 的 Prompt。

## 17. 最终开发约束

1. 客户端 Prompt 和 Command 必须先进入 SessionWorkQueue。
2. Runtime SteeringQueue 只保存已 acquire 的客户端输入和内部输入。
3. acquire 不发送 consumed。
4. 进入 LoopContext 后才调用 consume。
5. consume 只发送一次 consumed。
6. release 表示执行责任结束和 Work 删除。
7. 未进入 Loop 的 Work 使用 requeue。
8. Command 不能注入当前 Loop，必须等待 Run 完整结束。
9. 子代理和 Goal 不创建客户端 Work。
10. Session 级状态迁移必须通过 session-state Service 或其受控执行服务完成。

## 18. 已知兼容决策和限制

本版做出以下取舍：

- 保留 V1.3 的两个队列方向，并恢复 Runtime SteeringQueue 作为输入缓冲。
- 保留 Work 的 Pending、Running 两个公开状态，用 handoff 事实记录 Consumed。
- Prompt 的 Consumed 定义为进入 Loop 输入上下文。
- Compact 的旧 `session.queued_command_consumed` 解释为 command-ready 兼容事件。
- 首条 Prompt 和后续 Prompt 走完全相同的 enqueue、acquire、consume、release 流程。
- 内部 Run 使用最小 active_run 占用事实，不创建客户端 Work。

本稿是开发设计和接口契约，Rust 代码为伪代码，尚未对实际 Cordis、SSE、Runtime 源码完成编译级接入验证。实现时需要先确认现有事件载荷和恢复协议，避免直接按示例名称替换生产接口。
