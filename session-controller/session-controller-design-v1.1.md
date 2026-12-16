# SessionController 设计方案 V1.1

> X-Agent · Session 级执行权、双层调度与统一排队区事件  
> 状态：待评审（概要设计）  
> 源码基线：`Yannis-01/x-agent` / `master` / `9c775bc246521ff86d1037a2f6ce744b8a6de340`（2026-12-16）  
> 本版替代 V1.0 中迁移 Followup 的方案；保留 Runtime 原有队列，不重构 AgentLoop。

## 1. 设计目标与决策

SessionController 是 Session 级执行权管理器，不是统一 HTTP 网关，也不是通用业务执行器。需要互斥的顶层操作（Prompt、手动 Compact、CD、Goal 修改及动态插件命令）竞争同一个 Session 执行权；普通查询、权限回复、问题回复等不参加排队。

| 设计项 | V1.1 建议 |
| --- | --- |
| Session 执行权 | 同一 Session 同时只有一个独占执行周期；不同 Session 可并行 |
| 操作排队 | 新增 SessionOperationQueue；Runtime 的 SteeringQueue、FollowupQueue 均保留 |
| 普通命令接入 | AcquireWaterfall → Permit → 自行执行 → FinishedEvent |
| Prompt | Controller 按执行权路由；已有 Runtime 队列按原语义消费 |
| Runtime 执行权范围 | 一次连续执行周期，可包含多个 Run；内部安全收尾后归还 |
| Abort | 统一入口，取消当前操作；默认不清空等待队列 |
| Session 状态 | Controller 独占维护；对外继续使用 `session.status` |
| 对外排队区 | 复用 `session.queued_command_snapshot` / `session.queued_command_consumed`，集中投影 |
| HTTP 与依赖 | 各插件继续 ctx 注册路由；普通业务插件不注入 ControllerService |
| 扩展 | 新增普通业务插件不需要修改 Controller 的业务分发代码 |

不引入 ExecuteWaterfall、ReleaseWaterfall、AbortWaterfall、ExecutionGuard、通用 Delegate 注册表或全局 HTTP Middleware。普通命令及新外层等待队列 V1.1 按进程内运行设计；原有 Runtime recovery 与提交报告语义应保留。外层已受理 Prompt 的跨进程恢复若是产品要求，必须在发布前补齐，不能以 HTTP 202 暗示已持久化。

## 2. 当前源码与问题

### 2.1 Runtime 已有的排队区

`agent-runtime/src/v2/queue/mod.rs` 定义两个队列共享的 `AcceptedInput`，包含 `submission_id`、`kind`、`sequence`、`is_mute`、`prompt`、`origin`、`limits`、`principal`、`queued_at_ms`。`sequence` 是实例内受理序号，不能直接当作全 Session 跨队列序号使用。

`queue/events.rs` 中的 `QueueSnapshotEvent` 和 `QueueConsumedEvent` 是领域事实，`plugin/public_events.rs` 将其映射为客户端可见的 SSE。两个 Runtime 队列已经合并成一份快照，按受理序号排序，隐藏 `is_mute` 输入。

| 源码位置 | 实际行为 |
| --- | --- |
| `runtime/instance.rs::accept`（约 459–559 行） | 分配 SubmissionId，进行 recovery admit；空闲时 begin_run，忙时入 Steering 或 Followup；可见入队才发布快照 |
| `runtime/instance.rs::take_steer_inputs`（约 566–601 行） | 从可消费的同主体前缀取出输入并关联活动 Run，发送 Consumed |
| `runtime/worker.rs::conclude`（约 419–480 行） | 续推结算、故障清空或 Followup pop；被取走的 Followup 记录 Consumed，再分配新 Run；锁外发布 |
| `runtime/instance.rs::promote_first_steer`（约 1180 行） | 残留 Steering 第一条转入 Followup，其余留待下一次装配；不产生新的入队/出队事件 |
| `runtime/worker.rs::deliver_outcome` | 为 Run 及被消费的 Steering 写 SubmissionReport；报告可能早于续推与活动槽位结算 |
| `runtime/instance.rs` 清理路径、`worker.rs::conclude` | 队列被清空时发送空 Snapshot，而非将未执行输入标为 Consumed |
| `session-controller/src/api/prompt_async.rs::accepted_prompt_response`（约 202–232 行） | Started 返回 RunId；Queued 的 `commandUuid` 使用 Runtime 的 SubmissionId |
| `session-controller/src/event.rs` | 当前从 AgentCreated、AgentStatusChanged 投影 `session.status`，无法覆盖普通命令 |

注意：`queue/events.rs::emit` 注释明确说明这些事件是通知，不参与调度决策；代码忽略 `ctx.emit` 的返回错误。不要复用这个尽力通知语义作为 Permit 的唯一可靠回收机制。

### 2.2 原有公开事件

`session.queued_command_snapshot`：排队区全量快照（不是增量）。示例载荷：

```json
{
  "sessionID": "session-001",
  "queue": [
    {
      "commandUuid": "cmd-001",
      "text": "分析源码",
      "inputType": "prompt",
      "queuedAt": 1797465600000
    }
  ]
}
```

`session.queued_command_consumed`：被取走的可见输入。三个数组按位置对应，时间单位 Unix 毫秒。

```json
{
  "sessionID": "session-001",
  "commandUuids": ["cmd-001", "cmd-002"],
  "texts": ["分析源码", "补充测试"],
  "queuedAts": [1797465600000, 1797465601000]
}
```

