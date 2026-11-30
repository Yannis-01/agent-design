# Steering & Followup 模块设计 V1.1

> **层级：** AgentRuntime\
> **语言：** Rust 风格接口与伪代码\
> **状态：** 设计评审基线\
> **版本：** V1.1

## 1. 设计目标

Steering & Followup 是 AgentRuntime 层的输入管理与运行衔接模块，负责管理
Agent 运行期间收到的干预消息，以及当前 LoopRun
结束后需要继续执行的后续输入。

模块包含两种输入处理机制：

-   **Steering**：面向当前 LoopRun。消息在 AgentLoop 的 LLM Before
    Waterfall 阶段被领取，并注入当前模型请求上下文。
-   **Followup**：面向后续 LoopRun。消息在当前运行结束后，由
    AgentRuntime 用于创建新的 LoopRun。

两者使用独立队列，但允许在明确的生命周期边界进行转换。

### 1.1 已确认的设计决策

  设计事项                确定方案
  ----------------------- -----------------------------------------
  Steering 目标           当前有效 LoopRun
  Steering 注入位置       AgentLoop 的 LLM Before Waterfall
  Steering 注入方式       修改 LoopContext 中当前模型请求上下文
  Steering 消费时机       每次 LLM 请求之前
  Steering 消费确认       Model Request 明确提交后 Ack
  Run 结束剩余 Steering   全部确定未交付的消息合并为一条 Followup
  Followup → Steering     仅允许显式调用转换接口，不自动转换
  两个队列                独立队列，共用输入数据模型
  队列迁移                InputMigrationCoordinator
  Followup 执行           AgentRuntime 创建新的 LoopRun
  默认运行模式            同一 AgentRuntime 串行执行 LoopRun
  跨进程恢复              V1.1 不要求

### 1.2 模块职责边界

本模块负责：

1.  接收和管理 Steering。
2.  接收和管理 Followup。
3.  通过 LLM Before Waterfall 将 Steering 注入当前 LoopContext。
4.  管理 Steering 与 Followup 之间的显式转换。
5.  当前 Run 结束时迁移剩余、确定未交付的 Steering。
6.  协调 Followup 与下一次 LoopRun 的启动。

本模块不负责：

-   执行 LLM 请求。
-   执行 Tool。
-   判断 LLM 是否应该调用 Tool。
-   修改 LoopEngine 的 Phase 执行顺序。
-   决定当前 Turn 是否继续。
-   实现 Loop 内部的 Resume 策略。
-   实现 Session 的内部持久化。

------------------------------------------------------------------------

## 2. 核心概念

### 2.1 Steering

Steering 是针对当前 LoopRun 的干预输入。

例如，当前 LoopRun 正在分析一个 Rust 项目，用户中途发送：

> 优先分析 Rust 模块，重点关注异步并发。

Runtime 将消息放入当前 Run 的 SteeringQueue。

AgentLoop 执行 LLM Before Waterfall 时，SteeringInjector
领取消息，并将其追加到 LoopContext 当前模型请求上下文中。

LLM 根据更新后的上下文决定下一步行为，包括是否调用 Tool。

Steering 不直接调用模型，也不直接调用 Tool。

### 2.2 Followup

Followup 是当前 LoopRun 结束后需要继续执行的后续输入。

例如，当前 LoopRun 执行期间，用户发送：

> 再分析一下项目的性能瓶颈。

Runtime 将其放入 FollowupQueue。

当前 Run 结束后，Runtime 创建新的 RunId，初始化新的 LoopContext，并将
Followup 作为新 Run 的初始输入提交。

### 2.3 两种输入的关系

  -----------------------------------------------------------------------
  维度                    Steering                Followup
  ----------------------- ----------------------- -----------------------
  目标                    当前 Run                后续 Run

  主要消费方              AgentLoop               AgentRuntime

  消费位置                LLM Before Waterfall    新 Run 初始化

  上下文                  修改当前 LoopContext    作为新 Run 的初始输入
                          的模型请求上下文        

  RunId                   沿用当前 RunId          创建新 RunId

  队列                    SteeringQueue           FollowupQueue
  -----------------------------------------------------------------------

