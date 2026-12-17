# SessionState & SessionWorkQueue 设计 V1.3

> X-Agent · Session 级公共状态、FIFO 排队、互斥执行与取消  
> 版本：V1.3 · 开发指导 / 待评审 · 2026-12-17  
> 替代 V1.2 的双层队列与 Controller 执行权方案；保留 V1.2 历史文档。  
> 范围：本设计不修改 AgentLoop 核心执行流程，不改变现有 /compact HTTP 入参。代码为 Rust 概要伪代码、时序为目标行为，尚未实施或编译验证。源码迁移参考 V1.2 已记录的 X-Agent 基线 commit `9c775bc246521ff86d1037a2f6ce744b8a6de340`，本版未重新核验当前分支。

## 1. 核心设计决策

统一使用底层 `session-state` 插件，提供 SessionStatus、SessionWorkQueue、执行资格和取消能力。**SessionWorkQueue 只协调执行，不执行业务。**

| 设计项 | V1.3 方案 |
| --- | --- |
| 公共底层插件 | `session-state` |
| 单一队列及元素 | `SessionWorkQueue` / `SessionWork` |
| 排队策略 | 严格 FIFO，不设置优先级 |
| Work 类型 | Prompt、Command(CommandName) |
| Work 状态 | Pending、Running |
| 互斥规则 | 每个 Session 最多一个 Running Work |
| 命令数量 | 同一 Session 最多一个未完成 Command（包括 Pending 和 Running） |
| Prompt 批量 | 仅队首连续、同归属且业务兼容的 Prompt |
| Command | 执行屏障，禁止注入 Loop，禁止后续 Prompt 跨越 |
| 调度通知 | `SessionWorkReadyEvent` |
| 申请执行资格 | `SessionWorkAcquireWaterfall` |
| 获得的能力 | WorkToken + CancellationToken，并返回领取的 Work |
| 释放资格 | `work_token.release()`，无独立 ReleaseEvent |
| Compact | 客户端先排队，收到 Consumed 后调用原有 /compact；无须传 WorkId |
| Prompt | AgentRuntime 自动调度或在 LLM 请求前消费 |
| SessionStatus | 独立于队列状态，仅 AgentRuntime 更新 |
| 对外事件 | 复用现有状态 SSE、队列 Snapshot/Consumed |

本版不再保留独立的 SteeringQueue、FollowupQueue、外层 SessionOperationQueue、Permit 注册表、通用任务分发器或跨队列投影。Steering 与 Followup 是 Prompt 的两种消费行为，不再是任务类型。WorkToken 是对当前 Running Work 的轻量句柄，而非另一套执行权记录。

## 2. 整体架构

```mermaid
flowchart TD
    HTTP[HTTP / SDK / Client]
    C[SessionController: API 与协调]
    R[AgentRuntime: Run 与 Prompt 调度]
    B[业务插件: Compact / CD / Goal]
    L[AgentLoop]
    S[SessionStateService]
    SS[SessionStatus]
    Q[SessionWorkQueue]
    E[ReadyEvent / AcquireWaterfall]
    SSE[SSE / SDK]
    HTTP --> C
    HTTP --> B
    C --> R
    R --> L
    C --> S
    R --> S
    B --> S
    S --> SS
    S --> Q
    Q --> E
    E -.-> R
    E -.-> B
    S --> SSE
```

| 模块 | 职责 | 不负责 |
| --- | --- | --- |
| SessionState | Session 状态、FIFO 队列、互斥、Ready 通知、Acquire、取消与释放 | 业务执行、Run/Loop 实现 |
| SessionController | 保留现有 API 入口与必要协调 | 新增业务中央分发器、维护另一份队列及状态 |
| AgentRuntime | Prompt 受理、Run 管理、调度、输入消费、状态更新、报告与恢复 | 普通命令业务 |
| AgentLoop | Loop、Turn、Phase、模型与工具执行 | 直接依赖 SessionWorkQueue |
| 业务插件 | 参数校验、入队或执行申请、业务与安全收尾 | 直接调度其他插件 |
| HTTP / SDK / Client | 协议、鉴权、消费通知和现有调用接口 | 自行决定是否占用互斥资格 |

底层插件不反向依赖 AgentRuntime、SessionController 或 Compact/CD。只有需要 Session 状态、调度或排队的插件才依赖相应公共契约。内部自动 Compact 已处在现有 Run 的执行范围内，不重新入队为 Command，避免嵌套互斥死锁。

## 3. 核心数据结构

以下为逻辑结构，线程安全容器、所有权和框架实际类型以实现为准。单 Session 的原子变更由同一短临界区协调。

```rust
struct SessionStateService {
    sessions: ConcurrentMap<SessionId, SessionState>,
}

struct SessionState {
    status: SessionStatus,
    queue: SessionWorkQueue,
}

struct SessionWorkQueue {
    works: VecDeque<SessionWork>,
    // 运行时元数据：当前 Running Work 的父取消令牌
    // 以及客户端驱动命令的执行通知记录；不是额外队列。
}

struct SessionWork {
    work_id: WorkId,
    owner: PluginId,
    kind: WorkKind,
    status: WorkStatus,
    payload: WorkPayload,
    display: Option<WorkDisplay>,
    queued_at: Timestamp,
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

enum SessionStatus {
    Idle,
    Busy,
    RequiresAction,
}
```

