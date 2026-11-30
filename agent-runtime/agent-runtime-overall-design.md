# AgentRuntime 整体架构设计

> **版本：** V1.0\
> **语言：** Rust（接口与流程以 Rust 风格伪代码描述）\
> **状态：** 架构设计评审稿\
> **定位：** AgentLoop 的上层运行管理与调度层

------------------------------------------------------------------------

## 1. 设计目标与范围

### 1.1 设计目标

AgentRuntime 位于 AgentLoop 之上，是 Agent
的外部运行入口和运行协调层。它负责接收外部输入、管理一次任务链的生命周期、创建和管理
Loop Run、处理 Loop 结束后的
Followup，并向调用方提供统一的控制、状态查询和事件订阅接口。

AgentRuntime 的核心目标：

1.  对外提供稳定的 `submit`、`abort`、`status`、`wait`、`subscribe` 和
    `shutdown` 接口。
2.  管理 Loop 的创建、启动、运行、结束和资源回收。
3.  在当前 Loop 完全结束后，根据 Followup 队列决定是否创建新的 Loop
    Run。
4.  对运行状态、Action 等外部可观察事实进行聚合。
5.  为 Submit、Abort、LoopFinished、Followup
    调度等并发操作提供确定的协调边界。
6.  保持 Runtime 与 Loop 的职责清晰，避免 Runtime 重新实现 Loop
    内部的执行调度。

### 1.2 核心设计原则

-   **Runtime 管理 Loop，不执行 Loop。** Runtime 不参与
    Turn、Phase、模型请求和工具调度。
-   **Loop 管理单次执行，Runtime 管理任务链。** Loop 内部 Resume
    不创建新的 Loop Run；Loop 完全结束后的 Followup 才创建新的 Loop
    Run。
-   **运行控制集中协调。** 影响 Runtime 生命周期的命令和 Loop
    终态通知，统一经过 RuntimeCoordinator。
-   **状态与事件分离。**
    状态快照是当前事实；事件用于通知和追踪，不作为唯一状态来源。
-   **取消采用协作式协议。** Abort 表示请求中断，不等于任务已经退出。
-   **默认串行执行。** 一个 Runtime 实例同一时刻最多运行一个 Loop
    Run；后续输入排队处理。
-   **不隐式混用输入语义。** Submit、Followup 和 Steer
    是不同概念，不互相替代。

### 1.3 设计范围

本文定义：

-   AgentRuntime 的职责与分层；
-   Runtime、Execution、LoopRun 的关系；
-   Submit、Abort、Wait、Shutdown 等对外接口；
-   Followup 的接收、排队和调度；
-   Runtime 状态机及状态聚合；
-   LoopFactory、LoopHandle 的所有权与生命周期；
-   Action 等待事实的聚合；
-   并发协调、事件通知和错误处理；
-   Rust 风格接口及核心流程；
-   关键测试场景。

### 1.4 非目标

以下能力不属于 AgentRuntime：

  能力                           归属
  ------------------------------ ----------------------------------------
  Turn 循环与 Phase 顺序         AgentLoop
  Turn 是否继续                  Loop 内 TurnContinuationPolicy
  同一个 Loop 是否 Resume        Loop 内 LoopResumePolicy / Coordinator
  Steer 队列消费与 Lease 管理    AgentLoop
  LLM 请求与响应解析             Model Handler / Parser
  工具并发、权限和工具结果归集   Tool Executor
  Session 上下文装配与持久化     Session Service
  工具等待用户反馈的具体协议     ActionService / Tool 模块
  跨进程运行恢复                 本版本不支持

------------------------------------------------------------------------

## 2. 整体架构

### 2.1 分层结构

``` mermaid
flowchart TD
    CLIENT[调用方 / Application] --> API[AgentRuntime API]

    subgraph RUNTIME[AgentRuntime]
        API --> COORD[RuntimeCoordinator]
        COORD --> EXEC[ExecutionManager]
        COORD --> FQ[FollowupQueue]
        COORD --> FACTORY[LoopFactory]
        COORD --> ACTION[ActionAggregator]
        COORD --> EVENTS[RuntimeEventPublisher]
        EXEC --> CONTROL[Runtime Run Control]
    end

    FACTORY --> LOOP[AgentLoop / LoopEngine]
    COORD <-->|LoopHandle / LoopOutcome| LOOP
    LOOP --> SERVICES[Model / Session / Tool Services]
    ACTION <-->|Action Events| ACTION_SVC[ActionService]
```

AgentRuntime 是组合根和运行协调层。它装配 Loop 所需依赖，通过
LoopFactory 创建 Loop，并持有当前 Loop 的控制句柄。LoopEngine
自己负责内部执行，Runtime 只通过 LoopHandle、LoopOutcome
和生命周期事件与其交互。

### 2.2 模块组成

  --------------------------------------------------------------------------------
  模块                      核心职责                      不负责
  ------------------------- ----------------------------- ------------------------
  `AgentRuntime`            对外 Facade，暴露稳定 API     直接执行调度细节

  `RuntimeCoordinator`      串行协调命令、状态迁移和 Loop 执行模型或工具
                            生命周期                      

  `ExecutionManager`        管理 Execution、当前          Loop 内部 Phase
                            LoopRun、取消控制和最终报告   

  `FollowupQueue`           按 Execution                  Steer 消费
                            管理后续输入，FIFO 调度       

  `LoopFactory`             创建 Loop 实例及其运行依赖    决定 Loop 内部续跑

  `LoopHandle`              查询、Abort、等待指定 LoopRun 修改 LoopContext
                            结束                          

  `ActionAggregator`        聚合待反馈 Action 的状态事实  控制 Loop 暂停或改变
                                                          LoopStatus

  `RuntimeEventPublisher`   发布 Runtime                  作为状态事实的唯一来源
                            状态和生命周期事件            
  --------------------------------------------------------------------------------

初期可以将这些模块实现为 Runtime
内部组件，不要求每个模块都单独成为一个独立 Service 或线程。

### 2.3 Runtime 与 Loop 的依赖方向

-   Runtime 依赖 Loop 的抽象接口，不依赖 Loop 内部具体 Phase Handler。
-   Loop 不依赖 AgentRuntime。
-   Loop 结束后通过结果返回或生命周期通知告知 Runtime。
-   Runtime 根据 LoopOutcome 决定结束 Execution，或启动下一个 Loop Run。
-   Runtime 不通过观察每个 Phase 来驱动自身状态机。

