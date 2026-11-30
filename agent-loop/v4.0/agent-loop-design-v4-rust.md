# Agent Loop 核心架构设计 V4.0

> Rust · 架构设计基线 · 已完成文档级一致性审查，待工程实现与测试

## 1. 目标与范围

Agent Loop 是一个独立、可复用的异步执行引擎。LoopEngine 负责调度，PhaseHandler 负责阶段业务，LoopContext 保存运行数据。本文仅定义 Loop 的执行协议、扩展点、运行控制与外部服务接口边界，不设计完整 AgentRuntime。

确定的设计：四个普通阶段与一个强制 Finalize 阶段；每个阶段前后均提供 Waterfall 和 Event；每阶段结束后检查停止；模型请求前仅拉取一次 Steer；工具支持有界并发；统一 Turn 结算；三个 Loop 生命周期状态；Rust 风格接口。

明确不在范围内：LoopContext 具体字段、Session 内部持久化、用户反馈服务实现、AgentRuntime 对外状态聚合、具体模型协议、工具权限策略以及跨进程恢复。

## 2. 整体架构与依赖

### 2.1 整体架构分层

```mermaid
flowchart TD
    HOST[AgentRuntime / Host · 组合根] --> LOOP[Agent Loop]
    subgraph CORE[Loop Core]
        LOOP --> ENGINE[LoopEngine]
        ENGINE --> CTX[LoopContext]
        ENGINE --> CTRL[LoopControl]
        ENGINE --> EXEC[PhaseExecutor]
        ENGINE --> STEER[SteerQueue]
        ENGINE --> POLICY[ContinuationPolicy\nShould Continue?]
        EXEC --> HOOKS[Waterfall / Lifecycle Event]
        EXEC --> HANDLERS[PhaseHandler 抽象]
    end
    HANDLERS --> CA[Context Assembly Handler]
    HANDLERS --> MR[Model Request Handler]
    HANDLERS --> RP[Response Parsing Handler]
    HANDLERS --> TE[Tool Execution Handler]
    HANDLERS --> FIN[Finalize Handler]
    CA --> SESSION[Session Service]
    MR --> MODEL[Model Service]
    RP --> PARSER[Response Parser]
    TE --> TOOLS[Tool Executor]
    FIN --> CTX
    HOST --> HANDLE[LoopHandle]
    HANDLE --> CTRL
```

LoopEngine 只依赖 Handler 抽象和 Loop 内部组件；具体业务服务由对应 Handler 使用。AgentRuntime / Host 作为组合根负责创建服务、装配 Handler 和持有 LoopHandle。

### 2.2 Turn 执行架构示意

**图 2 · 一个 Turn 的完整执行路径**。图中区分普通 Phase 的统一扩展协议、各 Phase 的业务动作、模型请求前的 Pull Steer、每阶段停止检查，以及 Turn 末尾的强制 Finalize、LoopEngine 的 Can Continue 硬门禁和 ContinuationPolicy 的 Should Continue 策略决策。

```mermaid
flowchart TD
    LS[Loop Start / begin_run] --> TS[Turn Start / 建立 turn_id 与结算义务]
    TS --> CA[01 Context Assembly\nBefore Hooks → Control Check → Handler → After Hooks]
    CA --> SC1{Stop / Error?}
    SC1 -->|是| FIN[05 Finalize · Mandatory]
    SC1 -->|否| PS[Pull Steer\n领取消息 / 合并输入 / Stop Check]
    PS --> SC2{Stop / Error?}
    SC2 -->|是| FIN
    SC2 -->|否| MR[02 Model Request\n预算预检 / 构建请求 / 提交模型 / 记录响应事实]
    MR --> SC3{Stop / Error?}
    SC3 -->|是| FIN
    SC3 -->|否| RP[03 Response Parsing\n解析文本 / ToolCall / StopReason / Usage]
    RP --> SC4{Stop / Error?}
    SC4 -->|是| FIN
    SC4 -->|否| TE[04 Tool Execution\n校验 / 有界并发 / 等待批次 / 按原序归集]
    TE --> SC5{Stop / Error?}
    SC5 -->|是| FIN
    SC5 -->|否| FIN
    TS -->|初始化失败| FIN
    FIN --> MERGE[归并已知结果与请求事实]
    MERGE --> ACCOUNT[累计用量与运行统计]
    ACCOUNT --> LIMIT[运行限制检查 / 记录 TurnOutcome]
    LIMIT --> END[Turn End / 释放 Turn 级资源]
    END --> CAN{LoopEngine：Can Continue?\n硬条件检查}
    CAN -->|否| LE[Loop End / 运行级清理]
    CAN -->|是| POLICY[ContinuationPolicy：Should Continue?\n策略决策]
    POLICY -->|是| TS
    POLICY -->|否| STOPPING[loop/stopping\n最后一次续跑输入扩展]
    STOPPING --> RECHECK{LoopEngine：重新检查 Can Continue?}
    RECHECK -->|否| LE
    RECHECK -->|是| POLICY2[ContinuationPolicy：重新判断 Should Continue?]
    POLICY2 -->|是| TS
    POLICY2 -->|否| LE
    LE --> IDLE[Idle]
```

普通阶段共享 `Before Waterfall → Before Event → Control Check → Phase Handler → After Waterfall → After Event → Stop Check` 协议。任一普通阶段停止或失败，均跳过剩余普通阶段并汇聚到 Finalize。Finalize 使用 Mandatory 模式，不能被普通停止请求跳过；结算完成后执行 Turn End，再由 LoopEngine 先判断是否**具备继续条件（Can Continue）**，只有通过硬门禁才调用 **ContinuationPolicy 判断是否需要继续（Should Continue）**。两者是独立步骤，不合并为一个判断节点。