当前 `inputType` 在 Runtime 投影中固定写为 `prompt`。命令使用 `command` 是本版拟新增的值，需校验 core-wire、客户端反序列化和 UI 行为；Consumed 本身没有 inputType。不得直接宣称旧客户端已兼容命令条目。

### 2.3 新增队列的风险

如果 Controller 与 Runtime 都直接发送同名全量 Snapshot，后发布的一方会覆盖另一方，导致客户端队列丢项。若在两层之间转移时同时发送 Consumed 和 Snapshot，又会导致同一 Prompt 看似执行了两次。故内部队列自治，对外排队区必须统一投影。

## 3. 架构与插件关系

```mermaid
flowchart TD
    HTTP[HTTP Server / ctx 动态注册]
    Q[普通查询及权限/问题回复]
    B[Compact / CD / Goal / 动态插件]
    P[Prompt / Abort / Status]
    K[AcquireWaterfall / Permit / FinishedEvent]
    C[SessionController]
    SQ[SessionOperationQueue]
    R[AgentRuntime]
    ST[SteeringQueue]
    FU[FollowupQueue]
    L[AgentLoop]
    V[统一 QueueProjection]
    SSE[SSE / SDK]
    HTTP --> Q
    HTTP --> B
    HTTP --> P
    B <-->|公共执行权契约| K
    K <--> C
    P --> C
    C --- SQ
    C -->|Prompt 受理 / Run 生命周期 / Abort| R
    R --- ST
    R --- FU
    R --> L
    SQ -.-> V
    ST -.-> V
    FU -.-> V
    V --> SSE
    C -.->|session.status| SSE
```

| 模块 | 负责 | 不负责 |
| --- | --- | --- |
| SessionController | Session 执行权、外层等待队列、Prompt 路由、状态、Abort、统一事件投影 | 普通命令业务参数解释、业务结果、Runtime 队列消费 |
| AgentRuntime | Agent 实例、Run、原有 Steering/Followup、续推、恢复及收尾 | 普通业务命令排队、全局 Session 状态 |
| AgentLoop | Loop、Turn、Phase、工具及 Loop Abort | Session 执行权和外部命令 |
| 业务插件 | 路由注册、业务校验、申请 Permit、业务执行、安全结束 | 调度其他插件、决定 Session Idle |
| HTTP / CLI / SDK | 协议解析、鉴权、调用业务入口及响应 | 全局调度逻辑 |
| QueueProjection | 排队事实合并与公共通知 | 启停任务、归还执行权 |

依赖方向：普通插件与 Controller 共同依赖公共契约（优先复用 `session-controller-contracts`，避免其依赖具体实现）。Controller 可单向依赖 `AgentRuntimeService`；Runtime 仅使用公共执行权协议或被传入授权上下文，不注入 ControllerService。动态插件的 HTTP Handler 与业务 Service 仍在原插件，HTTP Server 不反向依赖 Controller。无 Controller 颁发者时互斥操作失败关闭，不允许直接执行。

## 4. 执行权公共契约

以下均为 Rust 概要伪代码。实际签名以现有 Cordis / contracts 为准。

### 4.1 Request / Permit

```rust
struct SessionExecutionRequest {
    session_id: SessionId,
    operation_id: OperationId,
    kind: String,             // core.compact / core.cd / ext.xxx
    queue_display: Option<QueueDisplay>,
}

struct QueueDisplay {
    text: String,            // 经过业务方脱敏的显示文本
}

struct SessionExecutionPermit {
    session_id: SessionId,
    operation_id: OperationId,
    cancellation: CancellationToken,
}
```

- `operation_id` 是本次独占执行权的唯一标识，不等于每条 Prompt 的 SubmissionId；一个 Runtime 连续执行周期可处理多个 SubmissionId 与 RunId。
- 普通命令可使用 operation_id 作为对外 commandUuid；须保证与 Prompt commandUuid 在 Session 内不冲突（建议使用全局唯一 ID 或明确命名空间）。
- `queue_display` 只提供排队 UI 信息，不包含业务 Payload。`None` 表示不进入可见排队区；内部任务不可泄露文本、密钥或敏感参数。Prompt 显示信息从已有请求取得。
- Permit 不随意 Clone，取消令牌可以克隆。Controller 持有父令牌，普通业务接收 `child_token()`，复用 `core_contracts::CancellationToken`。其具体 re-export 与子令牌接口仍需核验。

### 4.2 AcquireWaterfall

```text
SessionExecutionAcquireWaterfall
    Input:  SessionExecutionRequest
    Output: Result<SessionExecutionPermit, AcquireError>
```

唯一颁发者是 Controller。Idle 时原子分配执行权；否则把申请及等待句柄加入外层 FIFO，异步等待令牌。未挂载、重复申请、等待撤销、会话关闭等返回明确错误。不要持状态锁等待 Waterfall、业务或 I/O。Prompt 保留 Controller 特殊受理入口，不把 Prompt 强行变成普通命令回调。

### 4.3 FinishedEvent

```rust
struct SessionExecutionFinishedEvent {
    session_id: SessionId,
    operation_id: OperationId,
}
```

事件即表达安全结束，不包含 finished 布尔值、不包含成功/失败/取消结果。Controller 只校验当前执行权并回收。重复或旧事件不得释放新的执行权。普通业务结果仍由业务入口处理。