两种转换规则：

-   **Steering → Followup**：当前 Run 结束时自动处理全部确定未交付的
    Steering，合并为一条 Followup。
-   **Followup → Steering**：仅通过显式转换接口执行，不自动转换。

------------------------------------------------------------------------

## 3. 整体架构

``` text
AgentRuntime
    |
    +-------------------------------+
    |                               |
    v                               v
SteeringService                FollowupService
    |                               |
    v                               v
SteeringQueue                  FollowupQueue
    |                               |
    v                               |
SteeringInjector                    |
    |                               |
    v                               |
LLM Before Waterfall                |
    |                               |
    v                               |
Modify LoopContext                  |
    |                               |
    v                               |
Model Request                       |
                                    |
             +----------------------+
             |
             v
     InputMigrationCoordinator
             |
             +---- Steering → Followup
             |
             +---- Followup → Steering
             |
             v
      RuntimeRunCoordinator
             |
             v
          Loop End
             |
             v
       Create New LoopRun
```

### 3.1 模块职责

  模块                        职责
  --------------------------- ----------------------------------------------
  SteeringService             对外提供 Steering 接口，路由到目标 Run
  SteeringQueue               保存当前 Run 的 Steering，提供领取与结算能力
  SteeringInjector            在 LLM Before Waterfall 注入消息
  FollowupService             对外提供 Followup 接口
  FollowupQueue               保存待执行的后续输入
  InputMigrationCoordinator   管理两种输入之间的转换
  RuntimeRunCoordinator       管理 Run 生命周期和后续调度

### 3.2 依赖关系

-   AgentRuntime 负责组合各组件。
-   SteeringService 和 FollowupService 不直接依赖 LoopEngine。
-   SteeringInjector 通过 Loop 已有的 Waterfall 扩展协议接入。
-   InputMigrationCoordinator 负责两个队列之间的迁移，不直接调用模型或
    Tool。
-   RuntimeRunCoordinator 负责协调 LoopRun 的结束和下一次运行的创建。
-   LoopEngine 不负责 Followup 队列，也不负责创建下一次 Run。

------------------------------------------------------------------------

## 4. 统一输入数据模型

为了支持两种输入之间的转换，抽象统一的 RuntimeInput。

``` rust
struct RuntimeInput {
    id: InputId,
    sequence: u64,
    content: String,
    source: InputSource,
    route: InputRoute,
    lineage: Vec<InputId>,
}

enum InputSource {
    User,
    Runtime,
    Extension,
}

enum InputRoute {
    Steering {
        run_id: RunId,
    },
    Followup,
}
```

字段说明：

  字段       含义
  ---------- ---------------------------------
  id         输入唯一标识
  sequence   当前队列或目标 Run 内的排序序号
  content    输入内容
  source     输入来源
  route      当前输入路由
  lineage    输入转换来源，用于追踪

两个队列保存相同的数据模型：

``` rust
struct SteeringQueue {
    run_id: RunId,
    messages: VecDeque<RuntimeInput>,
}

struct FollowupQueue {
    messages: VecDeque<RuntimeInput>,
}
```

SteeringQueue 必须按 RunId 隔离。FollowupQueue 属于
AgentRuntime，不属于任何单独的 LoopRun。

### 4.1 Steering 消息状态

``` rust
enum SteeringState {
    Queued,
    Leased {
        claim_id: ClaimId,
        turn_id: TurnId,
    },
    Delivered {
        turn_id: TurnId,
    },
    InDoubt {
        turn_id: TurnId,
    },
    Migrated {
        followup_id: InputId,
    },
}
```

状态语义：