### 2.3 依赖关系与装配方向

```mermaid
flowchart TD
    HOST[AgentRuntime / Host · Composition Root] -->|注入| ENGINE[LoopEngine]
    HOST --> HANDLE[LoopHandle]
    HANDLE --> CTRL[LoopControl]
    ENGINE --> CTRL
    ENGINE --> CTX[LoopContext]
    ENGINE --> EXEC[PhaseExecutor]
    ENGINE --> STEER[SteerQueue]
    ENGINE --> POLICY[ContinuationPolicy\nShould Continue?]
    EXEC --> TRAIT[PhaseHandler Trait]
    EXEC --> EXT[Waterfall / Lifecycle Event]
    TRAIT --> CA[Context Assembly Handler]
    TRAIT --> MR[Model Request Handler]
    TRAIT --> RP[Response Parsing Handler]
    TRAIT --> TE[Tool Execution Handler]
    TRAIT --> FIN[Finalize Handler]
    CA --> SESSION[Session Service]
    MR --> MODEL[Model Service]
    RP --> PARSER[Response Parser]
    TE --> TOOLS[Tool Executor]
    FIN -->|结果归并与限制检查| CTX
```

| 模块 | 职责 | 不负责 |
|---|---|---|
| LoopEngine | Turn 和 Phase 调度、生命周期、停止及续跑判断 | 具体业务策略 |
| LoopContext | 共享运行数据 | 外部持久化 |
| LoopControl | 原子生命周期迁移、停止请求、取消令牌、状态发布 | 用户反馈感知 |
| LoopHandle | 外部状态查询、中断、等待退出 | 修改业务上下文 |
| PhaseExecutor | 阶段前后扩展、执行结果、错误归集 | 各阶段业务 |
| SteerQueue | 干预消息的有序领取与确认 | 主动启动 Loop |
| ContinuationPolicy | Can Continue 通过后，判断是否需要开启下一 Turn | 清除或覆盖已生效的停止请求与运行限制 |
| Session Service | 为 Context Assembly 提供上下文，自行管理内部持久化 | Loop 调度 |
| Tool Executor | 工具并发、权限、取消、结果归集 | Loop 生命周期与续跑 |
| AgentRuntime / Host | 组件装配、外部运行管理、可选的状态聚合 | Loop 内部调度 |

LoopEngine 依赖 Handler 接口，而不是直接依赖 Session Service、模型实现或用户交互服务。图中的业务服务由对应 Handler 使用。无需交互能力的宿主也能独立运行 Loop。

## 3. Loop、Turn 与 Phase

- Loop：一次运行，从成功取得运行资格到必要清理完成。
- Turn：一次逻辑模型请求及其后续处理的执行单元。请求之前即开启 Turn，若未发送请求就退出，记录为未完成，不增加逻辑模型请求次数。
- Phase：Turn 内固定执行边界。单个 Loop 不并发执行多个 Turn；同一个 Tool Execution 阶段可并发调用多个工具。

| Phase | 逻辑输入 | 逻辑输出 | 职责 |
|---|---|---|---|
| Context Assembly | 已有运行数据 | Model Context | 通过 Session Service 装配上下文 |
| Model Request | Model Context + Steer | Raw Response / 请求事实 | 构建最终请求、校验预算、调用模型 |
| Response Parsing | Raw Response | Parsed Response | 提取文本、工具调用、模型停止原因、用量 |
| Tool Execution | Parsed ToolCalls | ToolResults | 并发执行工具、归集结果 |
| Finalize | 本轮已知事实与退出原因 | 累计运行数据、结算结果、停止请求 | 统一归并、统计、检查限制 |

所有业务数据通过 LoopContext 传递。Response Parsing 不执行工具，Tool Execution 不负责解析模型协议。无 ToolCall 时仍进入 Tool Execution，保留前后扩展点，默认 Handler 空执行。

完整 Turn 执行路径见第 2.2 节“图 2 · 一个 Turn 的完整执行路径”。本节表格定义各 Phase 的输入、输出与职责。



普通阶段的失败、取消和停止均汇聚到同一个 Finalize。每个已开启的 Turn 都必须尝试结算；初始化失败也不能绕过。Finalize 后必须执行 Turn End，即使结算失败。Loop End 只处理运行级资源，不重复执行 Turn 结算。

## 4. LoopContext 与 Rust 所有权

LoopContext 保存运行过程所需数据，具体字段本版不展开。逻辑上需支持本轮临时数据、已结算累计数据、请求事实、已知用量、工具结果、运行限制及扩展数据；这不是字段定义。

主调度任务拥有 LoopContext。串行 Handler、Waterfall、生命周期事件依次获得 `&mut LoopContext`；并发工具拥有独立 ToolContext，返回结果或变更集，由批次协调者串行归并。

```mermaid
flowchart TD
    O[LoopEngine Task] --> X[独占 LoopContext]
    X --> H[串行 Handler / Hook]
    H --> T[Tool Batch Coordinator]
    T --> A[Tool A - Local Context]
    T --> B[Tool B - Local Context]
    T --> C[Tool C - Local Context]
    A --> J[Result / Mutation Channel]
    B --> J
    C --> J
    J --> T
    T --> X
    EXT[外部控制] --> CTRL[Arc LoopControl]
    CTRL -.-> O
```

不使用覆盖整个 LoopContext 的长期共享锁。外部控制与状态订阅不得等待上下文可变借用。工具任务不得持有共享上下文锁等待 I/O 或用户反馈；若工具需要变更确认，批次协调者必须在等待工具完成期间消费变更请求，避免互相等待。