------------------------------------------------------------------------

## 3. 核心标识与生命周期模型

Runtime 层必须区分 Runtime 实例、任务链和单次 Loop 执行，避免多个
`run_id` 表达相同语义。

### 3.1 标识定义

  -------------------------------------------------------------------------
  标识                    生命周期                 说明
  ----------------------- ------------------------ ------------------------
  `RuntimeId`             Runtime 实例生命周期     标识一个 AgentRuntime
                                                   实例

  `ExecutionId`           一条外部任务链生命周期   关联主输入及其 Followup

  `SubmissionId`          一次输入提交生命周期     标识一次外部 Submit 或
                                                   Followup 输入

  `LoopRunId`             单次 Loop Run 生命周期   对应 Loop 层的 `run_id`

  `ActionId`              单个 Action 生命周期     标识一次待用户反馈操作
  -------------------------------------------------------------------------

关系示意：

``` mermaid
flowchart TD
    R[RuntimeId]
    R --> E[ExecutionId = E1]
    E --> S1[Submission S1 / 初始输入]
    E --> L1[LoopRunId = L1]
    L1 -->|Loop End| F1[Followup S2]
    F1 --> L2[LoopRunId = L2]
    L2 -->|Loop End| F2[Followup S3]
    F2 --> L3[LoopRunId = L3]
```

### 3.2 Execution 与 LoopRun 的区别

**Execution** 是 Runtime
管理的一条外部任务链。它可以由一个初始输入开始，并在 Loop
完全结束后处理零个或多个 Followup。

**LoopRun** 是 AgentLoop 的一次独立运行。每个 LoopRun 有独立的
`LoopRunId`、LoopContext、预算和 Loop 生命周期。

  ------------------------------------------------------------------------------
  对比                    Execution                      LoopRun
  ----------------------- ------------------------------ -----------------------
  所属模块                Runtime                        Loop

  生命周期                从初始输入被接受到任务链终结   从 Loop 启动到 Loop End

  数量关系                一个 Execution 可包含多个      一个 LoopRun 只属于一个
                          LoopRun                        Execution

  ID                      `ExecutionId`                  `LoopRunId`

  Followup                管理其队列                     不消费外部 Followup

  Resume                  不直接参与                     保留同一个 LoopRunId
  ------------------------------------------------------------------------------

### 3.3 输入语义

必须区分三种输入：

  --------------------------------------------------------------------------------
  输入类型                含义                             处理位置
  ----------------------- -------------------------------- -----------------------
  Submit                  外部提交一个新输入               AgentRuntime

  Followup                当前 Loop                        Runtime FollowupQueue
                          完全结束后，任务链中的后续输入   

  Steer                   希望影响当前 Loop                Loop SteerQueue
                          后续模型请求的引导输入           
  --------------------------------------------------------------------------------

约束：

1.  `submit` 是外部入口，不代表 Steer。
2.  `followup` 是 Runtime 内部调度语义，不是 Loop ToolResult。
3.  Steer 只能通过 Loop 提供的独立接口进入当前 Loop，不应混入
    FollowupQueue。
4.  本设计默认 Runtime 忙碌时收到的普通 Submit 被接收到当前 Execution 的
    Followup
    队列；若产品需要并行的独立任务，应另行提供显式排队策略或独立 Runtime
    实例。

------------------------------------------------------------------------

## 4. 运行模型与并发策略

### 4.1 默认运行策略

一个 Runtime 实例默认采用单活动 Loop 模型：

-   同一时刻最多有一个活动 Execution；
-   一个活动 Execution 同一时刻最多有一个活动 LoopRun；
-   一个 LoopRun 内部可以发生多个 Turn 和 Loop Resume；
-   当前 Loop 完全结束后，Runtime 才能启动下一个 Followup LoopRun；
-   不同 Execution 不交叉消费 Followup。

这使 Runtime 的调度语义简单、可预测，也避免同一 Runtime 内多个 Loop
同时修改同一会话资源。

### 4.2 Submit 路由规则

``` text
submit(message)
    |
    v
Runtime 是否已 Shutdown?
    |-- 是 --> Rejected(Disposed)
    |
    v
是否存在活动 Execution?
    |-- 否 --> 创建 Execution，进入 Starting，启动首个 LoopRun
    |
    |-- 是 --> 将输入加入该 Execution 的 FollowupQueue
               返回 Queued
```

Submit 不会自动中断当前 Loop，也不会自动变成 Steer。

### 4.3 Followup FIFO 规则

-   Followup 按 Runtime 接受顺序分配单调递增的 `sequence`。
-   同一个 Execution 内按 FIFO 消费。
-   当前 Loop 未完成时不启动 Followup Loop。
-   当前 Loop 正常结束后，Coordinator 检查 FollowupQueue。
-   队列非空则取出一个输入，创建新的 LoopRun。
-   队列为空则 Execution 完成。
-   新 Execution 不得消费旧 Execution 的 Followup。

FollowupQueue
应设置最大容量。队列满时拒绝新输入并返回明确错误，不允许无限积压。

### 4.4 Followup 的停止语义

  --------------------------------------------------------------------------
  当前情况                            行为
  ----------------------------------- --------------------------------------
  Loop 正常完成，队列有输入           启动下一个 LoopRun

  Loop 正常完成，队列为空             Execution Completed

  Loop 自然停止但 Loop 内部决定       Runtime 不介入，等待 Loop 最终结束
  Resume                              

  Loop 被 Abort                       Execution Interrupted，不再自动调度
                                      Followup

  Loop Failed                         Execution Failed，默认不自动调度
                                      Followup

  Followup 创建 Loop 失败             Execution
                                      Failed，保留失败输入和错误信息

  Runtime Shutdown                    停止接收输入，取消活动运行，清理队列
  --------------------------------------------------------------------------

默认情况下，Abort 和 Failed 都不会自动消费
Followup。若未来需要失败重试，应增加显式 RetryPolicy，而不是隐式重启。

------------------------------------------------------------------------

## 5. Runtime 状态机

Runtime 有两个不同层级的状态：Runtime 实例状态和 Execution
状态。二者不能混为一个状态机。