-   `Queued`：等待模型请求消费。
-   `Leased`：已经被某个 Turn 领取，但尚未确认交付。
-   `Delivered`：模型请求已经明确提交，消息已交付。
-   `InDoubt`：请求提交结果未知，无法确定模型是否收到消息。
-   `Migrated`：已迁移到 Followup。

Followup 使用独立的队列生命周期状态，例如 Pending、Scheduled、Consumed。

------------------------------------------------------------------------

## 5. Steering 设计

### 5.1 对外接口

``` rust
impl AgentRuntime {
    async fn steer(
        &self,
        message: String,
    ) -> Result<SteerReceipt, RuntimeError>;
}
```

Runtime 自动获取当前有效 RunId。

同时提供严格指定目标的接口：

``` rust
async fn steer_for(
    &self,
    run_id: RunId,
    message: String,
) -> Result<SteerReceipt, RuntimeError>;
```

这样可以防止调用方持有旧 RunId，却意外将消息发送到新 Run。

### 5.2 Steering 执行流程

``` text
User
 |
 v
AgentRuntime.steer(message)
 |
 v
获取当前 RunId
 |
 v
检查 Run 是否允许接收 Steering
 |
 v
SteeringQueue.enqueue()
 |
 v
AgentLoop
 |
 v
Context Assembly
 |
 v
LLM Before Waterfall
 |
 v
SteeringInjector
 |
 v
SteeringQueue.claim(run_id, turn_id)
 |
 v
修改 LoopContext
 |
 v
Before Event
 |
 v
Model Request
 |
 v
提交模型请求
 |
 v
Finalize
 |
 v
Ack / Nack / InDoubt
```

### 5.3 LLM Before Waterfall 注入

这是 Steering 最重要的集成点。

SteeringInjector 实现 AgentLoop 的 Waterfall Hook 接口。它不修改
LoopEngine 的 Phase 顺序，也不直接调用模型服务。

执行逻辑：

1.  获取当前 LoopRun 的 RunId 和 TurnId。
2.  从对应 SteeringQueue 领取消息。
3.  按 sequence 排序。
4.  将消息转换为模型可识别的用户消息。
5.  追加到 LoopContext 当前模型请求上下文。
6.  记录本轮领取的 Lease。
7.  继续执行原有 Model Request 流程。

Rust 风格伪代码：

``` rust
struct SteeringInjector {
    queue: Arc<SteeringQueue>,
}

impl WaterfallHook for SteeringInjector {
    async fn apply(
        &self,
        ctx: &mut LoopContext,
        meta: &PhaseMeta,
    ) -> Result<(), LoopError> {
        let run_id = meta.run_id;
        let turn_id = meta.turn_id;

        let lease = self.queue
            .claim(run_id, turn_id)
            .await?;

        let Some(lease) = lease else {
            return Ok(());
        };

        for message in &lease.messages {
            ctx.append_model_message(
                ModelMessage {
                    role: MessageRole::User,
                    content: message.content.clone(),
                    source: MessageSource::Steering,
                }
            );
        }

        ctx.record_steer_lease(lease);

        Ok(())
    }
}
```

### 5.4 LoopContext 修改规则

明确区分：

-   当前 Turn 的模型请求上下文。
-   当前 Run 的业务运行数据。
-   已交付的 Steering 记录。

SteeringInjector 修改的是当前 Turn 的模型请求上下文。

示例：原有上下文：

``` text
User:
帮我分析这个项目。

Assistant:
我先分析项目结构。
```

新增 Steering：

``` text
优先分析 Rust 模块，重点关注异步并发。
```

注入后：

``` text
User:
帮我分析这个项目。

Assistant:
我先分析项目结构。

User:
优先分析 Rust 模块，重点关注异步并发。
```

建议使用 `MessageSource::Steering` 标记来源，便于后续追踪和 Session
历史同步。

规则：