扩展点可修改业务数据，但 run_id、请求计数事实、已归并标记、取消令牌及生命周期状态等不变量通过受控接口维护。遥测订阅者仅接收只读快照。并发任务不得在 Turn 关闭后继续写入其上下文；迟到结果由外部执行服务隔离处理。

## 5. PhaseExecutor 与扩展机制

### 5.1 普通阶段协议

```mermaid
flowchart TD
    A[Before Waterfall] --> B[Before Event]
    B --> C{Control Check}
    C -->|允许| D[Phase Handler]
    C -->|停止| E[After Waterfall]
    D --> E
    E --> F[After Event]
    F --> G[Stop Check]
    G --> H[Next Phase or Finalize]
```

进入阶段前检查停止；前置 Waterfall 与 Event 执行后再检查；阶段 Handler 返回后执行后置 Waterfall 与 Event，之后检查停止。普通前置扩展失败可阻止业务 Handler，但已进入阶段仍尽力发出后置扩展；未进入阶段不发伪造的开始或完成事件。后置扩展接收阶段实际结果，不能把失败静默改为成功。事件元数据应区分 Handler 是否真正执行。

### 5.2 Finalize 特殊协议

Finalize 使用相同的四个扩展点，但执行模式为 Mandatory：普通停止请求、已取消的业务令牌或前置插件失败均不能跳过核心结算。核心结算必须有独立时间预算，不能被插件耗尽。前后扩展和核心错误分别记录，再统一归集；结算失败禁止下一轮。后置扩展完成后重新验证运行限制，避免预算修改绕过限制。

### 5.3 标准扩展点（20 个）

| Phase | Before Waterfall | Before Event | After Waterfall | After Event |
|---|---|---|---|---|
| Context Assembly | `context:before` | `context/start` | `context:after` | `context/end` |
| Model Request | `model:before` | `model/start` | `model:after` | `model/end` |
| Response Parsing | `response-parsing:before` | `response-parsing/start` | `response-parsing:after` | `response-parsing/end` |
| Tool Execution | `tool-execution:before` | `tool-execution/start` | `tool-execution:after` | `tool-execution/end` |
| Finalize | `finalize:before` | `finalize/start` | `finalize:after` | `finalize/end` |

### 5.4 扩展语义

| 类型 | 执行方式 | 上下文权限 |
|---|---|---|
| Waterfall | 优先级及稳定注册顺序串行执行，等待完成 | 可变借用 |
| Lifecycle Event | 串行等待，按确定顺序通知 | 可变借用 |
| Telemetry Event | 异步通知，不能阻塞业务流程 | 只读快照 |

Waterfall 是串行上下文变换链，而非默认的洋葱中间件。注册和注销支持作用域隔离；单次派发使用稳定的监听器快照。Handler 可通过受控装配替换，普通插件不改变阶段顺序。控制性不变量不可任意覆盖。插件超时、错误及取消需要有明确结果；不能将不受信任的任意代码视为可强制安全取消。

生命周期扩展包括 `loop/before-start`、`loop/start`、`loop/stopping`（自然停止前）、`loop/error`、`loop/interrupt`、`loop/before-end`、`loop/end`，以及 `turn/before-start`、`turn/start`、`turn/before-end`、`turn/end`。其中 `loop/interrupt` 是通知，不能阻塞 abort 生效；`loop/status-changed` 是状态通知，不能直接修改 LoopContext。运行级必要清理独立于普通监听器是否成功。

## 6. 状态机与控制

### 6.1 仅三个状态

```mermaid
stateDiagram-v2
    [*] --> Idle
    Idle --> Running: begin_run
    Running --> Interrupting: abort accepted
    Running --> Idle: finish_run after cleanup
    Interrupting --> Idle: finish_run after cleanup
```

| 状态 | 含义 |
|---|---|
| Idle | 未开始或已完成必要收尾，可开始下一次运行 |
| Running | 运行已开始，包含正常执行、自然退出、预算停止和错误收尾 |
| Interrupting | 外部 abort 已受理，正在取消与收尾 |

Status、Phase、Outcome 相互独立。正常 Finalize 保持 Running；abort 后 Finalize 保持 Interrupting；Idle 时无活动 Phase。运行错误、限制耗尽和自然完成记录为 Outcome，不增加状态。

### 6.2 原子迁移及运行隔离

`begin_run()` 原子检查 Idle、生成或绑定唯一 run_id、建立本次取消令牌并切换 Running。并发启动只有一个成功。发布 Running 在可执行业务开始之前。

`abort()` 仅对当前运行生效；原子切换 Running → Interrupting，并标记停止，再触发该运行的令牌。重复 abort 返回 AlreadyInterrupting；Idle 返回 NotRunning。abort 返回表示请求已受理，不表示运行已退出。状态和令牌绑定 run_id；旧运行的句柄、延迟任务不得取消新运行。受理与完成竞争由同一控制同步边界决定。

`finish_run()` 只有运行所有者可以调用，在 Turn Finalize、Turn End 和 Loop End 必要清理后发布最终 Outcome 与 Idle。宿主如需把自身必要清理纳入这一边界，可注册受控运行级清理回调；否则宿主自行延后其对外 Idle，Loop 不依赖宿主状态。

所有状态更新使用短同步临界区，不持锁 await 或执行外部回调。状态通知带 run_id 与单调版本；通过同一顺序发布路径防止旧通知覆盖新状态。`watch` 提供最新状态，允许合并短暂变化；如需完整迁移记录由有序事件通道承担。

### 6.3 控制接口

`request_stop(reason)` 是内部停止请求，保持 Running，默认不取消当前操作；在下一安全检查点退出。`abort()` 是外部主动中断，立即进入 Interrupting 并触发协作式取消。不再引入多个相近的停止等级或独立 interrupt 接口。