| 字段 | 含义与约束 |
| --- | --- |
| work_id | 唯一、稳定的内部 WorkId；可映射既有 commandUuid。不得将其冒充真实 RunId |
| owner | 所属插件，领取时校验归属；并须通过业务/HTTP 鉴权校验实际请求主体 |
| kind | Prompt 或 Command(CommandName)；CommandName 为业务插件自定义的标识，例如 compact、cd |
| status | Pending、Running；Ready 只是通知，不是第三种状态 |
| payload | 原始业务数据；队列不自行解释权限参数或执行内容 |
| display | 可选、脱敏的排队区展示数据；None 表示不对客户端展示 |
| queued_at | 实际入队时间，兼容现有 Unix 毫秒协议 |
 
进程内实现可以使用类型安全的包装或 `Arc<dyn Any + Send + Sync>` 等类型擦除方式传递 WorkPayload，但不能因此丢失 Runtime 原有 prompt、principal、limits、origin、is_mute、submission_id、恢复和报告所需数据。CommandName 不在底层枚举注册所有命令。SessionWork 不需要冗余 SessionId、priority、RunId 或业务执行结果字段。

当前示例中 Prompt 服务端自动调度，HTTP enqueue 提交的 Compact 由客户端二次调用驱动。若以后同一类 Command 同时支持服务端自动执行和客户端调用，可在 Work 的内部元数据中增加明确的 dispatch mode，防止双方同时调度；本版不强制先扩展公开数据结构。

## 4. FIFO 与互斥规则

1. 每个 Session 仅一份 FIFO 队列；不同 Session 相互独立。
2. 同一 Session 最多一个 Running Work；最多一个未完成 Command，包括 Pending 和 Running。原子检查后才允许 Command 入队；第二个 Command 返回明确冲突，不覆盖旧命令。
3. Pending 按实际入队顺序排列，Running 主 Work 保留在队列中，安全 Release 后删除。没有优先级、跳过队首或抢占机制。
4. 独立 Acquire 只在没有 Running Work 时领取队首 Pending Work。Command 单条领取，Prompt 批量领取连续且兼容的前缀。
5. 运行中的 AgentRuntime 可通过 take_prompts 消费首个 Pending 起连续的兼容 Prompt；遇到 Command、不兼容 Prompt 或其他不允许消费项立即停止，不跳过任何屏障。
6. 批量领取只保留第一条为 Running 主 Work，其余 Prompt 一并取出并由 Runtime 接管；保留每条原始 WorkId/SubmissionId，保证报告和事件对应。
7. Run 安全结束后若队首仍为 Prompt，Ready 自动唤醒 Runtime 启动新的 Run；不转换 Steering/Followup，不跨越 Command。
8. 对客户端驱动的 Command，排到队首时仍是 Pending，直到实际调用命令接口并成功 Acquire 才进入 Running。该队首阻止后续 Prompt 越过。

```mermaid
flowchart TD
    A[enqueue: Pending] --> B[可执行队首: Ready 通知]
    B --> C[Acquire: 原子领取]
    C --> D[Running 主 Work]
    D --> E[业务执行]
    E --> F[安全收尾]
    F --> G[WorkToken.release: 出队]
    A --> H[cancel_pending: 撤销并出队]
    G --> I[检查下一可执行队首]
    I --> B
```

例如 `Prompt1 → Prompt2 → Compact → Prompt3`：首先一批领取 Prompt1、Prompt2 启动 Run1；Run1 结束后 Compact 就绪且仍 Pending，客户端调用后才 Running；Compact 完成，Prompt3 开启 Run2。

**兼容合并边界**：必须保留原 Runtime 的权限主体、输入配置和合并语义。建议由 Runtime 提供最小兼容标识或受控判断，队列只在连续同归属且允许合并的前缀领取；不在队列锁内调用未知业务代码。有不同权限主体或无法证明兼容时，停止批量消费并在后续独立 Run 处理。

## 5. 公共接口与内部契约

### 5.1 Queue 接口

```rust
impl SessionWorkQueue {
    fn enqueue(&self, work: SessionWork) -> Result<WorkId>;
    fn peek(&self) -> Option<SessionWork>; // 首个 Pending，只读

    // 内部，由 AcquireWaterfall 唯一处理方调用
    fn try_acquire(&self, request: SessionWorkAcquireRequest)
        -> Result<SessionWorkAcquireResult, AcquireError>;

    // 内部，由 WorkToken 封装
    fn release(&self, work_id: WorkId) -> Result<()>;

    fn cancel_running(&self) -> Result<()>;
    fn cancel_pending(&self, work_id: WorkId) -> Result<()>;

    // 当前 Run 批量消费连续 Prompt
    fn take_prompts(&self, running_work_id: WorkId)
        -> Result<Vec<SessionWork>>;

    fn snapshot(&self) -> Vec<SessionWork>;
}
```