-   Steering 作为模型可见的用户输入追加，不覆盖原始用户消息。
-   不直接提升为 System Prompt。
-   不覆盖原有 System Prompt。
-   不直接调用 Model Service。
-   不直接调用 Tool。
-   不在每次上下文装配时重复追加已经交付的 Steering。
-   成功提交的 Steering
    必须通过现有会话历史管理契约纳入后续上下文，避免重复追加或后续丢失。
-   Steering 模块不直接承担 Session 持久化。

### 5.5 Steering 交付确认

领取不代表消费成功。

``` rust
enum SubmissionState {
    Submitted,
    NotSubmitted,
    InDoubt,
}
```

  模型请求结果   操作
  -------------- ------------------------------
  明确已提交     Ack
  明确未提交     Nack，消息重新进入待消费队列
  提交结果未知   InDoubt，不盲目重放

模型请求已提交，即使后续流式响应失败，也视为 Steering
已交付，不能因为模型响应失败就重新注入相同消息。

如果 Token Budget 校验失败，消息不能静默删除。应归还
Lease，并明确记录请求未提交。

------------------------------------------------------------------------

## 6. Followup 设计

### 6.1 对外接口

``` rust
impl AgentRuntime {
    async fn followup(
        &self,
        input: String,
    ) -> Result<FollowupReceipt, RuntimeError>;
}
```

Followup 的职责是保存下一次运行的输入。

-   如果当前 Run 正在运行，进入 FollowupQueue 等待。
-   如果当前没有活动 Run，交给 Runtime 调度器启动新 Run。

### 6.2 Followup 执行流程

``` text
Runtime.followup(input)
        |
        v
FollowupQueue.enqueue()
        |
        v
当前 LoopRun 结束？
        |
    +---+---+
    |       |
   否       是
    |       |
    v       v
 等待    取出 Followup
            |
            v
       创建新 RunId
            |
            v
       初始化新 LoopContext
            |
            v
       AgentLoop.submit()
```

### 6.3 Followup FIFO 规则

FollowupQueue 默认 FIFO。

已有 Followup 不因 Steering 迁移而被覆盖或合并。

Steering 自动迁移产生的 Followup 追加到现有队列尾部。

例如：

``` text
原 FollowupQueue:

F1: 原本的后续任务
F2: 用户追加的后续任务

Run A 结束，产生 Steering 合并消息 S1：

最终 FollowupQueue:

F1
F2
S1
```

------------------------------------------------------------------------

## 7. Steering → Followup 自动迁移

这是 V1.1 的核心能力。

### 7.1 迁移规则

当前 LoopRun 进入最终关闭流程时：

1.  RuntimeRunCoordinator 将 Run 标记为 Finishing。
2.  关闭当前 Run 的 Steering 接收入口。
3.  等待 Loop 完成必要收尾。
4.  结算所有未完成 Lease。
5.  取出全部确定未交付的 Steering。
6.  按 sequence 排序。
7.  将全部消息合并为一条 Followup。
8.  追加到 FollowupQueue 尾部。
9.  记录迁移关系。
10. 完成当前 Run 的关闭。

这里的"全部未消费"在交付语义上定义为：**所有能够确定尚未交付给模型的消息。**

### 7.2 消息迁移资格

  Steering 状态        是否迁移       处理方式
  -------------------- -------------- ------------------------------
  Queued               是             直接迁移
  Leased，明确未提交   是             先 Nack，再迁移
  Delivered / Ack      否             已交付给模型
  InDoubt              暂不自动迁移   保留不确定记录，避免重复注入
  已 Migrated          否             防止重复迁移

InDoubt
必须单独处理：因为无法确定模型是否已经收到消息，不能把它当成确定未消费消息再次发送，否则可能造成重复执行。需要通过请求事实或后续人工处理解决，不能静默丢弃。

### 7.3 合并策略

V1.1 确定采用：

**全部确定未交付的 Steering 合并为一条 Followup。**