内部停止请求单调生效，普通插件不能清除。abort 优先于内部停止；真实业务错误不能因取消同时发生而丢失。最终 Outcome 保留主原因及附加错误，若 abort 在结束提交前受理则记录中断事实。`wait_for_idle()` 查询最新状态后等待变化；需要等待特定运行退出时使用带 run_id 的完成通知，避免快速重启造成误判。

## 7. Context Assembly 与 Model Request

Session Service 仅由 Context Assembly Handler 调用。服务根据宿主传入的相关上下文数据提供本轮装配结果，内部如何读取、压缩、维护和持久化 Session 由服务自行决定。

```mermaid
flowchart LR
    X[LoopContext] --> A[Context Assembly]
    A --> S[Session Service]
    S -->|装配结果| A
    A --> X
    X --> M[Model Request]
```

Loop 不调用 Session 保存、flush 或事务接口。最后一个 Turn 没有后续 Context Assembly 的情况下，Loop 仅保证其结果留在 LoopContext；是否以及何时保存最终数据，由外层与 Session Service 的契约决定，本设计不承诺自动持久化。

Model Request 基于最终上下文构建请求，并在发送之前进行控制及预算检查。一次逻辑模型请求的计数边界是本地不可撤销的提交给模型服务的时点；此后即使网络失败或取消也计一次逻辑请求。传输重试不增加 Turn 数，但其已知 Token 消耗应累计。模型流式响应可以通过只读遥测事件输出；已接收的部分响应及用量应及时记录，不因取消丢失。

Response Parsing 仅转换模型响应为结构化数据，不执行工具。模型错误、截断或不完整 ToolCall 应由解析/模型协议策略明确分类，不可将无法确认完整性的调用直接执行。模型停止原因与 Loop 结束原因分开。

## 8. Steering 队列

每个 Turn 仅在 Context Assembly 完成后、Model Request 前拉取一次 Steer；不重新执行整个 Context Assembly。

```text
Context Assembly → Stop Check → Pull Steer → Stop Check
→ model:before → model/start → Control Check
→ Build Final Request / Validate Budget → Submit Model Request
```

Pull 是原子的批次领取边界。Pull 后到达的消息留待下一 Turn。最终请求需要包含已领取且未被合法业务策略拒绝的消息，并执行必要的 Token 校验。

领取不等于消费成功：请求未提交时，未使用消息必须按原顺序归还或保留；请求已提交时确认领取，若传输结果未知则保留不确定状态，不盲目重放。取消或错误退出时，由 Turn Finalize 通过统一领取记录完成确认或归还；无需独立结算逻辑。

`steer()` 不隐式 abort，也不自动启动空闲 Loop。自然结束判定与队列入队需要由宿主协调：若消息在本次运行结束提交之前到达，应重新检查或由宿主接管待处理输入；结束提交之后的消息保留给下一次运行。不能承诺仅靠一次 `has_pending()` 检查实现无竞态自动唤醒。

## 9. Tool Execution 与并发边界

Tool Execution Handler 将解析后的调用批次交给独立 Tool Executor，等待结果归集。Loop 不调度单个工具，也不处理权限确认、用户答复或相关状态。

```mermaid
flowchart TD
    H[Tool Execution Handler] --> E[Tool Executor]
    E --> P[Prepare / Validate / Schedule]
    P --> A[Tool A]
    P --> B[Tool B]
    P --> C[Tool C]
    B -.-> U[外部用户交互服务]
    A --> J[Completion Barrier]
    B --> J
    C --> J
    J --> R[按调用顺序归集结果]
    R --> X[LoopContext]
```

- 有界并发，最大并发量可配置；支持资源兼容约束及独占工具。权限等业务规则由 Tool 模块决定。
- 工具等待反馈期间保留其执行并发额度；其他工具在有空闲额度且资源兼容时可继续启动。全部额度被占用时排队是预期行为，并非 Loop 主动暂停。
- 等待用户反馈不应占用线程；权限确认尽可能在业务资源锁及外部副作用之前完成。不可在持有 LoopContext 锁时等待。
- 每个原始 ToolCall 对应一个结果槽位；单个工具失败不能使批次提前返回并遗留未管理任务。完成事件可按实际完成顺序发出，最终结果按原始调用顺序归集。
- 结果区分 Completed、Failed、Rejected、Cancelled、Skipped、OutcomeUnknown。未启动工具标记 Skipped 或明确的未启动取消；已启动但副作用无法确认的操作标记 OutcomeUnknown，不能假定已取消或盲目重试。
- abort 取消待调度任务及活动任务，工具服务负责解除其内部异步等待；已知结果需持续归集。取消预算耗尽后仍未确认结束的外部操作必须隔离，禁止继续修改已关闭 Turn。宿主/工具服务须保持资源隔离或显式报告残留风险，不得把逻辑退出解释成外部副作用已停止。

工具级扩展（例如 `tool:before`、`tool/start`、`tool/progress`、`tool:after`、`tool/end`）属于 Tool 模块。阶段级 20 个标准扩展点仍属于 Loop。具体工具调度算法、用户交互服务和权限协议不在本文范围内。

## 10. 停止与续跑

主动停止在每个普通阶段前、前置扩展后、阶段后置扩展后、Pull Steer 后及模型真正提交前检查；Finalize 不受普通停止门禁跳过。Finalize 后和 Turn End 后都检查，任何停止、失败或不完整 Turn 均不得进入下一轮。

### 10.1 Can Continue：LoopEngine 的硬门禁

Turn End 后，LoopEngine 首先执行 `Can Continue` 检查，判断是否**具备开启下一 Turn 的条件**。这是执行约束检查，不是续跑策略。至少检查：