### 5.1 Runtime 实例状态

``` rust
enum RuntimeStatus {
    Idle,
    Busy,
    Disposed,
}
```

  状态         含义
  ------------ -------------------------------------------
  `Idle`       没有活动 Execution，可以接受并启动新任务
  `Busy`       正在启动、执行、结束 Loop 或调度 Followup
  `Disposed`   Runtime 已关闭，不再接受新任务

`Busy` 期间可以存在待处理 Followup；Action 等待也不改变 RuntimeStatus。

### 5.2 Execution 状态

``` rust
enum ExecutionStatus {
    Queued,
    Starting,
    Running,
    SchedulingFollowup,
    Aborting,
    Completed,
    Interrupted,
    Failed,
}
```

终态为：

-   `Completed`
-   `Interrupted`
-   `Failed`

`SchedulingFollowup` 表示前一个 Loop 已结束，Runtime
正在决定是否启动下一个 LoopRun。它不是 Loop 的状态。

### 5.3 Execution 状态机

``` mermaid
stateDiagram-v2
    [*] --> Queued
    Queued --> Starting: 获得执行资格
    Starting --> Running: Loop 启动成功
    Starting --> Failed: 创建或启动失败

    Running --> SchedulingFollowup: Loop 正常结束
    SchedulingFollowup --> Starting: Followup 非空
    SchedulingFollowup --> Completed: Followup 为空

    Queued --> Aborting: Abort accepted
    Starting --> Aborting: Abort accepted
    Running --> Aborting: Abort accepted
    SchedulingFollowup --> Aborting: Abort accepted

    Aborting --> Interrupted: 取消与必要清理完成
    Running --> Failed: Loop Failed
    SchedulingFollowup --> Failed: Followup 启动失败
```

说明：

1.  Execution 状态表达 Runtime 任务链的生命周期。
2.  LoopStatus 仍由 LoopControl 管理。
3.  Action pending 是独立运行事实，不增加 Execution 状态。
4.  只有完成必要清理后才发布 Execution 终态。
5.  Runtime `Idle` 只能在活动 Execution 终结且 Runtime
    没有其他待执行任务时发布。

### 5.4 Runtime 快照

``` rust
struct RuntimeSnapshot {
    runtime_id: RuntimeId,
    status: RuntimeStatus,
    active_execution_id: Option<ExecutionId>,
    active_loop_run_id: Option<LoopRunId>,
    execution_status: Option<ExecutionStatus>,
    loop_status: Option<LoopStatus>,
    pending_followups: usize,
    pending_actions: usize,
    version: u64,
}
```

`pending_actions` 和 `pending_followups` 是聚合事实，不是互斥状态。

例如：

``` text
RuntimeStatus   = Busy
ExecutionStatus = Running
LoopStatus      = Running
PendingActions  = 2
PendingFollowups= 1
```

该状态表示 Loop 正常运行，当前有两个等待反馈的
Action，同时还有一个后续输入排队。

------------------------------------------------------------------------

## 6. 对外 API

### 6.1 API 设计原则

-   API 面向调用方，隐藏内部调度实现。
-   所有异步等待都应支持取消或有界退出。
-   Abort 的受理与真正退出分开表达。
-   Wait 必须绑定指定 `ExecutionId`，不能只等待 Runtime 变成 Idle。
-   Submit 返回明确的接收结果。
-   对外 ID 应由 Runtime 生成或校验，不允许调用方伪造内部 LoopRunId。

### 6.2 核心接口

``` rust
#[async_trait]
trait AgentRuntime: Send + Sync {
    async fn submit(
        &self,
        message: UserMessage,
    ) -> Result<SubmitReceipt, RuntimeError>;

    async fn abort(
        &self,
        execution_id: ExecutionId,
    ) -> Result<AbortReceipt, RuntimeError>;

    fn status(&self) -> RuntimeSnapshot;

    async fn wait(
        &self,
        execution_id: ExecutionId,
    ) -> Result<ExecutionReport, RuntimeError>;

    fn subscribe(&self) -> RuntimeEventReceiver;

    async fn shutdown(
        &self,
        mode: ShutdownMode,
    ) -> Result<(), RuntimeError>;
}
```

### 6.3 Submit

``` rust
struct SubmitReceipt {
    submission_id: SubmissionId,
    execution_id: ExecutionId,
    disposition: SubmitDisposition,
}

enum SubmitDisposition {
    Started,
    Queued {
        position: usize,
    },
}
```

语义：

-   Runtime 空闲：创建 Execution，返回 `Started`。
-   Runtime 忙碌：将输入加入当前 Execution 的 FollowupQueue，返回
    `Queued`。
-   Runtime 已关闭：返回 `RuntimeDisposed`。
-   Followup 队列已满：返回 `QueueFull`。
-   Submit 成功受理后，Runtime 必须保证输入被持有，不能因 Loop
    创建失败而静默丢弃。

建议为 Submit 增加可选幂等键
`idempotency_key`，避免调用方重试造成重复排队。

### 6.4 Abort

``` rust
enum AbortDisposition {
    Accepted,
    AlreadyAborting,
    AlreadyFinished,
}

struct AbortReceipt {
    execution_id: ExecutionId,
    disposition: AbortDisposition,
}
```

语义：

-   Abort 作用于明确的 `ExecutionId`。
-   Abort 先在 Runtime 控制边界记录中断意图，再触发当前 Loop
    的协作式取消。
-   若 Loop 尚未创建，取消意图仍然有效，后续不得正常启动 Loop。
-   若 Loop 已创建但尚未挂接，挂接时必须检查取消意图。
-   重复 Abort 返回 `AlreadyAborting`。
-   Execution 已终结返回 `AlreadyFinished`。
-   Abort 返回 `Accepted` 不代表任务已经退出。

### 6.5 Wait

``` rust
async fn wait(
    execution_id: ExecutionId,
) -> Result<ExecutionReport, RuntimeError>;
```

Wait 等待指定 Execution 的终态。即使该 Execution 结束后 Runtime
已启动其他任务，Wait 仍然返回原 Execution 的结果。

不以 `wait_for_idle()` 作为主要 API，因为 Runtime
可能在一个任务结束后立即启动下一个任务。