合并采用确定性拼接，不调用 LLM 总结，不改变原始指令内容。

示例：

原始消息：

``` text
S1: 优先分析 Rust 模块。
S2: 重点关注异步并发。
S3: 最后给出架构改进建议。
```

合并结果：

``` text
上一轮运行中收到但尚未处理的补充要求：

以下要求均来自上一轮运行期间的用户输入，
请在本轮任务中一并考虑。

[1]
优先分析 Rust 模块。

[2]
重点关注异步并发。

[3]
最后给出架构改进建议。
```

合并规则：

-   按 sequence 升序排列。
-   保留原始内容。
-   不删除重复消息。
-   不进行语义总结。
-   记录所有原始 InputId。
-   生成新的 Followup InputId。
-   新 Followup 追加到 FollowupQueue 尾部。

### 7.4 迁移数据结构

``` rust
struct MigrationRecord {
    migration_id: MigrationId,
    source_run_id: RunId,
    source_message_ids: Vec<InputId>,
    target_followup_id: InputId,
    status: MigrationStatus,
}

enum MigrationStatus {
    Completed,
    Failed,
}
```

迁移必须幂等。同一个 Run 的自动迁移不能重复生成多条相同 Followup。

### 7.5 迁移时序

``` text
LoopRun A
    |
    v
RuntimeRunCoordinator
    |
    v
标记 Finishing
    |
    v
关闭 Steering Ingress
    |
    v
等待 Loop 必要收尾
    |
    v
结算未完成 Lease
    |
    v
Drain SteeringQueue
    |
    v
筛选确定未交付消息
    |
    v
按 sequence 排序
    |
    v
Merger 合并为一条消息
    |
    v
写入 FollowupQueue
    |
    v
记录 MigrationRecord
    |
    v
LoopRun A Closed
    |
    v
Followup Scheduler
    |
    v
LoopRun B
```

------------------------------------------------------------------------

## 8. Followup → Steering 显式转换

V1.1 支持反向转换，但不自动执行。

只有调用方明确要求时，才将 Followup 转换为当前 Run 的 Steering。

### 8.1 转换接口

``` rust
async fn promote_followup_to_steering(
    &self,
    followup_id: FollowupId,
    target_run_id: RunId,
) -> Result<SteerReceipt, RuntimeError>;
```

### 8.2 转换条件

1.  Followup 尚未被调度消费。
2.  目标 Run 存在。
3.  目标 Run 仍处于 Running。
4.  目标 Run 的 Steering Ingress 仍然开放。
5.  两个队列的迁移操作可以原子完成。

### 8.3 转换流程

``` text
promote_followup_to_steering()
          |
          v
查找 Followup
          |
          v
校验 Followup 状态
          |
          v
校验目标 Run
          |
          v
原子移出 FollowupQueue
          |
          v
分配目标 Run 的 Steering sequence
          |
          v
写入 SteeringQueue
          |
          v
返回 SteerReceipt
```

如果目标 Run 已结束，转换失败，原 Followup 保留。

转换不打断当前 LLM 请求，仍然在下一次 LLM Before Waterfall 注入。

必须保证转换原子性：成功后消息只存在于 SteeringQueue；失败时消息仍保留在
FollowupQueue，不允许两边同时可消费。

------------------------------------------------------------------------

## 9. InputMigrationCoordinator

两个队列之间的转换统一由 InputMigrationCoordinator 负责。

不建议让 SteeringService 和 FollowupService 互相调用。

``` rust
struct InputMigrationCoordinator {
    steering: Arc<SteeringService>,
    followup: Arc<FollowupService>,
    merger: Arc<SteeringMerger>,
}

impl InputMigrationCoordinator {
    // 当前 Run 结束时自动迁移剩余 Steering。
    async fn migrate_remaining_steering(
        &self,
        run_id: RunId,
    ) -> Result<MigrationReport, MigrationError>;

    // 显式将 Followup 转换为当前 Run 的 Steering。
    async fn promote_followup_to_steering(
        &self,
        followup_id: FollowupId,
        target_run_id: RunId,
    ) -> Result<SteerReceipt, MigrationError>;
}
```