- 当前运行仍处于 Running，且没有 abort 或内部停止请求。
- 当前 Turn 已完成，TurnOutcome 允许继续。
- Finalize 与 Turn End 均成功，必要结算和 Turn 级资源关闭已完成。
- `max_turn`、`max_tokens`、`max_duration` 等已生效的硬限制未阻止继续。
- 没有其他不可恢复错误或运行级退出条件。

任一条件不满足，Can Continue 返回 No，直接进入 Loop End；此时不调用 ContinuationPolicy。Can Continue 由 LoopEngine 实现，ContinuationPolicy 不得覆盖或清除这些硬约束。

### 10.2 Should Continue：ContinuationPolicy 的策略决策

只有 Can Continue 返回 Yes，LoopEngine 才调用 `ContinuationPolicy::should_continue`，判断**是否有必要开启下一 Turn**。默认策略可以综合判断：

- 是否存在待消费 Steer。
- 当前工具结果是否需要再次提交模型处理。
- 是否有插件或运行策略明确请求继续。
- 当前模型响应是否已经完成任务，还是仍需要后续模型请求。

ContinuationPolicy 只负责“需不需要继续”，不能负责 abort、停止请求、预算限制或结算错误的最终裁决。无工具调用不必自动续跑；策略根据本轮结算事实决定。续跑请求默认仅对本轮有效，不应无限残留。

### 10.3 自然停止钩子与二次检查

如果首次 ContinuationPolicy 返回 No，LoopEngine 触发一次 `loop/stopping`，允许扩展补充一次性续跑输入或更新策略事实。该钩子不能清除停止请求、预算限制、结算错误或其他硬停止条件。钩子执行后，LoopEngine 必须重新执行 Can Continue；只有再次通过硬门禁，才允许重新调用 ContinuationPolicy。两次检查都通过才进入下一 Turn，否则进入 Loop End。`loop/stopping` 不是绕过硬门禁的入口。

### 10.4 取消与退出

内部停止不会默认取消正在等待的业务操作，因此不能保证立即退出；需要立即打断时调用 abort。模型、工具及耗时 Hook 应遵守取消协议，所有等待应具有可取消或有界退出能力。正常取消不通过直接销毁整个运行 Future 实现。

## 11. 统一 Turn Finalize 与运行预算

Finalize 是唯一的 Turn 结算入口，替代正常结算与异常结算两条路径。不依赖 Session Service，不执行外部持久化，不启动新模型请求或业务工具。

```mermaid
flowchart TD
    A[Turn execution outcome] --> B[Before Waterfall / Event]
    B --> C[归并已知结果及请求事实]
    C --> D[更新累计用量与统计]
    D --> E[处理 Steer 领取状态]
    E --> F[检查运行限制 / 记录停止原因]
    F --> G[After Waterfall / Event]
    G --> H[最终限制复核与错误归集]
    H --> I[Stop Check / Turn End]
```

所有已开启 Turn（包括初始化部分失败）均建立结算义务。Finalize 归并已接收模型响应、工具结果、用量及 Turn 退出原因。结算以唯一 turn_id 及请求事实为依据，具备幂等语义，避免重复统计。部分归并失败应保留已知数据与错误，禁止续跑，而非伪造已完成结果。

| 限制 | V4 语义 |
|---|---|
| `max_turn` | 本次 Loop 最多提交的逻辑模型请求次数；零或耗尽时禁止发起；失败/中断的已提交请求也计数 |
| `max_tokens` | 默认累计实际输入与输出 Token，含已知重试用量；Finalize 事后检查，达到或超过时停止下一轮 |
| `max_tool_calls` | 可选扩展，计量口径及硬限制策略待定义 |
| `max_duration` | 可选扩展，是否包含用户等待及实时截止策略待定义 |
| 自定义限制 | 可由扩展读取 LoopContext 并设置停止请求 |

`max_tokens` 默认是结算阈值，不承诺绝对硬上限；单次请求可能超额。请求前已知预算耗尽时禁止请求。如需硬上限，需额外实现输入估算、输出上限、重试及提供商计量约束；未知 Usage 不等同于零，默认保守停止后续模型请求（新增建议，可配置）。核心限制字段不得由普通扩展随意回退；Finalize 后置扩展与 Turn End 后必须复核，下一次请求前仍检查。

`max_turn` 达到最后一轮时，默认仍允许该轮解析、工具执行和结算，不再开始下一次模型请求。若需要保证最后一轮生成自然语言答复，应另行制定模型/工具策略，不属于 Loop 保证。

Finalize 使用独立清理预算，前置插件失败不能阻止核心结算，后置错误不能跳过 Turn End。这里的“强制”指所有受控退出路径必尝试执行，不保证进程崩溃、不可恢复 panic、强行销毁 Future 或资源耗尽时一定成功。Loop End 负责运行级资源清理、注销监听与最终状态发布，不重复归并 Turn。

## 12. Rust 核心接口及调度骨架

以下均为便于评审的 Rust 风格伪代码，省略实现细节及部分类型；Tokio、async_trait 是参考实现，不是强制架构依赖。

### 12.1 基础类型与控制