### 6.6 Shutdown

``` rust
enum ShutdownMode {
    Graceful,
    AbortActive,
}
```

-   `Graceful`：拒绝新输入，停止接收新的 Followup；允许当前 Loop
    完成当前受控运行后结束。未执行的 Followup 按关闭策略报告或交还。
-   `AbortActive`：拒绝新输入，取消活动 Execution，等待必要清理。
-   Shutdown 完成后 Runtime 进入 `Disposed`。
-   多次 Shutdown 应具有幂等语义。

------------------------------------------------------------------------

## 7. Runtime 与 Loop 的接口边界

### 7.1 LoopFactory

LoopFactory 负责创建 Loop 实例及其依赖。Runtime 不直接构造 LoopEngine
的内部组件。

``` rust
#[async_trait]
trait LoopFactory: Send + Sync {
    async fn create(
        &self,
        request: LoopCreateRequest,
    ) -> Result<LoopInstance, LoopCreateError>;
}

struct LoopCreateRequest {
    runtime_id: RuntimeId,
    execution_id: ExecutionId,
    submission_id: SubmissionId,
    cancellation: CancellationToken,
}

struct LoopInstance {
    loop_run_id: LoopRunId,
    handle: LoopHandle,
}
```

LoopFactory 可以负责装配 Model、Session、Tool、Handler 和 Loop
配置，但不负责决定 Turn 是否继续或 Loop 是否 Resume。

### 7.2 LoopHandle

``` rust
trait LoopHandle: Send + Sync {
    fn loop_run_id(&self) -> LoopRunId;

    fn status(&self) -> LoopStatus;

    fn abort(&self) -> AbortResult;

    async fn wait(
        &self,
    ) -> Result<LoopOutcome, LoopJoinError>;

    fn subscribe_status(&self) -> LoopStatusReceiver;
}
```

LoopHandle 是 Loop 的外部控制能力，不暴露 LoopContext 的可变访问。

### 7.3 LoopOutcome

``` rust
enum LoopOutcome {
    Completed {
        report: LoopReport,
    },
    Stopped {
        reason: StopReason,
        report: LoopReport,
    },
    Interrupted {
        report: LoopReport,
    },
    Failed {
        error: LoopError,
        report: LoopReport,
    },
}
```

Runtime 根据 LoopOutcome 做任务链调度：

  LoopOutcome   Runtime 行为
  ------------- ------------------------------------------
  Completed     检查 FollowupQueue
  Stopped       按正常终结处理，检查 FollowupQueue
  Interrupted   Execution Interrupted，不再启动 Followup
  Failed        Execution Failed，默认不再启动 Followup

Loop 内部 Resume 不会向 Runtime 暴露为新的 LoopRun，也不会导致 Runtime
创建新实例。

------------------------------------------------------------------------

## 8. Abort、创建与结束的并发协调

这是 Runtime 最重要的正确性边界。

### 8.1 核心风险

#### 场景 A：Loop 尚未创建时 Abort

``` text
Submit accepted
    |
Runtime 创建 Execution
    |
LoopFactory.create() 正在执行
    |
Abort 到达
    |
LoopFactory.create() 返回 LoopInstance
```

如果 Abort 只调用 LoopHandle，此时 Handle 可能不存在，取消请求就会丢失。

#### 场景 B：Loop 已创建但尚未挂接时 Abort

``` text
LoopFactory.create() 完成
    |
LoopHandle 尚未写入 Execution
    |
Abort 到达
    |
Runtime 准备启动 Loop
```

Runtime 必须在挂接和启动前重新检查中断意图。

#### 场景 C：Loop Finish 与 Abort 竞争

``` text
Loop 正在完成清理
    |
Abort 与 LoopFinished 同时到达
    |
Runtime 准备提交终态
```

必须保证最终状态只有一个确定结果，且不能在 Abort 已提交后启动 Followup。

### 8.2 RuntimeRunControl

每个 Execution 持有独立的运行控制对象：

``` rust
struct ExecutionControl {
    execution_id: ExecutionId,
    cancellation: CancellationToken,
    state: AtomicExecutionState,
    active_loop: Mutex<Option<LoopHandle>>,
}
```

核心要求：

1.  Execution 创建时就创建 CancellationToken，不等待 Loop 创建完成。
2.  Abort 先通过原子状态迁移记录中断意图，再触发 CancellationToken。
3.  LoopFactory 创建期间收到 Abort，创建完成后不得正常启动 Loop。
4.  LoopHandle 挂接前后都必须检查 Execution 状态。
5.  旧 Execution 的控制对象不能影响新 Execution。
6.  不持有 Mutex 跨越 `await`，不在锁内调用外部回调。
7.  Loop 完成与 Abort 的最终提交使用同一运行级同步边界。

### 8.3 终态提交规则

建议为 ExecutionControl 提供统一终态提交：

``` rust
enum TerminalCommit {
    Completed,
    Interrupted,
    Failed,
}

fn try_commit_terminal(
    execution_id: ExecutionId,
    outcome: TerminalCommit,
) -> Result<CommitResult, RuntimeError>;
```

规则：

-   Abort 先提交：最终终态为 Interrupted。
-   正常完成先提交：后续 Abort 返回 AlreadyFinished。
-   Failed 先提交：最终终态为 Failed。
-   同一个 Execution 只能成功提交一次终态。
-   终态提交之后不得再启动 Followup。
-   状态提交和事件发布分离；先提交权威状态，再发布事件。

Abort 与 Finish
的竞争应有明确的线性化点。不能仅靠先后到达的异步消息顺序推断最终结果。

### 8.4 清理与资源所有权

-   Runtime 持有 Execution Task 的 JoinHandle 或等价监督句柄。
-   Loop 自己负责 Loop 内部 Finalize、Turn End、Loop End
    和内部资源清理。
-   Runtime 负责等待 Loop 退出、处理 LoopOutcome、关闭 Followup
    入口和完成 Execution 收尾。
-   Runtime 不应通过直接 Drop 整个运行 Future 来模拟 Abort。
-   对取消后仍无法确认结束的外部工具副作用，应由 Tool Executor
    隔离并报告；Runtime 不得假设外部副作用已经停止。

------------------------------------------------------------------------

## 9. FollowupQueue 设计

### 9.1 数据结构