| 方法 | 语义 | 调用者 |
| --- | --- | --- |
| enqueue | 原子检查 Command 唯一性，创建 Pending，产生快照与可能的 Ready | 业务/受理入口 |
| peek | 只读获取首个 Pending，即使当前有 Running；不代表获得资格 | 业务插件 |
| try_acquire | 原子判断可执行性、绑定身份、领取并标记 Running | SessionState 内部 |
| release | 校验匹配的 Running WorkId，删除并通知下一项 | WorkToken 内部 |
| cancel_running | 获取当前目标的取消令牌，锁外 cancel；不出队 | Abort 入口 |
| cancel_pending | 匹配 Pending 才可撤销，删除后检查下一可执行项 | 队列管理 |
| take_prompts | 仅当前授权的 Runtime，从首个 Pending 原子消费连续兼容 Prompt | AgentRuntime |
| snapshot | 只读内部快照；公开 SSE 另做脱敏和 Pending 投影 | 状态/监控 |

不提供 set_running、任意 pop/remove、调优先级或独立 Executor。peek 后准备工作不得修改需要互斥的共享资源。需要执行时必须通过 Acquire 成功响应。

### 5.2 SessionWorkReadyEvent

```rust
struct SessionWorkReadyEvent {
    session_id: SessionId,
    work_id: WorkId,
    owner: PluginId,
    kind: WorkKind,
}
```

队列变化前后计算 `runnable_head`：存在 Running 时无可执行队首，否则为首个 Pending。只有出现新的可执行队首时产生 Ready；不需要广播空队列。Ready 不是令牌，重复或过期通知不得直接启动业务。

- 空队列首次入队：Ready。
- Running 时追加 Work：不发送独立执行 Ready。
- Running Release、可执行 Pending 被撤销：若产生新可执行队首，Ready。
- take_prompts：不产生独立执行 Ready。

检查与事实登记同一临界区，监听器在锁外执行。内部通知必须能恢复丢失/迟到：插件挂载及恢复先读权威队首并重新调度，使用可验证的可靠投递或待调度重检查；公开 SSE 不能作为 Runtime 调度可靠性依据。Ready 可重投，但领取必须原子。

### 5.3 SessionWorkAcquireWaterfall

```rust
struct SessionWorkAcquireRequest {
    session_id: SessionId,
    owner: PluginId,
    kind: WorkKind,
}

struct SessionWorkAcquireResult {
    work_token: SessionWorkToken,
    cancellation_token: CancellationToken,
    works: Vec<SessionWork>,
}

// SessionWorkAcquireWaterfall:
// Input  = SessionWorkAcquireRequest
// Output = Result<SessionWorkAcquireResult, AcquireError>
```

请求只需 SessionId、owner 和 WorkKind，其中 CommandName 区分同插件中的 compact 与 cd；Prompt 不携带无意义的 command 可选字段。对于 /compact 不要求客户端提交 WorkId；内部仍保留唯一 WorkId。ReadyEvent 可作为唤醒提示，若唤醒已过期则只能领取当前真实匹配队首，并使用本次 Acquire 返回的数据，不得执行旧事件中的过期请求。

SessionState 是唯一实际执行原子 Acquire 的处理者。Waterfall 不允许其他扩展自行授予资格、篡改队首或绕过鉴权。未挂载、不可执行、归属不匹配、第二次领取等返回明确错误；不默认长期阻塞或偷偷排入新 Work。可以采用现有 Cordis 的请求响应机制，具体类型注册及失败语义需在实施前验证；以下 `waterfall`、`on` 是示意调用，不是经核验的 API。

```rust
fn try_acquire(request) -> Result<SessionWorkAcquireResult, AcquireError> {
    // lock one session queue
    // validate session / owner / principal / actual command and params
    // reject if has Running, or head is not matching Pending
    // determine contiguous compatible prefix (Command: exactly one)
    // keep primary in queue and mark Running
    // transfer additional Prompt records to Runtime
    // install parent cancellation token, create child for caller
    // enqueue ordered facts for publication after unlock
    // return token + child cancellation token + primary and additional works
}
```

领取结果中 works[0] 是主 Work，后续是同批 Prompt；令牌绑定主 WorkId。不复制可重复执行的令牌。Prompt 失败时保持每条 SubmissionId 的结果报告，不能丢弃已领取的附加输入。

### 5.4 两个 Token

```rust
struct SessionWorkToken {
    session_id: SessionId,
    work_id: WorkId,
    queue: SessionWorkQueueHandle,
}

impl SessionWorkToken {
    fn release(self) -> Result<()> {
        self.queue.release(self.work_id)
    }
}
```

| Token | 职责 |
| --- | --- |
| WorkToken | 独占执行资格，显式 release 后删除匹配主 Work 并调度下一项；不 Clone |
| CancellationToken | 接收 Abort 信号；父令牌由 SessionState 持有，业务接收子令牌或等价受控取消句柄 |