```rust
#[derive(Clone, Copy, Debug, PartialEq, Eq, Hash)]
enum LoopPhase {
    ContextAssembly, ModelRequest, ResponseParsing, ToolExecution, Finalize,
}

#[derive(Clone, Copy, Debug, PartialEq, Eq)]
enum LoopStatus { Idle, Running, Interrupting }

enum AbortResult { Accepted, AlreadyInterrupting, NotRunning, StaleRun }

enum PhaseOutcome { Completed, Stopped, Interrupted, Failed(LoopError) }
enum TurnOutcome { Completed, Stopped, Interrupted, Failed(LoopError) }
enum LoopOutcome {
    Completed,
    Interrupted,
    Stopped(StopReason),
    Failed(LoopError),
}
enum StopReason { MaxTurnReached, MaxTokensReached, Custom(String) }

// RunControl、LoopContext 具体字段暂不展开。
impl LoopControl {
    fn begin_run(&self) -> Result<RunGuard, LoopError> { /* ... */ }
    fn abort(&self, run_id: RunId) -> AbortResult { /* ... */ }
    fn request_stop(&self, run_id: RunId, reason: StopReason) { /* ... */ }
    fn should_stop(&self, run_id: RunId) -> bool { /* ... */ }
    fn status(&self) -> LoopStatus { /* ... */ }
    fn subscribe_status(&self) -> StatusReceiver { /* ... */ }
    fn finish_run(&self, guard: RunGuard, report: RunReport) { /* ... */ }
}
```

RunReport 保存主 Outcome、附加错误和必要的退出事实。RunGuard 代表单运行资格，不应在 Drop 中直接宣布异步清理完成。宿主应持有运行任务，协作取消并等待退出。

### 12.2 阶段与扩展接口

```rust
#[async_trait]
trait PhaseHandler: Send + Sync {
    async fn execute(&self, ctx: &mut LoopContext,
                     scope: &PhaseScope) -> Result<PhaseOutcome, LoopError>;
}

#[async_trait]
trait WaterfallHook: Send + Sync {
    async fn apply(&self, ctx: &mut LoopContext,
                   meta: &PhaseMeta) -> Result<(), LoopError>;
}

#[async_trait]
trait LifecycleListener: Send + Sync {
    async fn on_event(&self, ctx: &mut LoopContext,
                      event: &LoopEvent) -> Result<(), LoopError>;
}

type PhaseHandlers = HashMap<LoopPhase, Arc<dyn PhaseHandler>>;
enum PhaseExecutionMode { Normal, Mandatory }

// Can Continue 是 LoopEngine 的硬门禁；Policy 只决定是否有必要继续。
struct ContinuationInput {
    turn_report: TurnReport,
    facts: ContinuationFacts,
}

#[async_trait]
trait ContinuationPolicy: Send + Sync {
    async fn should_continue(
        &self,
        input: ContinuationInput,
    ) -> Result<bool, LoopError>;
}

// LoopEngine 的硬门禁，不属于 ContinuationPolicy。
fn can_continue(
    &self,
    ctx: &LoopContext,
    report: &TurnReport,
) -> bool {
    self.control.status() == LoopStatus::Running
        && !should_stop(ctx)
        && report.turn_completed()
        && report.finalize_succeeded()
        && report.turn_end_succeeded()
        && !runtime_limits_exhausted(ctx)
}

fn continuation_input(
    &self,
    ctx: &LoopContext,
    report: &TurnReport,
) -> ContinuationInput {
    // 从 LoopContext 与 TurnReport 构造只读策略输入快照。
    build_continuation_input(ctx, report)
}
```

PhaseScope 提供当前运行的控制句柄和适用取消令牌；Finalize 使用独立清理令牌。TurnOutcome 作为 Finalize 的元数据提供，不必展开 LoopContext 字段。PhaseOutcome 与 Result 的错误都通过统一分类函数处理，保留真实失败与中断区别。

### 12.3 PhaseExecutor

```rust
async fn execute_normal(&self, phase: LoopPhase,
                        ctx: &mut LoopContext) -> PhaseOutcome {
    // 进入阶段后，任何错误均汇聚为 outcome。
    let execution = async {
        self.hooks.before(phase, ctx).await?;
        self.events.start(phase, ctx).await?;
        if should_stop(ctx) { return Ok(stop_phase_outcome(ctx)); }
        self.handlers[&phase].execute(ctx, &normal_scope(ctx)).await
    }.await;
    let outcome = classify_phase(execution);
    let after = self.hooks.after(phase, ctx, &outcome).await;
    let end = self.events.end(phase, ctx, &outcome, &after).await;
    merge_phase_results(outcome, after, end)
}

async fn execute_finalize(&self, ctx: &mut LoopContext,
                          outcome: &TurnOutcome) -> FinalizeReport {
    // 独立、分配预算的清理作用域；核心预算不被插件耗尽。
    let cleanup = cleanup_scope();
    let before = self.hooks.before_finalize(ctx, outcome, &cleanup).await;
    let start = self.events.start_finalize(ctx, outcome, &cleanup).await;
    // 不因前置错误或业务 token 已取消而跳过核心。
    let core = self.finalize_handler.execute(ctx, &cleanup.core_scope()).await;
    let after = self.hooks.after_finalize(ctx, &core, &cleanup).await;
    let end = self.events.end_finalize(ctx, &core, &after, &cleanup).await;
    let limits = recheck_limits(ctx);
    merge_finalize_results(before, start, core, after, end, limits)
}
```

上述伪代码中的清理预算需要实际实现为有界调用与协作取消；不能只创建令牌而没有超时执行机制。核心结算 Handler 与插件错误必须分别处理。对普通后置扩展也要提供有限的退出预算，避免取消后永远阻塞。

### 12.4 LoopEngine