``` rust
struct FollowupItem {
    execution_id: ExecutionId,
    submission_id: SubmissionId,
    sequence: u64,
    payload: UserMessage,
    accepted_at: Timestamp,
}

struct FollowupQueue {
    capacity: usize,
    items: VecDeque<FollowupItem>,
    next_sequence: u64,
    sealed: bool,
}
```

实际实现可以按 Execution 隔离队列，也可以在单活动 Execution
的前提下使用一个队列，但每个条目必须保留
`execution_id`，并在消费时校验归属。

### 9.2 入队

``` rust
fn enqueue(
    execution_id: ExecutionId,
    submission_id: SubmissionId,
    payload: UserMessage,
) -> Result<QueueReceipt, FollowupError>;
```

要求：

-   校验 Execution 仍可接收 Followup。
-   校验队列未达到容量上限。
-   分配单调 sequence。
-   支持幂等提交。
-   队列入队成功后，输入所有权转移给 Runtime。

### 9.3 出队与启动

``` text
LoopFinished(Completed / Stopped)
    |
    v
Execution 是否已 Abort?
    |-- 是 --> Interrupted
    |
    v
FollowupQueue.pop_front()
    |
    +-- None --> Commit Execution Completed
    |
    +-- Some(item)
            |
            v
        创建新的 LoopRunId
            |
            v
        LoopFactory.create()
            |
            v
        启动下一个 Loop
```

### 9.4 Queue Seal

当 Execution 进入 Aborting、Completed 或 Failed 时，FollowupQueue
必须关闭入队入口。

-   Aborting：队列中未执行项标记为 Cancelled 或交还上层。
-   Completed：正常情况下队列应为空；终态提交与入队必须原子协调，避免最后一次空检查之后又有输入进入。
-   Failed：未执行项保留失败报告或交还上层，不静默丢弃。

FollowupQueue 的入队与终态提交需要使用同一协调边界，或者通过 Coordinator
单线程串行化，避免"检查队列为空"与"新 Submit 入队"之间的竞态。

------------------------------------------------------------------------

## 10. Action 聚合与等待用户反馈

### 10.1 设计边界

工具等待用户反馈属于工具交互事实，不是 Loop 生命周期状态。

既定约束：

-   ActionService 按 `LoopRunId` 隔离 Action。
-   当前 ActionService 采用内存运行，不支持跨进程恢复。
-   Loop 等待用户反馈期间，LoopStatus 仍为 Running。
-   工具模块负责 Action 的创建、等待和 Reply 处理。
-   Runtime 只聚合 Action 状态并向外提供观察能力。
-   不引入 LoopStatus.RequireAction。

### 10.2 架构关系

``` mermaid
flowchart TD
    TOOL[Tool Handler] --> AS[ActionService]
    AS --> EVENTS[Action Events]
    EVENTS --> AGG[Runtime ActionAggregator]
    AGG --> SNAP[RuntimeSnapshot / Events]
    USER[外部用户] --> REPLY[Reply API / Application]
    REPLY --> AS
    AS --> TOOL
```

ActionAggregator 不负责实际 Ask/Reply 协议，不持有工具的业务执行逻辑。

### 10.3 Action 快照

``` rust
struct ActionSnapshot {
    loop_run_id: LoopRunId,
    pending_count: usize,
    pending_actions: Vec<ActionInfo>,
}

struct ActionInfo {
    action_id: ActionId,
    kind: ActionKind,
    created_at: Timestamp,
}
```

RuntimeSnapshot 可以聚合：

-   当前 LoopRunId；
-   当前 LoopStatus；
-   Pending Action 数量；
-   Followup 队列长度。

### 10.4 事件

建议独立发布：

``` rust
enum RuntimeActionEvent {
    ActionCreated {
        loop_run_id: LoopRunId,
        action_id: ActionId,
    },
    ActionWaiting {
        loop_run_id: LoopRunId,
        action_id: ActionId,
    },
    ActionReplied {
        loop_run_id: LoopRunId,
        action_id: ActionId,
    },
    ActionCompleted {
        loop_run_id: LoopRunId,
        action_id: ActionId,
    },
    ActionCancelled {
        loop_run_id: LoopRunId,
        action_id: ActionId,
    },
}
```

Ask/Reply 事件与 Runtime 状态变更事件分开。Pending Action
数量变化可以刷新 RuntimeSnapshot，但不要求 RuntimeStatus 或 LoopStatus
发生变化。

------------------------------------------------------------------------

## 11. Runtime 事件与状态通知

### 11.1 事件分类

``` rust
enum RuntimeEvent {
    StatusChanged {
        runtime_id: RuntimeId,
        version: u64,
        snapshot: RuntimeSnapshot,
    },
    ExecutionStarted {
        execution_id: ExecutionId,
    },
    LoopStarted {
        execution_id: ExecutionId,
        loop_run_id: LoopRunId,
    },
    LoopFinished {
        execution_id: ExecutionId,
        loop_run_id: LoopRunId,
        outcome: LoopOutcomeKind,
    },
    FollowupQueued {
        execution_id: ExecutionId,
        submission_id: SubmissionId,
        sequence: u64,
    },
    FollowupStarted {
        execution_id: ExecutionId,
        submission_id: SubmissionId,
        loop_run_id: LoopRunId,
    },
    ExecutionFinished {
        execution_id: ExecutionId,
        outcome: ExecutionOutcomeKind,
    },
    Action(RuntimeActionEvent),
    RuntimeDisposed,
}
```

### 11.2 状态与事件的区别

  项目                   状态快照   事件
  ---------------------- ---------- --------------------
  表达内容               当前事实   已发生的变化
  是否允许合并           允许       视事件类型而定
  是否用于恢复当前状态   是         否
  是否要求完整历史       否         由事件通道策略决定
  顺序要求               单调版本   有序发布或明确标记

### 11.3 版本与顺序

-   RuntimeSnapshot 带单调递增 `version`。
-   每次状态迁移先更新权威快照，再发布事件。
-   事件携带
    `runtime_id`、`execution_id`、`loop_run_id`（适用时）和版本。
-   旧 Execution 的迟到事件不得覆盖当前 Execution 状态。
-   状态订阅可以只提供最新快照；需要完整迁移历史时使用有序事件流。
-   事件订阅者不能阻塞 Abort 生效或 Runtime 的必要清理。