完成事件属于关键生命周期通知，必须可靠交付；不能沿用 Runtime 排队通知中忽略 emit 错误的做法。优先验证 Cordis 可等待投递的 Event（例如现有测试使用 `parallel::<Event>(...).await`）是否能确认当前唯一 Controller 已接收并提交结算；仅等待广播返回并不证明一定存在监听者。如果框架无法保证，需使用明确可靠的进程内完成通道作为实现兜底；公共语义仍只通知结束，不加业务结果。不能在未证实安全退出时超时放行。

### 4.4 普通业务接入

```rust
async fn manual_compact(ctx, request) -> Result<CompactResult, CompactError> {
    let permit = acquire_waterfall(ctx, SessionExecutionRequest {
        session_id: request.session_id.clone(),
        operation_id: new_operation_id(),
        kind: "core.compact".into(),
        queue_display: Some(QueueDisplay { text: "/compact".into() }),
    }).await?;

    // 捕获 Result，不能在完成通知之前用 ? 提前返回。
    let result = compact_service.compact(request, permit.cancellation.clone()).await;

    // 安全结束后可靠发布；伪代码，非已确认 Cordis API。
    publish_finished_reliably(ctx, SessionExecutionFinishedEvent {
        session_id: permit.session_id,
        operation_id: permit.operation_id,
    }).await?;
    result
}
```

内部自动/响应式 Compact 已处在 Run 执行权内，直接执行底层业务，不再申请同一个 Session 的 Permit。所有其他嵌套步骤也遵守该原则。

## 5. SessionController 状态与外层队列

```rust
struct SessionState {
    active: Option<ActiveExecution>,
    queue: VecDeque<SessionQueueItem>,
}

struct ActiveExecution {
    operation_id: OperationId,
    kind: ExecutionKind,
    phase: ActivePhase,
    cancellation: CancellationToken,
}

enum ExecutionKind {
    Command(String),
    AgentRuntime, // 整个连续运行周期，不等于单次 Run
}

enum ActivePhase { Running, Aborting }

enum SessionQueueItem {
    Prompt(PromptSubmission),
    Command(ExecutionWaiter),
}

struct ExecutionWaiter {
    request: SessionExecutionRequest,
    queued_at_ms: u64,
    permit_sender: oneshot::Sender<SessionExecutionPermit>,
}
```

`oneshot` 仅用于 Controller 内部交付等待中的 Permit，与 FinishedEvent 无关。Prompt 保留原请求及受理 ID/时间，包含 principal、选模/权限策略、附件及 recovery 所需信息；不以闭包代替结构化输入。

```mermaid
stateDiagram-v2
    [*] --> Idle
    Idle --> Running: 分配执行权
    Running --> Running: 完成并原子移交下一项
    Running --> Aborting: Abort
    Aborting --> Running: 安全结束并移交下一项
    Aborting --> Running: 仅当前 Run 被中断且 Runtime 按原策略续跑
    Running --> Idle: 执行权回收且无有效等待项
    Aborting --> Idle: 安全结束且无有效等待项
```

Idle 由无活动执行权且无预留下一项推导；Running/Aborting 对外均 Busy。连续操作无 Idle/Busy 闪烁。原有 `requires_action` 继续作为活动 Runtime 的兼容显示状态，不加入 Loop 生命周期；权限、问题回复不排队。旧 AgentStatusChanged 不可直接把 Controller 状态覆盖成 Idle，只用于 Runtime 范围内的事实与 requires_action 投影。

结算与选取下一项必须同一临界区完成；锁外交付令牌、调用 Runtime、发布通知。按 Session 隔离锁；不跨 Session 阻塞。等待者撤销、颁发失败、任务卸载必须有明确处理。已颁发却无人领取的竞态要区分未开始与可能执行；不能仅凭 Sender 成功就证明业务已启动。

## 6. 双层队列与 Prompt 路由

### 6.1 三条队列的职责

| 队列 | 所有者 | 元素 | 消费边界 |
| --- | --- | --- | --- |
| SessionOperationQueue | Controller | 互斥命令等待者、尚未移交 Runtime 的 Prompt | 获得 Session 执行权 / 确认移交 |
| SteeringQueue | Runtime | 已受理、待注入当前 Run 的输入 | 上下文装配（沿用现有实现） |
| FollowupQueue | Runtime | 已受理、待启动后续 Run 的输入 | Runtime Run 边界（沿用现有实现） |

同一条输入只属于一个等待队列。两层共同组成展示用排队区，但不是一个全局执行 FIFO。

### 6.2 准入矩阵（本版建议默认策略）

| 当前执行权 | 普通 Prompt（可 steer） | 显式 queued / Followup | 普通命令 |
| --- | --- | --- | --- |
| Idle | 占用执行权，启动 Runtime | 占用执行权，启动 Runtime | 立即颁发 Permit |
| 普通 Command | 外层排队 | 外层排队 | 外层排队 |
| Runtime 可接受 Steering | 尝试定向 Steering；有前置副作用则外层排队 | 若外层无等待项，原样入 Runtime Followup；否则进入外层 | 外层排队 |
| Runtime 启动/收尾，不可安全接收 | 外层排队或重新检查归属 | 外层排队 | 外层排队 |
| Aborting | 外层排队 | 外层排队 | 外层排队 |