```rust
const TURN_PIPELINE: [LoopPhase; 4] = [
    LoopPhase::ContextAssembly,
    LoopPhase::ModelRequest,
    LoopPhase::ResponseParsing,
    LoopPhase::ToolExecution,
];

async fn execute_pipeline(&self, ctx: &mut LoopContext) -> TurnOutcome {
    for phase in TURN_PIPELINE {
        if should_stop(ctx) { return stop_turn_outcome(ctx); }
        if phase == LoopPhase::ModelRequest {
            if let Err(err) = self.steering.pull_into(ctx).await {
                return classify_turn_error(err);
            }
            if should_stop(ctx) { return stop_turn_outcome(ctx); }
        }
        match self.executor.execute_normal(phase, ctx).await {
            PhaseOutcome::Completed => {},
            other => return to_turn_outcome(other),
        }
        if should_stop(ctx) { return stop_turn_outcome(ctx); }
    }
    TurnOutcome::Completed
}

async fn run_turn(&self, ctx: &mut LoopContext) -> TurnReport {
    // 先建立 Turn 标识和结算义务，再执行可失败的初始化。
    let turn = self.lifecycle.open_turn(ctx);
    let outcome = match self.lifecycle.start_turn(ctx, &turn).await {
        Ok(()) => self.execute_pipeline(ctx).await,
        Err(err) => classify_turn_error(err),
    };
    let finalized = self.executor.execute_finalize(ctx, &outcome).await;
    let stop_after_finalize = should_stop(ctx);
    let ended = self.lifecycle.end_turn(ctx, &turn, &finalized).await;
    let limits = recheck_limits(ctx);
    merge_turn_report(outcome, finalized, stop_after_finalize, ended, limits)
}

async fn run(&self, ctx: &mut LoopContext) -> Result<RunReport, LoopError> {
    // 若启动资格获取失败，不清理或改变另一个活动 Run。
    let guard = self.control.begin_run()?;
    bind_run_context(ctx, &guard);

    let execution = async {
        self.lifecycle.start_loop(ctx).await?;
        loop {
            if should_stop(ctx) { break; }

            let turn = self.run_turn(ctx).await;

            // 第一步：LoopEngine 判断是否具备继续条件。
            // 失败、停止、预算耗尽或结算错误时，不调用策略。
            if !self.can_continue(ctx, &turn) {
                break;
            }

            // 第二步：只有硬门禁通过，才由 ContinuationPolicy 决定是否需要继续。
            if self.policy.should_continue(
                self.continuation_input(ctx, &turn),
            ).await? {
                continue;
            }

            // 首次策略判断为 Stop，给 loop/stopping 扩展一次补充续跑输入的机会。
            self.lifecycle.stopping(ctx).await?;

            // 钩子不能覆盖硬停止条件；重新检查 Can Continue，再重新询问策略。
            if !self.can_continue(ctx, &turn) {
                break;
            }
            if self.policy.should_continue(
                self.continuation_input(ctx, &turn),
            ).await? {
                continue;
            }
            break;
        }
        Ok(collect_run_report(ctx))
    }.await;

    // 无 ? 提前跳过运行级清理；错误通知失败同样需要归集。
    let error_report = self.lifecycle.report_errors(ctx, &execution).await;
    let cleanup = self.lifecycle.end_loop(ctx).await;
    let report = merge_run_report(execution, error_report, cleanup);
    // 在同一控制同步边界完成最终原因归约与 Idle 发布。
    self.control.finish_run(guard, report.clone());
    Ok(report)
}
```

`run_turn` 的报告必须记录结算和结束错误，并把它们交给 `collect_run_report`；任何失败均禁止续跑，不能仅因 break 而变成成功。上面的 `open_turn` 表示已取得不可失败的本地结算标识；实际可失败初始化放在 `start_turn` 内。`bind_run_context` 同样需保持无失败或纳入受控清理路径。实际实现需要处理 panic 边界和运行任务监督；直接 drop Future 不保证异步清理。

### 12.5 Finalize 核心业务

```rust
async fn finalize_turn(ctx: &mut LoopContext,
                       outcome: &TurnOutcome) -> Result<(), LoopError> {
    // 每项独立归并并保留错误，避免一项失败阻止其他必要结算。
    let data = merge_known_turn_data_once(ctx, outcome);
    let usage = account_usage_once(ctx);
    let steer = settle_steer_claim(ctx).await;
    let limits = check_and_request_stop(ctx);
    merge_errors(data, usage, steer, limits)
}
```

### 12.6 Tool Executor 边界

```rust
async fn execute_batch(&self, calls: Vec<ToolCall>, scope: ToolScope,
                       token: CancellationToken) -> Vec<ToolExecutionResult> {
    let mut slots = result_slots(&calls);
    let mut jobs = self.scheduler.submit_batch(calls, scope, token);
    while let Some((index, result)) = jobs.next().await {
        slots.record(index, result);
    }
    slots.finish_in_original_order()
}
```

调度器必须将任务取消、失败、panic 或结果未知转换为对应结果槽位；取消期限后不得无限等待 jobs。等待用户反馈的工具持有并发 Permit，直到工具退出。上述实现边界不需要 Loop 订阅外部交互事件。

## 13. 工程结构（建议）

```text
agent-loop/
├── Cargo.toml
└── src/
    ├── lib.rs
    ├── engine.rs
    ├── context.rs
    ├── control.rs
    ├── handle.rs
    ├── status.rs
    ├── outcome.rs
    ├── continuation_policy.rs
    ├── phase/
    │   ├── mod.rs
    │   ├── executor.rs
    │   ├── context_assembly.rs
    │   ├── model_request.rs
    │   ├── response_parsing.rs
    │   ├── tool_execution.rs
    │   └── finalize.rs
    ├── lifecycle/
    │   └── mod.rs
    ├── extensions/
    │   ├── waterfall.rs
    │   └── event_bus.rs
    └── steering/
        └── queue.rs
```

目录是逻辑划分，不强制所有文件独立。Session Service、Tool Executor、ActionService 与 AgentRuntime 属于外部组件；Loop crate 仅依赖必要端口或通用接口，不包含 Action Registry、Pending Tracker 或 AgentStatus 实现。