------------------------------------------------------------------------

## 12. RuntimeCoordinator

### 12.1 设计目标

RuntimeCoordinator 是 Runtime 的核心调度者。所有会影响 Runtime
生命周期的命令与异步结果都通过它协调：

-   Submit；
-   Abort；
-   LoopCreated；
-   LoopFinished；
-   ActionChanged；
-   Shutdown。

推荐采用 Actor 风格的单一协调者，避免多个异步任务直接修改 Execution
状态和 FollowupQueue。

### 12.2 命令类型

``` rust
enum RuntimeCommand {
    Submit {
        message: UserMessage,
        reply: oneshot::Sender<Result<SubmitReceipt, RuntimeError>>,
    },
    Abort {
        execution_id: ExecutionId,
        reply: oneshot::Sender<Result<AbortReceipt, RuntimeError>>,
    },
    LoopCreated {
        execution_id: ExecutionId,
        loop_run_id: LoopRunId,
        handle: LoopHandle,
    },
    LoopFinished {
        execution_id: ExecutionId,
        loop_run_id: LoopRunId,
        outcome: LoopOutcome,
    },
    ActionChanged(ActionEvent),
    Shutdown {
        mode: ShutdownMode,
        reply: oneshot::Sender<Result<(), RuntimeError>>,
    },
}
```

Actor 只是并发协调实现方式，不是业务层额外的嵌套循环。Coordinator
不执行模型和工具，也不等待整个 Loop 运行完成；Loop
运行由独立受监督任务执行，完成后发送 `LoopFinished`。

### 12.3 事件驱动流程

``` mermaid
flowchart TD
    CMD[RuntimeCommand] --> COORD[RuntimeCoordinator]
    COORD --> VALIDATE[校验 Execution / 状态 / ID]
    VALIDATE --> TRANSITION[原子或串行状态迁移]
    TRANSITION --> ACTION[更新 Execution / Queue / Control]
    ACTION --> EFFECT[启动或取消异步任务]
    EFFECT --> RESULT[异步结果回传 Command]
    RESULT --> COORD
    TRANSITION --> PUBLISH[发布状态快照与事件]
```

重要要求：

-   Coordinator 不持有锁执行外部 await。
-   外部异步操作完成后通过消息回传。
-   每个回传消息都校验 ExecutionId 和 LoopRunId。
-   只有当前活动 LoopRun 的完成通知可以推进当前 Execution。
-   迟到或重复通知必须幂等处理。

------------------------------------------------------------------------

## 13. 核心运行流程

### 13.1 首次 Submit

``` text
Client
  |
  | submit(message)
  v
AgentRuntime
  |
  v
RuntimeCoordinator
  |
  +-- Runtime Disposed? --> Reject
  |
  +-- Active Execution exists?
  |       |
  |       +-- Yes --> Enqueue Followup --> Return Queued
  |
  +-- No
          |
          v
      Create ExecutionId
          |
          v
      Create ExecutionControl
          |
          v
      Execution: Starting
          |
          v
      LoopFactory.create()
          |
          v
      Check Abort Intent
          |
          +-- Aborting --> Do not start Loop; cleanup
          |
          v
      Attach LoopHandle
          |
          v
      Start / supervise Loop
          |
          v
      Execution: Running
```

### 13.2 Loop 正常结束与 Followup

``` text
LoopFinished(Completed / Stopped)
    |
    v
Coordinator 校验 ExecutionId + LoopRunId
    |
    v
提交当前 LoopRun 结束事实
    |
    v
Execution 是否 Aborting?
    |-- Yes --> Interrupted
    |
    v
Execution: SchedulingFollowup
    |
    v
FollowupQueue.pop_front()
    |
    +-- None --> Commit Completed
    |
    +-- Some(item)
            |
            v
        Create new LoopRunId
            |
            v
        LoopFactory.create()
            |
            v
        Start next Loop
```

### 13.3 Abort

``` text
Client
  |
  | abort(execution_id)
  v
RuntimeCoordinator
  |
  v
校验 Execution
  |
  v
尝试 Running/Starting -> Aborting
  |
  +-- 已终结 --> AlreadyFinished
  |
  v
Seal FollowupQueue
  |
  v
触发 Execution CancellationToken
  |
  v
若 LoopHandle 已挂接 --> LoopHandle.abort()
若 LoopHandle 尚未创建 --> 后续创建完成时禁止启动
  |
  v
等待 Loop 退出与必要清理
  |
  v
Commit Interrupted
```

### 13.4 Shutdown

``` text
Shutdown
  |
  v
Runtime -> Disposed / Closing
  |
  v
Reject new Submit
  |
  v
根据 ShutdownMode 处理活动 Execution
  |
  v
关闭 Followup ingress
  |
  v
等待必要清理
  |
  v
发布 RuntimeDisposed
```

实现时可以增加内部 `Closing`
标志或状态，以区分正在关闭和完全关闭；对外仍可只暴露 `Disposed` 终态。

------------------------------------------------------------------------

## 14. Rust 核心类型与接口草案

以下为架构伪代码，具体错误类型、并发原语和序列化方式可在工程实现时确定。

### 14.1 基础类型

``` rust
struct RuntimeId(Uuid);
struct ExecutionId(Uuid);
struct SubmissionId(Uuid);
struct LoopRunId(Uuid);
struct ActionId(Uuid);

struct UserMessage {
    content: String,
}

struct ExecutionReport {
    execution_id: ExecutionId,
    outcome: ExecutionOutcome,
    loop_reports: Vec<LoopReportSummary>,
    accepted_submissions: Vec<SubmissionId>,
    unprocessed_followups: Vec<SubmissionId>,
    errors: Vec<RuntimeError>,
}

enum ExecutionOutcome {
    Completed,
    Interrupted,
    Failed,
}

enum RuntimeError {
    RuntimeDisposed,
    QueueFull,
    ExecutionNotFound,
    AlreadyFinished,
    LoopCreateFailed,
    LoopStartFailed,
    CoordinatorUnavailable,
    Internal(String),
}
```

### 14.2 Runtime Facade