release 是进程内状态操作，不通过广播 ReleaseEvent。只允许已安全结束的持有者释放；重复或旧 WorkId 不能删除新 Running。Drop 不自动释放，Future 销毁并不证明副作用任务已经退出。若 release 返回故障，必须记录并受控恢复，不能自动假设已释放。release 成功本身不依赖 SSE 或外部监听成功。

Abort 仅取消当前授权 Work（锁内捕获身份及令牌、锁外触发）；运行中权限/问题回复不排队。默认不清空等待 Work。需要保留 Runtime 现有针对 RunId 的定向 Abort 语义时，核验真实 RunId 后传播取消，不以 WorkId 冒充 RunId。安全退出后由业务方 release。

## 6. 实现示例一：Compact 端到端排队逻辑

### 6.1 客户端驱动模式

现有约束：客户端先经 enqueue HTTP 排队；收到 `session.queued_command_consumed` 后，再调用现有 /compact。/compact 入参不改变，客户端不回传 WorkId。内部保留 WorkId，并由 SessionId + owner + CommandName 定位唯一未完成 Command。只有当前队首且不存在 Running 时才可 Acquire。

```mermaid
sequenceDiagram
    participant U as Client
    participant API as Enqueue API
    participant S as SessionState
    participant R as AgentRuntime
    participant C as Compact API

    Note over R: Run 1 正在执行
    U->>API: enqueue(session-A, compact)
    API->>S: enqueue(Command)
    S->>S: Compact Pending 入队
    S-->>U: queued_command_snapshot
    API-->>U: 排队成功
    Note over S: Prompt Running, Compact Pending
    R->>S: work_token.release()
    S->>S: 删除 Prompt Work
    S->>S: Compact 成为队首
    S-->>U: queued_command_consumed
    Note over S: Compact 仍然 Pending
    U->>C: /compact 原有请求
    C->>S: SessionWorkAcquireWaterfall
    S->>S: 原子标记 Compact Running
    S-->>C: WorkToken + CancellationToken
    C->>C: 执行 Compact
    C->>S: work_token.release()
    S->>S: 删除 Compact Work
    S-->>R: 下一 Prompt ReadyEvent
    C-->>U: Compact 执行结果
```

### 6.2 第一步：enqueue HTTP

路径及请求体仅用于说明，不要求修改实际协议。

```http
POST /session/enqueue
```

```json
{
  "sessionId": "session-A",
  "command": "/compact"
}
```

```rust
async fn enqueue_command(request) -> Result<WorkId> {
    authorize_enqueue(&request)?;
    let queue = session_state.get_queue(request.session_id.clone());
    queue.enqueue(SessionWork {
        work_id: new_work_id(),
        owner: SESSION_MANAGEMENT,
        kind: WorkKind::Command(CommandName("compact".into())),
        status: WorkStatus::Pending,
        payload: compact_intent(&request)?,
        display: Some("/compact".into()),
        queued_at: now(),
    })
}
```

enqueue 内部原子检查唯一 Command 约束；若 Compact 或 CD 已 Pending/Running，明确拒绝第二个 Command，不覆盖原入队请求。响应仍使用现有排队回执，WorkId/commandUuid 只用于内部关联或客户端展示。

### 6.3 第二步：等待前序 Run

假设初始 FIFO：

| 顺序 | Work | 当前状态 |
| --- | --- | --- |
| 1 | Prompt 1 | Running |
| 2 | Prompt 2 | Pending |
| 3 | Compact | Pending |
| 4 | Prompt 3 | Pending |

Prompt 2 可以被当前 Run 消费；Compact 是屏障，Prompt 3 不能跨越命令。若 Run 没有机会消费 Prompt 2，应在释放后先调度 Prompt 2，再轮到 Compact，不能跳过。

### 6.4 第三步：通知客户端

Compact 成为可执行队首时，SessionState 产生 ReadyEvent，并针对客户端驱动的 Command 由 SessionWorkQueue 统一投影已有 SSE：

```json
{
  "sessionID": "session-A",
  "commandUuids": ["work-001"],
  "texts": ["/compact"],
  "queuedAts": [1797465600000]
}
```

事件名：`session.queued_command_consumed`。

**兼容特例：Consumed 在这里是通知客户端调用命令的信号，不代表队列记录已删除或进入 Running。Compact 始终仍为 Pending。**

内部通知元数据应登记该 Work 已向客户端投影过执行通知；Snapshot 不重新展示已通知的 Compact，Acquire 时不重复发 Consumed。记录、事件顺序和投影基于同一权威队列变更。重连或发送失败需能重投同一 WorkId 或恢复已就绪状态，不能因连接断开而永久卡住队首。逻辑上同一消费通知一次，传输重投允许重复并由客户端去重。

若客户端不再需要兼容旧触发语义，未来可协商独立 queued_command_ready；本版不要求新增公开 SSE 名称。对于服务端自动执行的其他 Command，如需和客户端驱动并存，在内部显式区别触发方式，避免两边同时调用业务。

### 6.5 第四步：原有 /compact 接口 Acquire