V1.1 推荐保留 Runtime 已受理输入优先消费的行为；外层已有等待项时，不再让**新增显式 Followup**绕过外层等待项。普通可插队 Prompt 仍可 Steering（延续用户原始需求），因此持续 Steering 或 Goal 自动续推仍可能造成外层等待时间无上界。若要求命令严格屏障，应再限制后续 Steering，并在 Run 边界让出执行权；不要声称本版已提供全局 FIFO 或无饥饿保障。此准入策略为本版建议，需评审确认。

包含权限模式变更、其他 Session 配置修改的 Prompt 不能先在请求入口修改 Session 再等待。`prompt_async` 中会话准备/权限应用应移至授权范围内；仅可安全注入当前 Run 的输入才能走 Steering 快路径。

### 6.3 Runtime 连续执行周期

```mermaid
sequenceDiagram
    participant C as SessionController
    participant R as AgentRuntime
    participant L as AgentLoop
    C->>R: 分配执行权 / 首条 Prompt
    R->>L: Run A
    Note over R: Steering / Followup 原样维护
    L-->>R: Run A 结束
    R->>L: Followup B（同一执行权）
    L-->>R: Run B 结束
    Note over R: 续推结算完成，关闭本周期准入，无待启动工作
    R-->>C: 本执行周期安全结束
    C->>C: 校验 operation_id，原子移交下一项
```

Runtime 连续持有同一个 Permit，Run 之间不重复申请。不能以 `run_agent` 受理回执、单次 `wait_submission`、LoopFinish、队列空或普通 AgentStatusChanged Idle 作为唯一释放依据。当前 worker 先写报告后处理 continuation，因此必须在 continuation、清理和后续 Run 选择真正结算后建立安全边界。

实施建议：在 Runtime 实例状态下记录当前执行周期的 operation_id，并在最终活动槽位清空、没有内部待启动工作且已封闭本周期准入时，发送匹配的 FinishedEvent（或等价的可靠周期结束通知）。准入检查与关闭必须与 Runtime 接收输入原子协调。Controller 启动/移交时传入授权，不要求 Runtime 注入 ControllerService。

对现有 Runtime 内部 `run_agent`、Task Notification、Goal continuation、恢复、子代理等入口进行审计：持有当前有效执行权的内部工作可继续原路径；新独立执行周期必须经 Controller 准入。不同 Session 的子代理独立申请自身执行权。同 Session 已有执行权的内部步骤不得再次等待该执行权。若继续支持外部 Runtime 直调接口，必须有相同的准入约束或明确限制仅内部授权调用，避免绕过互斥。

### 6.4 Prompt 移交与合并

例：Compact 持有执行权，外层队列 `[Prompt A, Prompt B, CD, Prompt C]`。Compact 结束后，A/B 可作为一批开始 Runtime 周期，随后 CD、C（如果 Runtime 另有已受理内部工作，先按本版策略结算）。

仅合并队首连续且兼容的 Prompt，不跨命令，不混合 principal、模型/权限/工具策略、执行限额、agent 配置等不同语义；保持附件和消息顺序。一个 Run 对应多个原始提交时，Runtime 必须能为每个原 SubmissionId 建立 recovery/checkpoint 和结果关联，不能只保留合成主消息 ID。若当前 Runtime 的批量受理/报告契约无法支持，V1.1 可先逐条执行，不能为了合并丢弃身份或错误结算。

移交事务：外层先保留原记录并标记正在移交；Runtime 确认受理（Started 或 Queued）后才删除外层记录并提交投影变化。受理失败明确重试或终结；若受理结果不确定，使用原 ID 查询/幂等重试，不可盲目重发。Runtime 必须支持明确的预期执行周期/Run 或等价受保护准入，避免 Run 结束竞态时旧 Steering 请求自主创建未经授权的新周期。

### 6.5 命令公平性的后续扩展

如需命令在当前 Run 完成后优先执行，可在 Runtime `conclude` 中下一次 `followup.pop()` / `begin_run()` 前增加准入边界：暂不消费队列，安全让出 Permit；获得新 Permit 后继续消费原队列。不能先 pop 再等待 Permit，否则 Consumed 提前发送。Runtime 队列仍不迁移。该能力涉及 worker 唤醒和 continuation 策略，V1.1 不强制实现。

## 7. 入队、出队与统一 SSE 投影（本版重点）

### 7.1 对外仅保留一份排队区

原有 Runtime `QueueSnapshotEvent` / `QueueConsumedEvent` 保留其领域语义。Controller 新增外层队列事实（建议命名 `session-controller/queue.snapshot`、`session-controller/queue.consumed`，不直接映射为同名公开事件）。由一个 QueueProjection 负责现有 `session.queued_command_*` 的唯一公开映射，建议放在 Controller 的事件适配层；若宿主现有 PublicEventMappingService 更便于聚合，也可放在宿主适配层，不拆新业务插件。

```mermaid
flowchart LR
    S[SessionOperationQueue] --> P[QueueProjection]
    R[Runtime Steering + Followup] --> E[原内部 Queue 事件]
    E --> P
    P --> F[session.queued_command_snapshot]
    P --> G[session.queued_command_consumed]
```

原 Runtime 公开映射中两个 queue mapping 需要撤销或改为内部投影输入，防止重复发布。保留其他 Runtime 公共事件映射（消息、Loop、Run、完成/错误等）；事件路由继续使用 Session scope / Workspace visibility。

### 7.2 投影数据与身份