### 9.1 SteeringMerger

``` rust
struct SteeringMerger;

impl SteeringMerger {
    fn merge(
        &self,
        messages: Vec<RuntimeInput>,
    ) -> Result<RuntimeInput, MigrationError> {
        // 按 sequence 排序
        // 保留原始消息内容
        // 拼接成一条 Followup
        // 记录 lineage
        // 生成新的 InputId
    }
}
```

Merger 不调用 LLM，也不执行语义总结。

### 9.2 原子性要求

V1 使用内存队列时，迁移操作由 RuntimeRunCoordinator 的统一同步边界协调。

必须保证：

-   同一消息不能同时存在于两个可消费队列。
-   消息不能在迁移过程中丢失。
-   同一个 Run 的迁移只能成功一次。
-   Followup 入队与 Steering 迁移状态更新必须作为一个逻辑原子操作。
-   迁移失败时保留可恢复的源消息。
-   已迁移消息不能再次被领取或迁移。

未来引入持久化队列时，需要通过事务或 Outbox 等方式保证相同语义。

------------------------------------------------------------------------

## 10. RuntimeRunCoordinator

RuntimeRunCoordinator 是 AgentRuntime 的运行生命周期协调者。

### 10.1 主要职责

1.  管理当前 RunId。
2.  控制 Steering Ingress 的开放和关闭。
3.  协调当前 Run 的结束。
4.  调用 InputMigrationCoordinator。
5.  检查 FollowupQueue。
6.  创建下一次 LoopRun。
7.  保证 Followup 按 FIFO 顺序调度。

### 10.2 Runtime 状态

``` rust
enum RuntimeRunState {
    Idle,
    Running {
        run_id: RunId,
    },
    Finishing {
        run_id: RunId,
    },
    Closed {
        run_id: RunId,
    },
}
```

这里是 Runtime 的运行管理状态，不新增 LoopStatus。

### 10.3 Steering 接收规则

  Runtime 状态   Steering   Followup
  -------------- ---------- --------------------
  Idle           拒绝       接收并可启动新 Run
  Running        接收       接收并排队
  Finishing      拒绝       接收并排队
  Closed         拒绝       接收并调度

### 10.4 Run 结束与消息入队竞争

必须解决：

``` text
Thread A                 Thread B

steer(message)           Loop End
    |                       |
检查 Run 状态               |
    |                       |
    +------ 竞争 ------------+
```

Steering 入队和 Run Finishing 必须使用同一个 Run 级同步边界。

最终只允许两种结果：

-   Steering 先入队：属于当前 Run，后续由模型消费或迁移到 Followup。
-   Finishing 先提交：Steering 被拒绝，不得进入已关闭的 Run。

Followup 有自己的队列，不受当前 Run 的 Steering 入口关闭影响。

### 10.5 Followup 调度规则

V1.1 默认同一个 AgentRuntime 串行执行 LoopRun：

1.  当前 Run 完成必要收尾。
2.  Runtime 完成 Steering → Followup 迁移。
3.  当前 Run 进入 Closed。
4.  Runtime 从 FollowupQueue 取队首输入。
5.  创建新的 RunId 和 LoopContext。
6.  通过统一启动流程执行新 Run。
7.  新 Run 结束后继续检查 FollowupQueue。

如果 FollowupQueue 为空，Runtime 进入 Idle。

------------------------------------------------------------------------

## 11. AgentRuntime 对外接口