## 14. 验收与测试矩阵

以下为待执行的工程验收用例，不代表已通过测试。

| ID | 场景 | 预期 |
|---|---|---|
| T01 | 正常多 Turn | 固定顺序、每 Turn 一次结算、最终 Idle |
| T02 | 两个并发启动 | 仅一个成功，另一方不触发清理 |
| T03 | 每个普通阶段前后停止 | 不进入后续普通阶段，仍尝试 Finalize |
| T04 | 前置 Hook 失败 | 阻止普通 Handler，后置通知及结算仍尝试 |
| T05 | Finalize 前置插件失败 | 核心归并仍尝试，保留错误，不续跑 |
| T06 | Turn 初始化部分失败 | 仍结算并关闭已建立的 Turn |
| T07 | Finalize 或 Turn End 失败 | 归集错误，Loop End 必要清理仍执行 |
| T08 | abort 与正常结束竞争 | 受理结果及最终 Outcome 一致，无旧状态覆盖 |
| T09 | 重复 abort / 旧 Run abort | 幂等或拒绝，不影响新 Run |
| T10 | 等待用户反馈期间 abort | 工具服务解除等待，Loop 进入 Interrupting 后收尾 |
| T11 | 多工具并发失败 | 全量结果槽位，原始顺序，不提前丢弃其他任务 |
| T12 | 所有并发额度被反馈等待占用 | 新工具排队，不产生 Loop 全局暂停逻辑 |
| T13 | 工具取消不响应 | 有界退出、结果未知、隔离迟到写入 |
| T14 | 无 ToolCall | 空工具阶段扩展点仍执行，正常结算 |
| T15 | max_turn=0 或已耗尽 | 不提交模型请求 |
| T16 | 最后一轮仍含 ToolCall | 完成本轮工具及结算，不发下一轮请求 |
| T17 | 请求失败/重试/中断 | 逻辑请求计数不重复，已知用量累计，未知明确标记 |
| T18 | Finalize 重入 | 数据和统计不重复归并 |
| T19 | Pull 后、提交前 abort | 未消费 Steer 保留或归还 |
| T20 | 请求提交结果未知 | 不盲目重放 Steer |
| T21 | 自然结束与 Steer 入队竞争 | 输入保留或宿主接管，不丢任务 |
| T22 | 后置插件修改预算 | 最终复核和请求前校验阻止越界续跑 |
| T23 | 客户端反馈期间状态查询 | LoopStatus 保持 Running，无交互服务依赖 |
| T24 | 运行清理失败 | 错误可见；只有完成必要本地隔离与退出边界才发布 Idle |
| T25 | Session Service 调用监测 | 仅 Context Assembly 调用；Finalize 不持久化 |
| T26 | 状态通知竞争及快速重启 | run_id/version 防止旧通知污染；指定 Run 完成通知可用 |
| T27 | Can Continue 硬门禁不通过 | 不调用 ContinuationPolicy，直接 Loop End |
| T28 | ContinuationPolicy 返回 Stop | 触发一次 loop/stopping；重新检查 Can Continue 后才允许再次调用策略；硬停止不可被钩子覆盖 |

## 15. 文档级审查结论与待细化事项

### 15.1 已完成的设计一致性审查

| 审查项 | 结论 |
|---|---|
| 模块边界 | 用户反馈状态感知及服务实现移到外层；Loop 仅三个状态 |
| 主执行流程 | 四个普通阶段加一个强制 Finalize；所有受控退出路径统一归并 |
| 停止语义 | 内部停止与外部 abort 分开；Idle 在必要清理后发布 |
| 数据与持久化 | 只归并 LoopContext；Session 仅在装配阶段调用 |
| 扩展语义 | 20 个阶段扩展点保留，普通和强制阶段的失败语义明确 |
| 并发 | 单写入者、工具局部上下文、保留等待额度、结果有序归集 |
| 运行限制 | 请求前门禁与结算复核分离，软 Token 阈值不被误称硬上限 |
| 续跑决策 | LoopEngine 的 Can Continue 硬门禁与 ContinuationPolicy 的 Should Continue 策略决策分离 |
| 异常与取消 | 区分已知结果及未知副作用；不声称强制终止能保证异步结算 |

### 15.2 本版补充的设计约束

以下是为消除之前设计中的边界歧义而加入的约束，并非已实现功能：请求提交作为计数边界；未知用量默认保守停止；Steer 领取确认及不确定提交处理；状态通知携带运行标识及版本；强制结算核心预算与插件预算分开；宿主级 Idle 与 Loop Idle 的边界明确；迟到工具结果隔离；续跑时先由 LoopEngine 执行 Can Continue 硬门禁，再由 ContinuationPolicy 执行 Should Continue 策略判断。

### 15.3 后续工作

| 待细化项 | 内容 |
|---|---|
| LoopContext | 具体字段、数据生命周期、扩展数据及结算标识 |
| Session Service | 装配输入输出、最终结果交接契约；内部持久化仍在范围外 |
| Tool Executor | 具体调度、资源锁、取消超时及结果未知后的隔离策略 |
| SteerQueue | 领取/确认接口、宿主唤醒协调、未知提交处理策略 |
| Budget | 未知用量策略、硬 Token 预算是否需要、可选限制默认值 |
| Lifecycle / Hooks | 超时预算、错误归集、panic 监督、事件投递实现 |
| AgentRuntime | 独立设计文档；不影响本 Loop 基线 |

本文为架构设计，不是已完成的 Rust 实现。已进行文档级流程、职责及状态一致性审查；实际代码编译、并发竞态测试、取消与故障注入测试仍未进行，不能据此保证工程实现不存在问题。