```rust
async fn compact_api(request) -> Result<CompactResult> {
    authorize_compact(&request)?;

    let acquired = waterfall::<SessionWorkAcquireWaterfall>(
        SessionWorkAcquireRequest {
            session_id: request.session_id.clone(),
            owner: SESSION_MANAGEMENT,
            kind: WorkKind::Command(CommandName("compact".into())),
        }
    ).await?;

    // 校验入队操作主体、命令数据与实际请求兼容；
    // 此类校验应在 Acquire 确认前完成或由 Acquire 契约原子复核。
    let result = compact_service.execute(
        request,
        acquired.cancellation_token,
    ).await;

    // 仅在业务已安全结束时 release，包括正常错误或取消收尾。
    acquired.work_token.release()?;
    result
}
```

等价时序：Pending → Acquire 成功 → Running → 安全执行 → release → 删除。重复 /compact 请求不得再次入队，若 Work 未到队首、已 Running 或命令不匹配则返回明确不允许执行的结果。

不传 WorkId 的限制：只能识别当前 Session 唯一且匹配的 Command，无法识别已结束批次的迟到同类型请求与新批次请求；需核验客户端重试行为与权限主体。对于无已排队 Command 的旧版 /compact 直接调用，产品需确认是否保留：若保留，也必须经过 FIFO 受理及 Acquire，不可绕过；否则返回无可执行命令。禁止在 Acquire 失败时自动重新 enqueue，避免无限重复排队。

### 6.6 第五步：释放并调度

Compact 正常完成或 Abort 后安全退出，显式 `work_token.release()`。SessionState 删除当前 Running Work；若下一项为 Prompt，发送 ReadyEvent，AgentRuntime 自动领取。

| 阶段 | Compact WorkStatus | SessionStatus |
| --- | --- | --- |
| Run 执行期间排队 | Pending | Busy |
| Run 安全结束，Compact 成为队首 | Pending | Idle |
| Consumed 已通知客户端 | Pending | Idle |
| /compact Acquire 成功 | Running | Idle |
| Compact 执行成功、失败或取消后安全收尾 | 出队 | Idle |
| 后续 Prompt 启动新 Run | 已删除，Prompt Running | Busy |

客户端始终不执行时，可撤销仍 Pending 的 Work，或采用经产品确认的等待过期策略。必须与并发 Acquire 原子竞争；若 Acquire 已成功则转为业务取消和安全收尾，不能因客户端等待超时直接删除 Running。

## 7. 实现示例二：Prompt 端到端排队逻辑

Prompt 与 Compact 共用队列和 Acquire，但由 AgentRuntime 直接响应 ReadyEvent，客户端无需在收到 Consumed 后重复发送 Prompt。

### 7.1 场景一：空闲时提交 Prompt

```mermaid
sequenceDiagram
    participant U as Client
    participant API as Prompt API
    participant Q as SessionWorkQueue
    participant R as AgentRuntime
    participant L as AgentLoop

    U->>API: prompt 1
    API->>Q: enqueue(Prompt 1)
    Q-->>API: WorkId
    API-->>U: 已受理
    Q-->>R: SessionWorkReadyEvent
    R->>Q: SessionWorkAcquireWaterfall
    Q->>Q: Prompt 1 标记 Running
    Q-->>R: WorkToken + CancellationToken + Works
    Q-->>U: queued_command_consumed
    R->>R: 更新 SessionStatus Busy
    R->>L: 执行 Run
    L-->>R: LoopResult
    R->>R: 安全收尾和结果报告
    R->>R: 更新 SessionStatus Idle
    R->>Q: work_token.release()
```

Prompt 受理：

```rust
async fn prompt_api(request) -> Result<WorkId> {
    authorize_prompt(&request)?;
    let queue = session_state.get_queue(request.session_id.clone());
    let display = request.text.clone();
    queue.enqueue(SessionWork {
        work_id: new_work_id(),
        owner: AGENT_RUNTIME,
        kind: WorkKind::Prompt,
        status: WorkStatus::Pending,
        payload: accepted_prompt(request)?, // 保留原主体、限制、恢复语义
        display: Some(display.into()),
        queued_at: now(),
    })
}
```

AgentRuntime 监听 Ready 并在所属受管理的异步执行任务中调度：

```rust
async fn on_work_ready(event: SessionWorkReadyEvent) -> Result<()> {
    if event.owner != AGENT_RUNTIME || event.kind != WorkKind::Prompt {
        return Ok(());
    }

    // Ready 仅是唤醒；以 Acquire 返回的当前真实 Work 为准。
    let acquired = waterfall::<SessionWorkAcquireWaterfall>(
        SessionWorkAcquireRequest {
            session_id: event.session_id,
            owner: AGENT_RUNTIME,
            kind: WorkKind::Prompt,
        }
    ).await?;

    let result = run_agent(
        acquired.works,
        acquired.cancellation_token,
    ).await;

    // run_agent 返回在此约定为已安全退出，包含对应输入报告。
    acquired.work_token.release()?;
    handle_result(result);
    Ok(())
}
```

如果 run_agent 仅返回启动回执，必须由 Run 真正安全结束的收尾路径释放 Token，而不是启动函数返回后释放。运行状态和完成事件按实际 Run 事实处理。