```rust
struct QueueViewItem {
    command_uuid: String,
    text: String,
    input_type: String,    // prompt / command（后者需兼容验证）
    queued_at_ms: u64,
    acceptance_order: u64, // 建议统一受理序号，仅内部使用
}

struct QueueProjectionState {
    outer: OrderedMap<CommandUuid, QueueViewItem>,
    runtime: OrderedMap<CommandUuid, QueueViewItem>,
}
```

投影只保存可见元数据，不另存业务 Payload，不作为执行队列。`commandUuid` 对 Prompt 沿用当前与 SubmissionId 关联的语义：外层受理即分配稳定 ID，移交到 Runtime 时使用同一 SubmissionId（需扩展现有 Runtime 受理契约或复用已有可信恢复身份机制）；不要滥用 recovery claim 模拟普通受理。若采用显式 ID 映射替代，回执、消费、取消、报告与恢复所有入口必须统一映射，不应仅做 SSE 字符串替换。

原 Runtime 在 `accept` 内分配 SubmissionId 和 `queued_at_ms`，因此支持外层预受理属于必须改动的契约点。外层 → Runtime 不重置首次 `queuedAt`。实例内 `sequence` 保留原语义；如需跨层显示严格受理顺序，Controller 在首次受理分配 Session 级序号并随输入元数据传递；不能简单拼接两个局部序号。无需公开这个序号，也不以展示顺序承诺实际执行顺序。静默输入仍不进入快照与消费事件。

### 7.3 事件发送矩阵

| 场景 | 对外 Snapshot | 对外 Consumed |
| --- | --- | --- |
| Idle 直接启动 Prompt 或 Command | 不因该操作发送队列事件 | 不发送（从未入队） |
| Command / Prompt 外层可见入队 | 合并后的全量快照 | 不发送 |
| Runtime Steering / Followup 可见入队 | 合并后的全量快照 | 不发送 |
| Steering → Followup | 不发送（可见列表未变） | 不发送 |
| 外层 Prompt → Runtime 等待队列 | 原子迁移；列表不变则不发送 | 不发送 |
| 外层 Prompt 启动 Run（含合并） | 通常不额外发送，按旧增量消费规则更新 | 按原始 ID 一次消费，可多条 |
| Steering 装配取走 | 同现有策略 | Runtime 消费事实 |
| Followup 分配新 Run | 同现有策略 | Runtime 消费事实 |
| 等待 Command 获得并确认交付 Permit | 同现有策略 | 一次，需客户端兼容验证 |
| 等待者撤销、未执行输入清空 | 合并后的剩余全量快照 | 不发送 |
| 已出队操作成功、失败或 Abort 安全结束 | 仅在等待区确实变化时发送 | 不再次发送 |
| mute 输入 | 不发送 | 不发送 |

这里保留原有 “入队发 Snapshot，正常出队发 Consumed，清空/撤销发 Snapshot” 的公开语义。若重连、恢复或检测投影不一致，可补发权威全量 Snapshot。不要在单个来源清空时发送整个 Session 的空快照，除非两个来源都为空。

### 7.4 合并 Prompt 的事件示例

Compact 执行期间收到 Prompt A、Prompt B、CD，合并快照：

```json
{
  "sessionID": "s1",
  "queue": [
    {"commandUuid":"p1","text":"分析代码","inputType":"prompt","queuedAt":1000},
    {"commandUuid":"p2","text":"补充测试","inputType":"prompt","queuedAt":1100},
    {"commandUuid":"c1","text":"/cd","inputType":"command","queuedAt":1200}
  ]
}
```

Compact 安全退出，A/B 已确认启动同一 Run 后：

```json
{
  "sessionID":"s1",
  "commandUuids":["p1","p2"],
  "texts":["分析代码","补充测试"],
  "queuedAts":[1000,1100]
}
```

客户端删除 p1、p2，保留 c1。Runtime 整个执行周期结束，CD 获得并确认交付 Permit 后再消费 c1。若 A/B 实际转入 Runtime 等待区而未启动，则不发送上面这个 Consumed；应等 Runtime 后续真正消费。禁止使用合成 ID 或合成文本替代原始三组数组。

### 7.5 跨层移交原子性及事件有序性

```mermaid
sequenceDiagram
    participant C as Controller
    participant R as Runtime
    participant V as QueueProjection
    Note over C,V: p1 已在外层排队区
    C->>R: 以原 p1 ID 受理（保留时间）
    alt Runtime 返回 Started
        R-->>C: Started(run_id)
        C->>V: 提交外层实际消费 p1
        V-->>V: 发送 Consumed(p1)
    else Runtime 返回 Queued
        R-->>C: Queued(p1)
        C->>V: 原子提交 outer 到 runtime 的归属转移
        Note over V: 不发送 Consumed，不重复显示
        R->>V: 真正出队时的 Consumed(p1)
    end
```

实际 Runtime 当前在 `accept` 返回回执前即可发布 Snapshot，且 worker 可并发消费，不能假设图中的事件到达顺序天然成立。实施时应使移交事实与 Runtime 事件以相同 commandUuid 关联：先登记移交中记录，缓冲/合并该 ID 的在途 Runtime 事实，确认受理后原子提交；若 Runtime 已消费，则只产生一次实际 Consumed。重复事件幂等。不得因为两个来源临时都看到同一 ID 就发两份通知，也不得让 ID 在转移时闪烁消失。