``` rust
struct AgentRuntime {
    steering: Arc<SteeringService>,
    followup: Arc<FollowupService>,
    migration: Arc<InputMigrationCoordinator>,
    coordinator: Arc<RuntimeRunCoordinator>,
}

impl AgentRuntime {
    // 创建新的 LoopRun
    async fn submit(
        &self,
        input: String,
    ) -> Result<RunId, RuntimeError>;

    // 干预当前 LoopRun
    async fn steer(
        &self,
        message: String,
    ) -> Result<SteerReceipt, RuntimeError>;

    // 为后续 LoopRun 添加输入
    async fn followup(
        &self,
        input: String,
    ) -> Result<FollowupReceipt, RuntimeError>;

    // 显式将 Followup 转换为当前 Run 的 Steering
    async fn promote_followup_to_steering(
        &self,
        followup_id: FollowupId,
        target_run_id: RunId,
    ) -> Result<SteerReceipt, RuntimeError>;

    // 中断当前 LoopRun
    async fn abort(
        &self,
    ) -> Result<AbortResult, RuntimeError>;
}
```

Runtime 统一管理输入入口，底层 Service 不直接暴露给业务调用方。

### 11.1 接口语义

  -----------------------------------------------------------------------
  方法                                语义
  ----------------------------------- -----------------------------------
  `submit()`                          创建并启动一次新的 LoopRun

  `steer()`                           向当前有效 LoopRun 注入干预输入

  `followup()`                        将输入安排到后续 LoopRun

  `promote_followup_to_steering()`    显式将待执行 Followup 转为当前 Run
                                      的 Steering

  `abort()`                           中断当前 LoopRun
  -----------------------------------------------------------------------

`steer()` 成功返回表示消息已被当前 Run 的 Steering Ingress
接收，不代表模型已经消费。

`followup()` 成功返回表示消息已进入 Followup 管理流程，不代表下一次 Run
已经启动。

------------------------------------------------------------------------

## 12. 工程目录

``` text
agent-runtime/
│
├── runtime/
│   ├── mod.rs
│   ├── runtime.rs
│   ├── runtime_handle.rs
│   └── run_coordinator.rs
│
├── steering_followup/
│   ├── mod.rs
│   │
│   ├── input/
│   │   ├── mod.rs
│   │   ├── message.rs
│   │   ├── source.rs
│   │   └── route.rs
│   │
│   ├── steering/
│   │   ├── mod.rs
│   │   ├── service.rs
│   │   ├── queue.rs
│   │   ├── lease.rs
│   │   └── injector.rs
│   │
│   ├── followup/
│   │   ├── mod.rs
│   │   ├── service.rs
│   │   └── queue.rs
│   │
│   └── migration/
│       ├── mod.rs
│       ├── coordinator.rs
│       ├── merger.rs
│       └── record.rs
│
└── loop_engine/
    ├── engine.rs
    ├── context.rs
    ├── control.rs
    └── phase/
        ├── executor.rs
        └── model_request.rs
```

------------------------------------------------------------------------

## 13. 架构验收标准

### 13.1 Steering

-   [ ] Steering 只针对当前有效 Run。
-   [ ] 不同 Run 的 Steering 相互隔离。
-   [ ] Steering 在 LLM Before Waterfall 注入。
-   [ ] 正确修改 LoopContext 当前模型请求上下文。
-   [ ] 不覆盖原始 System Prompt 和用户输入。
-   [ ] LLM 自主决定后续 ToolCall。
-   [ ] Model Request 明确提交后 Ack。
-   [ ] 未提交时 Nack。
-   [ ] 提交结果不确定时保留 InDoubt。
-   [ ] 已提交的 Steering 不会重复注入。

### 13.2 Steering → Followup

-   [ ] Run 结束时自动关闭 Steering Ingress。
-   [ ] 未完成 Lease 得到明确处理。
-   [ ] 所有确定未交付消息都被取出。
-   [ ] 多条消息按 sequence 排序。
-   [ ] 全部消息合并为一条 Followup。
-   [ ] 原始消息内容完整保留。
-   [ ] 原始 InputId 记录在 lineage。
-   [ ] 已 Ack 消息不会再次迁移。
-   [ ] InDoubt 消息不会被盲目重放。
-   [ ] 同一个 Run 的迁移操作幂等。