``` rust
struct AgentRuntimeImpl {
    runtime_id: RuntimeId,
    command_tx: mpsc::Sender<RuntimeCommand>,
    snapshot: watch::Receiver<RuntimeSnapshot>,
}

impl AgentRuntimeImpl {
    async fn submit(
        &self,
        message: UserMessage,
    ) -> Result<SubmitReceipt, RuntimeError> {
        // 发送 Submit 命令，等待 Coordinator 返回接收结果。
        todo!()
    }

    async fn abort(
        &self,
        execution_id: ExecutionId,
    ) -> Result<AbortReceipt, RuntimeError> {
        // 发送 Abort 命令；返回表示已受理，不表示已经退出。
        todo!()
    }

    fn status(&self) -> RuntimeSnapshot {
        self.snapshot.borrow().clone()
    }

    async fn wait(
        &self,
        execution_id: ExecutionId,
    ) -> Result<ExecutionReport, RuntimeError> {
        // 等待指定 Execution 的终态通知。
        todo!()
    }
}
```

### 14.3 Execution 运行对象

``` rust
struct Execution {
    id: ExecutionId,
    status: ExecutionStatus,
    current_submission: SubmissionId,
    current_loop: Option<LoopRun>,
    followups: FollowupQueue,
    control: Arc<ExecutionControl>,
    report: ExecutionReportBuilder,
}

struct LoopRun {
    id: LoopRunId,
    handle: LoopHandle,
}

struct ExecutionControl {
    id: ExecutionId,
    cancellation: CancellationToken,
    state: AtomicExecutionState,
}
```

RuntimeCoordinator 是 Execution 的主要状态写入者。ExecutionControl 提供
Abort 与终态提交所需的并发安全边界。

### 14.4 Coordinator 骨架

``` rust
async fn run_coordinator(
    mut rx: mpsc::Receiver<RuntimeCommand>,
    state: RuntimeState,
    factory: Arc<dyn LoopFactory>,
) {
    while let Some(command) = rx.recv().await {
        match command {
            RuntimeCommand::Submit { message, reply } => {
                // 校验 Runtime 状态。
                // 无活动 Execution：创建 Execution 并启动首个 Loop。
                // 有活动 Execution：入队为 Followup。
                // 返回 SubmitReceipt。
            }

            RuntimeCommand::Abort { execution_id, reply } => {
                // 通过 ExecutionControl 原子提交 Abort 意图。
                // Seal Followup ingress。
                // 触发 CancellationToken。
                // 如 LoopHandle 已存在，通知 Loop abort。
                // 返回 AbortReceipt。
            }

            RuntimeCommand::LoopCreated {
                execution_id,
                loop_run_id,
                handle,
            } => {
                // 校验 Execution 和 LoopRun。
                // 如果 Abort 已受理，不启动 Loop。
                // 否则挂接 LoopHandle 并监督运行。
            }

            RuntimeCommand::LoopFinished {
                execution_id,
                loop_run_id,
                outcome,
            } => {
                // 校验当前 LoopRun。
                // 归档 LoopOutcome。
                // 根据终态与 FollowupQueue 决定结束或创建下一个 Loop。
            }

            RuntimeCommand::ActionChanged(event) => {
                // 更新 Action 聚合快照并发布对应事件。
            }

            RuntimeCommand::Shutdown { mode, reply } => {
                // 关闭 ingress，处理活动 Execution，完成清理。
            }
        }
    }
}
```

Coordinator
处理命令时只执行短暂的状态迁移和任务派发，不应在命令循环中直接 `await`
一个完整 LoopRun。LoopRun 应由独立任务执行，并将完成结果回传。

------------------------------------------------------------------------

## 15. 错误处理与可靠性要求

### 15.1 错误分类

  错误                   处理
  ---------------------- ---------------------------------------------
  Submit 校验失败        拒绝，不创建 Execution
  Followup 队列满        拒绝该输入，返回 QueueFull
  LoopFactory 创建失败   Execution Failed
  Loop 启动失败          记录错误并清理已创建资源
  LoopOutcome Failed     Execution Failed，默认不继续 Followup
  Abort 期间清理失败     记录主中断原因和清理错误
  Followup 启动失败      Execution Failed，保留未处理输入
  Coordinator 通道关闭   返回 CoordinatorUnavailable，执行监督与清理
  Action 事件迟到        按 LoopRunId 校验，忽略或归档过期事件

### 15.2 错误归集

ExecutionReport 应保留：

-   主 Outcome；
-   主错误；
-   附加错误；
-   已完成 LoopRun 列表；
-   已接受的 Submission；
-   未执行 Followup；
-   Abort 受理事实；
-   必要清理结果。

不能因为 Abort
与业务错误同时发生就丢失真实业务错误。应分别保留中断事实和附加错误，并根据终态提交顺序确定主
Outcome。

### 15.3 幂等性

以下操作应具备幂等语义：

-   重复 Abort；
-   重复 LoopFinished 通知；
-   重复 Action 状态通知；
-   Submit 的幂等键重试；
-   Shutdown；
-   Execution 终态提交。

------------------------------------------------------------------------

## 16. Shutdown 与资源回收

### 16.1 Shutdown 顺序

1.  关闭 Submit ingress。
2.  关闭当前 Execution 的 Followup ingress。
3.  根据 ShutdownMode 决定等待当前 Loop 或 Abort。
4.  等待 LoopHandle 返回最终 LoopOutcome。
5.  回收 Action 聚合订阅和事件任务。
6.  归集未执行 Followup。
7.  发布最终 RuntimeSnapshot。
8.  发布 RuntimeDisposed。

### 16.2 资源所有权

  资源                      所有者
  ------------------------- ----------------------------------
  RuntimeCoordinator Task   AgentRuntime
  ExecutionControl          Execution
  FollowupQueue             Execution
  LoopHandle                当前 LoopRun / Execution
  Loop 内部任务             AgentLoop
  ActionService 数据        ActionService，按 LoopRunId 隔离
  ActionAggregator 订阅     AgentRuntime
  Runtime Event Publisher   AgentRuntime

Runtime Drop 不应被视为异步 Shutdown 的替代品。调用方应显式调用
`shutdown()` 并等待完成。

------------------------------------------------------------------------

## 17. 可观测性与日志字段

建议所有 Runtime 级日志与事件至少包含：