现有 Runtime 队列事件在锁外 emit，且没有独立的队列 revision 字段，多个并发变更的通知顺序不能只靠普通回调到达顺序假定正确。最小实现建议：状态临界区内登记按序队列事实（必要时分配内部递增 revision），锁外由单一有序发布路径投影。Runtime 与 Controller 的各自事实按来源有序应用，跨层移交作为一个投影事务；遇缺口从权威队列状态重新获取快照。若保留增量 Consumed，不可简单丢弃早到/迟到的所有较小 revision，须保证有序处理或恢复后去重，不丢消费事实。投影不决定业务调度，不在状态锁内执行外部监听器。

UI 的 Snapshot/Consumed 是观察性通知。Permit 的 FinishedEvent 是控制生命周期信号，两者不可混用。即使 SSE 发送失败，也不应回滚业务出队或重新执行已受理操作；客户端以重连快照修复展示状态。

### 7.6 客户端兼容与命令显示

保留事件名和现有字段。命令的 `inputType = command` 属于新增取值，不是已验证协议。需要验证客户端是否：

- 按 commandUuid 移除等待项，而非将每个 Consumed 无条件转成聊天用户消息；
- 支持 `inputType = command`、三数组的批量消费及空快照；
- 支持外层排队的 Prompt 使用原 commandUuid 进行查询/撤销，并且能区分撤销与真实执行；
- 能恢复全量快照并处理重复消息。

若旧客户端把 Consumed 当成仅 Prompt 的消息创建信号，则命令展示应先保持不可见或通过版本兼容扩展后再开放；不发送会让客户端错误生成用户消息的命令消费通知。无需为此先创建另一套通用 SSE 协议。命令原 HTTP 响应协议保持原样；已有异步接口若没有 commandUuid，是否公开新增回执字段需接口协商。

## 8. Abort 与安全退出

Abort 是不排队的控制操作。按 SessionId 获取当前 active，并校验预期 OperationId / 现有 expected RunId 后迁移 Aborting；锁外发送取消信号。

| 活动执行权 | 取消行为 |
| --- | --- |
| 普通命令 | Controller 父 CancellationToken.cancel；子令牌向业务传播 |
| AgentRuntime | 调用现有定向 abort_run；保留原 Run 取消令牌与运行报告 |
| 尚在准备或移交 | 取消预留；如果已提交 Run 则绑定实际目标并保证传递取消，不能漏取消 |

```mermaid
sequenceDiagram
    participant U as Abort API
    participant C as SessionController
    participant B as 业务插件/Runtime
    U->>C: abort(session, expected_target)
    C->>C: 校验当前目标 / Aborting
    C-->>B: cancel() 或 abort_run
    C-->>U: 取消受理
    B->>B: 停止、清理、安全退出
    B-->>C: FinishedEvent（匹配执行周期）
    C->>C: 回收执行权并选择下一项
```

默认 Abort 取消当前操作，不隐式清空外层或 Runtime 队列；如 Runtime 原有规则在故障/关闭时清空内部队列，按其规则并更新投影。当前 Runtime Abort 针对单 Run，若仍有 Followup 或其他合法工作并继续运行，同一执行权保留，Aborting 恢复 Busy；不能把已经 cancel 的父令牌直接复用给下一 Run。建议 Runtime 周期 Permit 与每次 Run 的取消范围分离：普通 Abort 走定向 Run token，不取消整个周期；如果产品需要停止整个连续周期，则另定义停止续跑的语义，在安全边界归还执行权并决定剩余队列去向。本版不默认引入 AbortAll 或 ClearQueue。

`cancel()` 仅通知，不代表完成。CD 等有副作用的操作需在可中断边界响应；提交中需保证原子完成或回滚。Guard Drop、Future 销毁、HTTP 断开、固定超时都不能自动证明业务安全停止。

## 9. HTTP、Goal 与动态业务接入

| 入口 | 调度方式 |
| --- | --- |
| `prompt_async` | Controller 特殊受理；保留 202 Started/Queued 语义、commandUuid 身份 |
| `compact` 手动 | 顶层申请 Permit；现有同步/异步响应保持 |
| Run 内自动 Compact | 不重复申请；复用 Run 执行范围 |
| `cd` | 现有入口申请 Permit；保留目录迁移、trust、回滚检查并补充取消 |
| `goal` 修改/暂停/恢复 | 按是否竞争 Session 执行权设计；纯查询直接执行 |
| `abort` / `status` | Controller 控制或查询，不排队 |
| permission reply / question reply | 直接到对应服务，防止等待用户反馈死锁 |
| 其他 HTTP / CLI / Slash Command | 按操作语义自行选择，非互斥路径保持不变 |

同步接口等待 Acquire 后执行业务；异步接口由所属插件的受管理任务等待 Permit，不绑定 HTTP 连接。承诺已受理/排队的 HTTP 回执必须等实际入队确认，不能仅 spawn 后立即返回。未受理等待可撤销，已承诺受理不能随断连静默丢失。异步任务卸载时应先停止新提交，处理排队撤销和在途安全退出。

Goal 当前存在修改目标后主动 `run_agent`、以及 RunContinuationWaterfall 自动续推。V1.1 最小默认：Goal 顶层修改持有 Permit，将独立 Run 启动请求提交为后续 Prompt/Run 意图（只等受理，不在当前 Permit 内等待新 Run 完成），然后 Finished；Goal 的续推业务判断在 Runtime 现有连续周期内继续执行。若后续启动必须与 Goal 修改不可分割，需显式同一执行权交接给 Runtime（原 operation_id 保留，Controller 更新 kind，只有最终所有者结束），不能嵌套 Acquire，也不能由 Goal 先发 Finished 再让 Runtime 在无执行权时运行。该取舍需与现有 Goal 回执语义一起评审。若 Goal pause/clear 是必须打断当前目标执行的控制操作，应独立走安全控制路径，不一概排队；不在本版擅自改变业务语义。