现有 Prompt API 如需保留 Started/Queued 差异，必须以真实 Run 启动及报告为准。WorkId 可用于排队关联，但不得伪造 RunId。若受理承诺跨进程恢复，需要迁移原有 recovery admit 等语义，而不是仅因进程内 enqueue 成功返回持久化承诺。

### 7.2 场景二：Run 内连续 Prompt 消费

当前 Prompt1 Running；用户先后提交 Prompt2、Prompt3、Compact、Prompt4。

```mermaid
sequenceDiagram
    participant U as Client
    participant Q as SessionWorkQueue
    participant R as AgentRuntime
    participant L as AgentLoop

    Note over L: Run 1 正在运行
    U->>Q: enqueue(Prompt 2)
    U->>Q: enqueue(Prompt 3)
    U->>Q: enqueue(Compact)
    U->>Q: enqueue(Prompt 4)
    L->>R: Model Request Before Waterfall
    R->>Q: take_prompts(running_work_id)
    Q-->>R: Prompt 2, Prompt 3
    Q-->>U: queued_command_consumed
    R-->>L: 更新本次请求的 LoopContext
    L->>L: 请求 LLM
    Note over Q: Compact, Prompt 4 继续等待
    L-->>R: Run 1 安全结束
    R->>Q: work_token.release()
    Q-->>U: Compact consumed
```

在 AgentRuntime 注册 Model Request Before Waterfall，不要求 AgentLoop 自身注入 Queue Service。

```rust
async fn before_model_request(ctx: &mut LoopContext) -> Result<()> {
    let queue = session_state.get_queue(ctx.session_id.clone());
    let prompts = queue.take_prompts(ctx.running_work_id.clone())?;
    // 绑定当前 Run，保存各 WorkId/SubmissionId，并装配至实际发送的请求。
    apply_prompts_to_request(ctx, prompts)?;
    Ok(())
}
```

take_prompts 原子检查 Running Work 是当前 Runtime 的授权 Prompt，从第一条 Pending 开始消费连续兼容的 Prompt；遇到 Command 或不兼容项立即停止，不跳过。

```rust
fn take_prompts(running_work_id) -> Result<Vec<SessionWork>> {
    // lock current session
    // validate current running identity and prompt owner
    // take contiguous compatible head prompts; stop at command / mismatch
    // register single batched consumed + pending snapshot
    // unlock and publish
    // Runtime owns the returned inputs and outcomes
}
```

如果当前请求已经发出，本次新输入等待下一次可用的 Before Waterfall，不修改在途 LLM 请求。被取出后的输入归 Runtime 所有；后续装配失败、取消或 Run 报告必须覆盖这些 ID，不能静默丢失或未经幂等规则重新入队。Prompt2、Prompt3 一起进入实际模型请求，Compact 和 Prompt4 保持等待。

### 7.3 场景三：Run 结束仍有 Prompt

例如 Prompt1 最后一个 LLM 请求结束后，到达 Prompt2、Prompt3、Compact，当前 Run 已经没有更多 Before Waterfall。

```mermaid
flowchart TD
    A[Run 1 安全结束] --> B[work_token.release]
    B --> C[Prompt 2 成为可执行队首]
    C --> D[SessionWorkReadyEvent]
    D --> E[AgentRuntime 调用 AcquireWaterfall]
    E --> F[批量领取 Prompt 2 与 Prompt 3]
    F --> G[启动 Run 2]
    G --> H[Run 2 安全结束并 Release]
    H --> I[Compact 成为队首，通知客户端]
```

不需要原地修改任务类型，也不需要把 Steering 搬到 Followup 队列。FIFO 保证先执行留下的 Prompt，再执行命令。

### 7.4 流程对比

| 对比 | Compact | Prompt |
| --- | --- | --- |
| 初始请求 | enqueue 命令 | Prompt API |
| WorkKind | Command("compact") | Prompt |
| Ready 后 | SSE 通知客户端 | 内部事件唤醒 Runtime |
| 是否二次 HTTP | 是，不传 UUID | 否 |
| 实际 Acquire | 原有 /compact API | AgentRuntime |
| 批量领取 | 不支持 | 连续兼容前缀 |
| Run 内注入 | 禁止 | take_prompts |
| Abort | CancellationToken | CancellationToken |
| 完成 | WorkToken.release | WorkToken.release |
| 更新 SessionStatus | 否 | 是 |

## 8. Abort、SessionStatus 与业务安全

```mermaid
flowchart TD
    A[Abort API] --> B[SessionState]
    B --> C{匹配 Running Work}
    C -->|否| D[无活动任务或目标过期]
    C -->|是| E[锁外触发 CancellationToken.cancel]
    E --> F[业务响应取消]
    F --> G[停止并安全收尾]
    G --> H[WorkToken.release]
    H --> I[调度后续 Work]
```

Cancel 请求与 release 不等价，Pending 撤销与 Running 取消也不等价。异常、panic、Future Drop、超时、HTTP 断开不能证明安全退出。业务任务需要明确清理；故障无法确认时保持占用并进入受控恢复。新 Command 不能重复申请同一个 Session 的执行资格；Run 内嵌业务使用当前执行范围。