### 13.3 Followup → Steering

-   [ ] 必须显式调用转换接口。
-   [ ] 不存在自动转换行为。
-   [ ] 目标 Run 必须有效。
-   [ ] 已调度的 Followup 不允许转换。
-   [ ] 转换必须原子完成。
-   [ ] 转换后只存在于 SteeringQueue。
-   [ ] 等待下一次 LLM Before Waterfall 注入。

### 13.4 Followup 调度

-   [ ] FollowupQueue 按 FIFO 执行。
-   [ ] 当前 Run 结束后才启动下一 Run。
-   [ ] 新 Run 创建新的 RunId。
-   [ ] 新 Run 使用新的 LoopContext。
-   [ ] 不改变原有 Followup 的执行顺序。
-   [ ] Abort 不隐式清除 Followup。

### 13.5 关键并发测试

-   [ ] Steering 入队与 Run Finishing 并发时，不丢失已接受的消息。
-   [ ] 同一 Steering Lease 不会被两个 Turn 重复领取。
-   [ ] 模型提交成功与 Finalize
    结算之间发生取消时，仍能保留正确交付事实。
-   [ ] Steering 迁移与 Followup 入队并发时，Followup FIFO 顺序正确。
-   [ ] Followup 显式转 Steering 与 Followup Scheduler
    并发时，只有一个操作能够成功取得该消息。
-   [ ] 同一 Run 的迁移被重复触发时，不生成重复 Followup。
-   [ ] 迁移失败时，源消息仍然可恢复。

------------------------------------------------------------------------

## 14. 最终架构结论

Steering & Followup 的核心不是简单的两个消息队列，而是 AgentRuntime
的运行期间输入管理与跨运行输入衔接机制。

最终职责关系：

  组件                        核心职责
  --------------------------- -----------------------------------
  SteeringService             当前 Run 的干预消息接收
  SteeringQueue               当前 Run 的消息管理
  SteeringInjector            修改 LoopContext 模型请求上下文
  FollowupService             后续运行输入接收
  FollowupQueue               后续运行输入管理
  InputMigrationCoordinator   两种输入的转换
  RuntimeRunCoordinator       Run 生命周期与后续调度
  AgentLoop                   消费 Steering，执行模型与工具流程

V1.1 确立两条核心规则：

1.  **当前 LoopRun 结束时，全部确定未交付的 Steering 按 sequence
    排序，合并成一条 Followup，追加到 FollowupQueue。**
2.  **Followup 转换为 Steering 只能通过显式接口完成，不引入自动转换。**

这样既保留 Steering 的当前运行干预能力，也保证当前 Run
结束后尚未处理的输入能够延续到下一次运行，同时不需要把 Followup
调度逻辑侵入 AgentLoop。

------------------------------------------------------------------------

## 15. V1.1 实现范围与暂不处理事项

V1.1 优先实现：

-   内存 SteeringQueue 和 FollowupQueue。
-   Run 级 Steering 隔离。
-   LLM Before Waterfall 注入。
-   Steering Lease 与提交状态结算。
-   Run End 时剩余 Steering 合并迁移。
-   Followup FIFO 调度。
-   显式 Followup → Steering 转换。
-   迁移幂等与并发边界测试。

暂不实现：

-   自动 Followup → Steering。
-   Steering 优先级与复杂调度。
-   LLM 自动总结 Steering。
-   自动触发 Loop Resume。
-   跨进程队列恢复。
-   分布式事务与多 Runtime 协调。
-   同一个 Runtime 内多个 LoopRun 并发执行。

后续扩展必须保持本版确定的职责边界，不应为了增加输入策略而让 Steering &
Followup 直接承担 LoopEngine 的执行调度职责。