新增普通互斥插件仅定义命令名、可选脱敏展示元数据，遵循 Acquire → Execute → Finished。业务底层 Service 仍可在已授权的内部步骤中直接复用。Controller 不新增业务分支、不注入该插件 Service。

## 10. 并发及生命周期约束

| 风险 | 最小要求 |
| --- | --- |
| 并发申请 | 同一 Session 原子检查并占用；不同 Session 并行 |
| Permit 交付失败/等待者撤销 | 未开始才可撤销授权并继续；清除对应队列显示 |
| 旧 FinishedEvent / Abort | 匹配 operation_id（Runtime 再校验 RunId），幂等；不得误伤新执行者 |
| Runtime 即将释放与新 Steering 同时到达 | 在 Runtime 状态锁内确认接受或关闭本周期准入；失败重新路由，原 ID 不变 |
| Runtime 内部启动绕过 | 每次新周期必须取得执行权；同周期续跑只使用当前有效授权 |
| 回收事件丢失 | 必须可确认接收或可靠完成通道兜底；不能因丢失事件直接 Idle |
| panic / Future Drop / 插件卸载 | 由受管理任务确认所有会修改 Session 的派生任务均安全退出后回收；不确定时保持 Busy/Aborting 并记录故障 |
| 快照竞态 | 唯一公开投影；有序事实、稳定 ID、转移原子性；重连权威快照 |
| 进程重启 | Runtime 原有持久化/恢复保留；外层仅内存队列的限制明确，需恢复的外层 Prompt 另补持久化及幂等受理 |

Controller 关闭、Session 删除/释放需停止准入、撤销外层等待、协调 Runtime 与业务安全退出，再销毁状态及投影。不要先销毁唯一 Finished 监听者。无需新建通用任务管理系统，但必须确认 Cordis 的代次管理、事件可靠交付、Waterfall 长等待与插件卸载语义。

## 11. 源码改造范围与实施顺序

### 11.1 改造范围

| 模块 | 现有文件 / 建议位置 | 改造 |
| --- | --- | --- |
| SessionController | `api/prompt_async.rs`、`api/abort.rs`、`api/status.rs`、`event.rs`、`plugin.rs` | 原子执行权、外层队列、Prompt 路由、统一状态 |
| SessionController | 新增或合并 `execution.rs`、`queue.rs`、`queue_projection.rs` | Permit 颁发/回收、等待/合并、事件聚合；不强制拆分多个模块 |
| Runtime | `runtime/instance.rs`、`runtime/worker.rs`、`runtime/controller.rs`、`runtime/task_notification.rs` | 执行周期授权、受保护的输入准入、安全结束通知、已有主动启动入口审计 |
| Runtime | `queue/events.rs`、`queue/mod.rs`、`plugin/public_events.rs` | 保留队列结构与消费逻辑；适配稳定 ID/时间及有序事实；公开队列映射集中 |
| Contracts | 现有 `session-controller-contracts` / `agent-runtime-contracts` | 公共 Permit 协议、可信预受理身份、执行周期及兼容回执；外部契约需协商 |
| Compact / CD / Goal | 各自顶层入口 | 按需 Acquire、取消、安全 Finished；不新增 ControllerService 注入 |
| HTTP Server / AgentLoop | 原实现 | 不要求修改通用路由注册或 Loop 核心 |
| SSE / SDK | PublicEventMapping / 客户端排队区 | 保留协议名，唯一来源、兼容命令 inputType 与批量消费 |

### 11.2 实施阶段

1. 先验证公共 Waterfall/Event 生命周期语义，实现 Controller 内部执行权与外层 FIFO，接入 Compact/CD；建立状态迁移测试。
2. 接入 Runtime 周期准入与安全结束通知，保留原有队列；封闭直接启动绕过路径，验证 Abort 与旧 Run 队列行为。
3. 适配 Prompt 稳定 ID、受理时间、批量兼容/报告及外层移交；先支持逐条消费再启用合并，避免回执不一致。
4. 实现唯一队列投影，复用既有 SSE 协议；确认旧公开映射撤销后再开启外层可见条目。补投影有序性、重连和旧客户端兼容测试。
5. 接入 Goal、恢复、后台唤醒等其他路径；验证动态插件退役、异常清理与故障恢复。

过渡阶段不能出现两个公开 Snapshot 发布者同时写同一 Session，或者新旧启动路径各自无授权地启动 Run。以完整闭环为单位启用功能。

## 12. 核心验收场景