SessionStateService 提供逻辑状态接口：

```rust
fn get_queue(session_id: SessionId) -> SessionWorkQueueHandle;
fn get_status(session_id: SessionId) -> SessionStatus;
fn set_status(session_id: SessionId, status: SessionStatus);
```

仅 AgentRuntime 按现有 VisibilityStatus 计算事实更新 SessionStatus。具体 set_status 内部需校验当前运行身份/代次，避免旧 Run 的迟到状态覆盖新 Run；最终 Idle 应在旧 Runtime 的安全退出边界与 release 顺序一致地提交。SessionStatus 不由 WorkStatus 推导，也不用于判断互斥资格。

| 场景 | SessionStatus | WorkStatus |
| --- | --- | --- |
| Run 运行 | Busy | Prompt Running |
| Run 等待用户反馈 | RequiresAction | Prompt Running |
| Run 停止 / Compact 已 Pending 或 Running | Idle | Command Pending 或 Running |
| 无任务 | Idle | 无 |

`session.status`、`session.state_changed` 和 `session.idle` 由 SessionState 统一投影，并由 Status API 查询相同来源。保留真实 active RunId 请求头和 Runtime 的 `session.completed`、`session.error`，均为单次 Run 事实，不为 Compact 伪造 Run。权限、用户问题回复等控制操作不参加 FIFO，以免等待反馈死锁。

## 9. 对外事件统一投影

保留现有事件名 `session.queued_command_snapshot`（等待区全量快照）和 `session.queued_command_consumed`（消费或兼容的命令执行通知）。现有三个消费数组按位置对应、Unix 毫秒时间、稳定 commandUuid；不新增重复的 Runtime 投影。

| 操作 | 内部 Ready | Snapshot | Consumed |
| --- | --- | --- | --- |
| 可见 Work 入队 | 出现新可执行队首时 | 是 | 否 |
| Prompt Acquire | 否 | 是 | 按批次一次 |
| take_prompts | 否 | 是 | 按批次一次 |
| 客户端 Command 就绪 | 是 | 更新等待区 | 是，兼容通知，仍 Pending |
| 该 Command 实际 Acquire | 否 | 若可见等待区无变化则无需 | 不重复发送 |
| Running Release | 有下一可执行队首时 | 若等待区变化才发送 | 否 |
| Pending 撤销 | 有新可执行队首时 | 是 | 否 |

Snapshot 只展示需要可见的 Pending Work；已发送客户端执行通知的 Pending Command 在外部等待区不再重复显示，内部仍然持有记录。mute/隐藏 Work 不发送可见消费事件。事件是观察性通知，SSE 失败不回滚队列或重新执行 Work。临界区内登记顺序事实，锁外有序发布；重连获得权威状态并恢复已就绪 Command 的通知。公开 inputType 新增 command 及旧客户端如何使用 Consumed 必须核验；用户指定的触发行为不可扩展为“所有 Prompt 都需客户端二次调用”。

## 10. 源码迁移与实施顺序

以下文件位置参考 V1.2 的固定源码基线，不表示已经修改或再次核验当前仓库。

| 模块 | 建议改造范围 |
| --- | --- |
| session-state（新增） | Service、SessionState、SessionWorkQueue、Token、Ready、Acquire、事件投影 |
| session-controller/api/prompt_async.rs | 转交统一 Prompt 受理；保留 Started/Queued、commandUuid 及身份 |
| session-controller/api/status.rs、event.rs | 状态读取下沉，取消旧 SessionStatus 重复投影 |
| agent-runtime/src/v2/runtime/instance.rs | 取消绕过队列的独立提交；现有受理、身份、恢复、批量兼容迁移至单队列协作 |
| agent-runtime/src/v2/runtime/worker.rs | Run 安全收尾后 release；对 Ready 的调度代替直接 Followup pop；保留 continuation 与结果报告 |
| agent-runtime/src/v2/queue/mod.rs、queue/events.rs | 删除独立 Steering/Followup 队列及重复公开聚合；保留业务输入结构、恢复及报告语义 |
| agent-runtime/src/plugin/public_events.rs | 队列和 Session 状态投影唯一化；保留单 Run completed/error |
| Compact / CD / Goal 等 | 顶层互斥入口按 acquire-token-release 规则；内部自动操作不重复申请 |
| AgentLoop | Model Request Before Waterfall 由 Runtime 扩展，不直接耦合队列 |
| SSE/SDK/客户端 | 兼容命令 consumed 触发、Stable ID、重连补投及批量报告 |

建议新增插件目录：

```text
session-state/
├── src/
│   ├── lib.rs
│   ├── plugin.rs
│   ├── service.rs
│   ├── state.rs
│   ├── queue.rs
│   ├── work.rs
│   ├── token.rs
│   └── event.rs
```

实施建议：