``` text
runtime_id
execution_id
submission_id
loop_run_id
event_type
execution_status
loop_status
runtime_version
followup_sequence
timestamp
```

适用时增加：

-   `action_id`
-   `abort_reason`
-   `loop_outcome`
-   `error_code`
-   `queue_depth`
-   `duration_ms`

这样可以从一条 Execution 追踪多个 LoopRun，并区分 Loop 内部 Resume 与
Runtime 外部 Followup。

------------------------------------------------------------------------

## 18. 关键测试场景

  ----------------------------------------------------------------------------
  编号                    场景                    预期结果
  ----------------------- ----------------------- ----------------------------
  T01                     Runtime 空闲时 Submit   创建 Execution 并启动首个
                                                  Loop

  T02                     Runtime 忙碌时 Submit   进入当前 Execution Followup
                                                  FIFO

  T03                     连续多个 Followup       严格按 sequence 顺序启动

  T04                     Loop 正常完成且队列为空 Execution Completed

  T05                     Loop 正常完成且队列非空 创建新 LoopRunId

  T06                     Loop 内部 Resume        Runtime 不创建新 LoopRun

  T07                     运行期间 Abort          当前 Loop 取消，Followup
                                                  不再启动

  T08                     Loop 创建前 Abort       创建完成后不得正常启动

  T09                     Loop 创建后挂接前 Abort 挂接时发现取消意图，不启动

  T10                     Abort 与 Finish         只有一个终态提交成功
                          同时发生                

  T11                     旧 LoopFinished 迟到    不影响新 LoopRun

  T12                     重复 LoopFinished       幂等处理，不重复启动
                                                  Followup

  T13                     Followup 队列溢出       明确拒绝，不丢失已接受输入

  T14                     不同 Execution 输入     Followup 不跨 Execution 污染

  T15                     Action 等待期间查询状态 LoopStatus 仍为
                                                  Running，Action 数量正确

  T16                     Action Reply            Action 聚合状态更新，不重置
                                                  Loop 生命周期

  T17                     Shutdown 与 Submit 并发 Shutdown 关闭后拒绝新 Submit

  T18                     Shutdown 时有活动 Loop  按 ShutdownMode 等待或 Abort

  T19                     LoopFactory 创建失败    Execution Failed，资源被回收

  T20                     Followup 创建失败       错误可见，未处理输入可追踪

  T21                     Abort 与 Action Reply   结果按 ActionService
                          并发                    和运行控制协议收敛

  T22                     状态事件乱序            旧 version 不覆盖新快照
  ----------------------------------------------------------------------------

------------------------------------------------------------------------

## 19. 分阶段实施建议

### 第一阶段：最小 Runtime

实现：

-   AgentRuntime Facade；
-   RuntimeCoordinator；
-   ExecutionManager；
-   LoopFactory；
-   LoopHandle；
-   Submit / Abort / Status / Wait；
-   Runtime 与 Loop 的单活动运行模型；
-   基础状态机和终态提交。

暂不实现 Followup 的复杂策略，先验证 Loop 创建、挂接、取消和结束流程。

### 第二阶段：Followup

实现：

-   FollowupQueue；
-   FIFO；
-   ExecutionId 隔离；
-   队列容量；
-   Loop 完成后的新 LoopRun 创建；
-   Abort 后不继续 Followup；
-   队列 Seal 与终态提交的一致性。

### 第三阶段：Action 聚合与事件

实现：

-   ActionAggregator；
-   Action 生命周期事件；
-   RuntimeSnapshot 聚合；
-   状态版本；
-   事件有序发布；
-   运行级日志和追踪字段。

### 第四阶段：关闭、错误和可靠性

实现：

-   Graceful / AbortActive Shutdown；
-   Submit 幂等；
-   迟到事件与重复事件处理；
-   队列溢出；
-   创建失败与清理失败；
-   完整并发时序测试。

------------------------------------------------------------------------

## 20. 最终架构决策

本设计建议固定以下架构约束：

1.  AgentRuntime 是 AgentLoop 的上层运行管理与协调层。
2.  Runtime 不参与 Loop 内部 Turn、Phase、Steer 和 Resume。
3.  一个 Runtime 实例默认同一时刻只运行一个 Execution 和一个 LoopRun。
4.  一个 Execution 可以包含多个串行 LoopRun；每个 LoopRun 使用独立
    LoopRunId。
5.  Loop 内部 Resume 保持同一个 LoopRunId；外部 Followup 创建新的
    LoopRunId。
6.  RuntimeId、ExecutionId、SubmissionId 和 LoopRunId 语义必须分离。
7.  Runtime 忙碌时的普通 Submit 默认排入当前 Execution 的
    FollowupQueue，不隐式变成 Steer。
8.  Followup 按 ExecutionId 隔离，按 FIFO 消费。
9.  Abort 先在 Runtime 层记录运行级中断意图，再通知 Loop 协作取消。
10. Abort、LoopFinished、Followup
    入队和终态提交必须有明确的并发协调边界。
11. Action 等待是运行事实，不是 Loop 或 Runtime 的互斥生命周期状态。
12. LoopStatus 在等待用户反馈期间保持 Running；Runtime 只聚合 Action
    状态。
13. 状态快照是权威事实，事件是通知；所有状态迁移带单调版本。
14. Runtime 负责等待 Loop 退出和任务链收尾，不通过 Drop 整个 Future
    实现取消。
15. 本版本不支持跨进程恢复；ActionService 和 Runtime
    运行状态均按当前进程生命周期管理。

**最终职责边界：**

``` text
AgentRuntime
    ├── 接收外部 Submit
    ├── 管理 Execution
    ├── 管理 Abort / Wait / Shutdown
    ├── 创建与监督 LoopRun
    ├── 管理 Followup FIFO
    ├── 聚合 Action 状态
    └── 发布 Runtime 状态与事件

AgentLoop
    ├── 管理 Loop 生命周期
    ├── 管理 Turn Loop
    ├── 管理 Phase Pipeline
    ├── 管理 Steer
    ├── 管理 Loop Resume
    ├── 管理工具执行阶段
    └── 产生 LoopOutcome
```

Runtime 与 Loop 通过明确的创建、控制、结果和事件接口协作。Runtime
管理任务链，Loop 管理单次执行；两者保持独立状态机和清晰的生命周期边界。