| 场景 | 期望结果 |
| --- | --- |
| Idle 直接执行 Compact / Prompt | Busy；未曾排队，不发 Consumed |
| Compact 执行，Prompt A/B、CD 入队 | Snapshot 反映全部可见等待项，回执 ID 稳定 |
| A/B 兼容合并启动 | 一次 Consumed，数组逐项对应；报告关联所有原始 ID |
| A/B 不兼容或存在 CD 屏障 | 分开执行，不跨命令合并 |
| 外层 Prompt 移交到 Runtime Followup | 无 Consumed、无重复/闪烁，ID 与 queuedAt 不变 |
| Runtime Steering 消费 | 原有消费时机和批量事件不变 |
| Runtime 残留 Steering 转 Followup | 不产生重复队列事件 |
| 外层与 Runtime 同时入队 | 公开 Snapshot 含两个来源，且不丢项 |
| Runtime 故障清空而 CD 等待 | Snapshot 保留 CD；未执行 Runtime 输入不标 Consumed |
| mute 任务通知 | 不进入可见快照或出队事件 |
| 等待 Command 获得 Permit | 实际交付后消费其等待记录；不等待业务完成才出队 |
| 等待命令被撤销 / 交付失败 | 更新 Snapshot，不伪造已消费 |
| 当前 Run 结束，Followup 尚在等待 | 同周期持有 Permit；外层命令仍等待 |
| Runtime 最终安全结束 | 原子交接下一项，不闪烁 Idle |
| Abort Compact/CD/Goal | 收到取消，安全退出前不回收执行权 |
| Abort 当前 Run 后 Runtime 合法续跑 | 定向取消，不把已取消 token 误用于下一 Run |
| 权限/问题回复 | 不排队，可解除运行中等待 |
| Finished 重复、SSE 乱序/断连 | 旧完成不误释放；队列展示可由完整快照修复 |
| 插件卸载与 HTTP 断开 | 撤销未受理/未开始项；已受理任务按生命周期安全收尾 |
| 跨 Session 并行 | 独立执行权、独立队列与状态 |

## 13. 源码依据、评审项与结论

本次重新读取 master，确认 head 为上述 commit。以下为固定版本链接：

- [Runtime queue/mod.rs](https://github.com/Yannis-01/x-agent/blob/9c775bc246521ff86d1037a2f6ce744b8a6de340/crates/core/plugins/execution-and-scheduling/agent-runtime/src/v2/queue/mod.rs)：AcceptedInput、Steering/Followup 语义。
- [Runtime queue/events.rs](https://github.com/Yannis-01/x-agent/blob/9c775bc246521ff86d1037a2f6ce744b8a6de340/crates/core/plugins/execution-and-scheduling/agent-runtime/src/v2/queue/events.rs)：快照/消费事件、mute 过滤、锁外 emit。
- [Runtime instance.rs](https://github.com/Yannis-01/x-agent/blob/9c775bc246521ff86d1037a2f6ce744b8a6de340/crates/core/plugins/execution-and-scheduling/agent-runtime/src/v2/runtime/instance.rs#L424-L625)：受理身份、队列快照、Steering 消费与 begin_run。
- [Runtime worker.rs](https://github.com/Yannis-01/x-agent/blob/9c775bc246521ff86d1037a2f6ce744b8a6de340/crates/core/plugins/execution-and-scheduling/agent-runtime/src/v2/runtime/worker.rs#L419-L480)：结算与 Followup 出队。
- [Runtime public_events.rs](https://github.com/Yannis-01/x-agent/blob/9c775bc246521ff86d1037a2f6ce744b8a6de340/crates/core/plugins/execution-and-scheduling/agent-runtime/src/plugin/public_events.rs#L364-L399)：现有 wire 字段映射。
- [queue_projection.rs 测试](https://github.com/Yannis-01/x-agent/blob/9c775bc246521ff86d1037a2f6ce744b8a6de340/crates/core/bootstrap/tests/unit/service/public_events/queue_projection.rs)：公开投影及三个消费数组的断言。
- [SessionController prompt_async.rs](https://github.com/Yannis-01/x-agent/blob/9c775bc246521ff86d1037a2f6ce744b8a6de340/crates/core/plugins/session-controller/src/api/prompt_async.rs#L202-L233)：Started/Queued 回执与 commandUuid。
- [SessionController event.rs](https://github.com/Yannis-01/x-agent/blob/9c775bc246521ff86d1037a2f6ce744b8a6de340/crates/core/plugins/session-controller/src/event.rs)：现有 session.status 事实来源。
- [Runtime task_notification.rs](https://github.com/Yannis-01/x-agent/blob/9c775bc246521ff86d1037a2f6ce744b8a6de340/crates/core/plugins/execution-and-scheduling/agent-runtime/src/v2/runtime/task_notification.rs)：内部任务通知入口。
- [Compact 实现](https://github.com/Yannis-01/x-agent/blob/9c775bc246521ff86d1037a2f6ce744b8a6de340/crates/core/plugins/context-management/session-management/src/codeagent/compact/compact.rs)：取消机制复用基础。
- [Goal continuation](https://github.com/Yannis-01/x-agent/blob/9c775bc246521ff86d1037a2f6ce744b8a6de340/crates/core/plugins/execution-and-scheduling/goal/src/continuation.rs)：现有续推机制。

待确认：① 新 Followup 在外层已有等待项时是否应进入外层，以及是否允许 Steering 绕过命令；② Goal 首次 Run 是否必须与修改共享执行权；③ 预分配 SubmissionId 的外部 contracts 和恢复兼容；④ 命令类型的 SSE 客户端兼容；⑤ Cordis FinishedEvent 可靠性、Waterfall 等待、卸载生命周期；⑥ 外层 Prompt 是否必须跨进程恢复。本文未修改仓库，未编译或运行集成测试；未核验所有外部 contracts 和客户端消费实现。

**最终设计：保留 Runtime 原有队列，新增 Session 级操作队列，以执行令牌保证顶层互斥，统一投影全部可见等待项，沿用现有出队事件。执行结束与排队消费严格分离。**