1. 验证 Cordis Waterfall 请求响应、唯一处理者、可靠通知和插件下线语义；确定公共 contracts。
2. 实现 SessionWorkQueue 单元测试、Token 生命周期、原子 FIFO 和 Command 唯一性。
3. 接入 Compact 客户端驱动流程，验证现有 HTTP/SSE 兼容、Pending Ready 和超时撤销。
4. 接入 Runtime 的 Prompt 受理、Ready 调度、Before Waterfall 批量消费及 Run 释放；审计所有直接启动（内部任务、Goal、恢复）路径。
5. 同时迁移状态查询和状态/队列 SSE 所有权，关闭旧队列和重复事件源，再启用完整闭环。
6. 完成 Abort、权限等待、异常关闭、恢复及客户端重连等集成测试。原有 recovery 与 SubmissionReport 语义必须得到覆盖。

## 11. 核心验收场景

| 编号 | 场景 | 必须满足 |
| --- | --- | --- |
| Q01 | 并发 enqueue 两个 Command | 同 Session 仅一个未完成 Command，第二个明确冲突 |
| Q02 | 并发 Acquire 同队首 | 只有一次获得资格，不能重复启动 |
| Q03 | P1/P2/Command/P3 | P1/P2 批量或连续执行；Command 独占；P3 最后 |
| Q04 | 当前 Running P1，Pending P2/P3/Command/P4 | 只消费 P2/P3，P4 不跨屏障 |
| Q05 | Run 结束未消费 P2/P3 | Release 后新 Run 领取两条，不自定义类型转换 |
| Q06 | 同时存在不兼容 Prompt | 停在前缀边界，不跨主体合并 |
| C01 | Command Pending 时客户端提前调用 | Acquire 拒绝，不重新入队、不绕过 |
| C02 | Command 成为队首并发送 Consumed | 仍 Pending；后续 Prompt 不可执行 |
| C03 | /compact 原有参数调用 | 使用 Session+owner+kind 定位；Acquire 成功才 Running |
| C04 | 重复 /compact 与 Ready 重投 | 当前 Work 只能获得一次执行资格 |
| C05 | Command 已就绪但客户端断线 | 按既有协议恢复通知或安全撤销 Pending；无永久漏通知 |
| C06 | 无匹配排队命令的直接 /compact | 按评审明确的旧接口策略，不得绕过队列 |
| E01 | 一批 Prompt 被领取 | 保留所有 ID；Consumed 三个数组对应、一次逻辑批次 |
| E02 | Pending 撤销 / mute | 撤销不伪造消费；隐藏项不展示 |
| E03 | Consumed 之后客户端 Command Acquire | 不重复发送 Consumed；Snapshot 不重现已通知项 |
| E04 | 通知发送失败或乱序 | 调度权威来自 Queue；有序投影/重连修复，不重新执行业务 |
| A01 | Running Abort | 只触发匹配取消令牌；安全退出后 release |
| A02 | 旧 Token 或迟到取消 | 不得释放或取消新 Work |
| A03 | 清理失败、panic、Future Drop | 不自动释放；受控恢复并记录故障 |
| S01 | Compact Running | SessionStatus 仍可 Idle，靠 Queue 保证互斥 |
| S02 | AgentRequiresAction | Runtime 更新 RequiresAction；回复不排队 |
| S03 | 旧 Run 状态迟到 | 不能覆盖新运行身份状态 |
| S04 | Run 完成与 Compact 交接 | completed 根据 RunId；SessionStatus 依据 Runtime，不伪造命令 Run |
| M01 | 多 Session | 单 Session 互斥，不阻塞其他 Session |
| M02 | 重启及恢复 | 保留原 Runtime 受理/报告约束；未持久化部分不能宣称可恢复 |

## 12. 待评审及结论

**已确认的设计边界：** 一份 FIFO SessionWorkQueue；Prompt/Command；Pending/Running；唯一未完成 Command；ReadyEvent + AcquireWaterfall + WorkToken/CancellationToken；客户端 Compact 不传 UUID；只有实际 Acquire 才 Running；显式 release；SessionStatus 由 Runtime 更新。

**实施必须确认：**
- Cordis Waterfall 能可靠确认唯一处理者的返回，Token 的有效性与插件卸载；ReadyEvent 的可靠唤醒与重检查。
- 旧客户端 /compact 是否支持无排队直接调用，迟到重复请求如何处理；唯一 Command 仍不能识别已结束的旧批次。需要更强跨批次幂等时再协商请求标识。
- 客户端驱动 Command 的 Consumed 提前通知、Snapshot 隐藏与连接重放；明确 Pending 等待超时或主动撤销策略。
- 原有 Prompt 批量兼容规则、恢复持久化、SubmissionReport、真实 RunId 及 SSE wire 类型。
- 同一 Session 的命令并存限制目前按 Pending 和 Running 均计入；若未来产品放开需要重新评审无需 UUID 的假设。
- 当前为概要伪代码，不声称已编译、已改造源代码或完成 Cordis/SSE 集成验证。

结论：底层协调服务提供统一排队和执行资格；上层根据业务决定触发方式。客户端驱动 Compact 与服务端自动 Prompt 共用同一 SessionWorkQueue，不以统一调用形式牺牲原接口兼容性。

