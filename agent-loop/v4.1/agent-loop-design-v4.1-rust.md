# Agent Loop 核心架构设计 V4.1

> Rust · 基于 V4.0 增量演进 · 双层循环 · 双 Steer 检查点 · 双级续跑决策 · 待工程实现与测试

**V4.1 增量说明：** 本版以 V4.0 为基线进行增量修改，保留原有 15 章结构、模块职责、Phase 扩展协议、Loop 状态机、LoopContext 所有权、Session/Model 边界、工具并发、Finalize 与运行预算设计。新增双层循环、第二个 Steer 检查点、两级续跑策略及对应的 Rust 调度接口；未涉及的 V4.0 内容继续作为有效设计。

## 1. 目标与范围

Agent Loop 是一个独立、可复用的异步执行引擎。LoopEngine 负责调度，PhaseHandler 负责阶段业务，LoopContext 保存运行数据。本文定义 Loop 的执行协议、扩展点、运行控制、Steer 消费边界与外部服务接口边界，不设计完整 AgentRuntime。

确定的设计：四个普通阶段与一个强制 Finalize 阶段；每个阶段前后均提供 Waterfall 和 Event；每阶段结束后检查停止；Steer 在两个明确检查点消费；LoopEngine 采用外层 Loop Resume Loop 与内层 Turn Loop；Turn 续跑和 Loop 恢复使用两个独立策略；工具支持有界并发；统一 Turn 结算；三个 Loop 生命周期状态；Rust 风格接口。

明确不在范围内：LoopContext 具体字段、Session 内部持久化、用户反馈服务实现、AgentRuntime 对外状态聚合、具体模型协议、工具权限策略、外部 Followup 调度以及跨进程恢复。Followup 属于 Loop 结束后的宿主调度，不属于 Loop Resume。

## 2. 整体架构与依赖

### 2.1 整体架构分层

```mermaid
flowchart TD
    HOST[AgentRuntime / Host · 组合根] --> HANDLE[LoopHandle]
    HOST --> ENGINE[LoopEngine]
    subgraph CORE[Agent Loop Core]
        ENGINE --> OUTER[Outer While · Loop Resume Loop]
        OUTER --> INNER[Inner While · Turn Loop]
        ENGINE --> CTX[LoopContext]
        ENGINE --> CTRL[LoopControl]
        ENGINE --> EXEC[PhaseExecutor]
        ENGINE --> STEER[SteerQueue]
        ENGINE --> COORD[LoopResumeCoordinator]
        ENGINE --> TP[TurnContinuationPolicy]
        ENGINE --> LP[LoopResumePolicy]
        EXEC --> HOOKS[Waterfall / Lifecycle Event]
        EXEC --> HANDLERS[PhaseHandler 抽象]
    end
    HANDLE --> CTRL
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
    COORD --> STEER
```

LoopEngine 只依赖 Handler 抽象和 Loop 内部组件；具体业务服务由对应 Handler 使用。AgentRuntime / Host 作为组合根负责创建服务、装配 Handler 和持有 LoopHandle。Loop Resume 发生在同一个 Loop Run 内；Followup 由 Host 在 Loop 完全结束后另行调度。

### 2.2 Turn 与双层循环执行架构示意

**图 2 · LoopEngine 的完整执行路径。** 外层 Loop Resume Loop 管理同一个 Loop Run 的自然停止与恢复；内层 Turn Loop 执行一个或多个 Turn；单个 Turn 内固定执行四个普通 Phase 和一个强制 Finalize。Steer 有两个消费检查点：每个 Turn 的 Model Request 前，以及内层 Turn Loop 自然停止后的边界。

```mermaid
flowchart TD
    LS[Loop Start / begin_run] --> OUTER[Outer While · Loop Resume Loop]
    OUTER --> INNER[Inner While · Turn Loop]
    INNER --> TS[Turn Start / 建立 turn_id 与结算义务]
    TS --> CA[01 Context Assembly]
    CA --> SC1{Stop / Error?}
    SC1 -->|是| FIN[05 Finalize · Mandatory]
    SC1 -->|否| S1[Steer Checkpoint 1 · 本 Turn Model Request 前]
    S1 --> S1C{Stop / Error?}
    S1C -->|是| FIN
    S1C -->|否| MR[02 Model Request]
    MR --> SC2{Stop / Error?}
    SC2 -->|是| FIN
    SC2 -->|否| RP[03 Response Parsing]
    RP --> SC3{Stop / Error?}
    SC3 -->|是| FIN
    SC3 -->|否| TE[04 Tool Execution · 有界并发]
    TE --> FIN
    TS -->|初始化失败| FIN
    FIN --> END[Turn End / 形成 TurnReport]
    END --> CAN1{Can Continue Turn? · 硬门禁}
    CAN1 -->|否 · Hard Stop| HARD[Loop End]
    CAN1 -->|是| TP[TurnContinuationPolicy · Should Start Next Turn?]
    TP -->|Continue| INNER
    TP -->|Stop · Natural Stop| CAN2{Can Resume Loop? · 硬门禁}
    CAN2 -->|否| HARD
    CAN2 -->|是| STOPPING[loop/stopping · 自然停止候选 Hook]
    STOPPING --> CAN3{Recheck Can Resume?}
    CAN3 -->|否| HARD
    CAN3 -->|是| S2[Steer Checkpoint 2 · Loop 自然停止边界]
    S2 --> COORD[LoopResumeCoordinator · 收集恢复信号快照]
    COORD --> LP[LoopResumePolicy · Should Resume Same Loop?]
    LP -->|Resume| CARRY[暂存 SteerLease / 保留同一 RunId]
    CARRY --> OUTER
    LP -->|Finish| SEAL[原子 Seal 当前 Run 的信号入口]
    SEAL -->|Sealed| HARD
    SEAL -->|Changed| COORD
    HARD --> CLEAN[Loop End / 运行级清理]
    CLEAN --> IDLE[Idle]
```

执行语义：

1. 外层循环和内层循环都属于 LoopEngine；外层不创建新的 RunId，只管理同一 Run 的恢复周期。
2. 内层 Turn Loop 连续执行 Turn。TurnContinuationPolicy 返回 Continue 时直接开始下一 Turn。
3. TurnContinuationPolicy 返回 Stop 仅表示内层 Turn Loop 自然停止候选，不代表 Loop 已经最终结束。
4. 只有通过 Can Resume Loop 硬门禁，才触发 `loop/stopping`、第二个 Steer 检查点及 LoopResumePolicy。
5. 第二个检查点领取的 Steer 不修改已经完成的模型请求，而是暂存到下一 Turn；下一 Turn 的第一个检查点再与新消息合并。
6. Resume 保留相同 RunId、LoopContext、累计预算和运行统计；不重新执行 Loop Start，也不重置取消令牌。
7. Hard Stop、abort、预算耗尽、Finalize 失败等不可恢复条件不进入第二个 Steer 检查点，也不能被 LoopResumePolicy 覆盖。
8. LoopResumePolicy 决定 Finish 后，必须通过 revision 校验原子 Seal；若期间出现新信号，重新收集并决策。
9. Loop 完全结束后，AgentRuntime 可以根据外部 Followup 启动新的 Loop Run；这不属于本图中的 Loop Resume。

### 2.3 依赖关系与装配方向

```mermaid
flowchart TD
    HOST[AgentRuntime / Host · Composition Root] --> ENGINE[LoopEngine]
    HOST --> HANDLE[LoopHandle]
    HANDLE --> CTRL[LoopControl]
    ENGINE --> CTRL
    ENGINE --> CTX[LoopContext]
    ENGINE --> EXEC[PhaseExecutor]
    ENGINE --> STEER[SteerQueue]
    ENGINE --> COORD[LoopResumeCoordinator]
    ENGINE --> TP[TurnContinuationPolicy]
    ENGINE --> LP[LoopResumePolicy]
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
    FIN --> CTX
    COORD --> STEER
```

| 模块 | 职责 | 不负责 |
|---|---|---|
| LoopEngine | 外层恢复循环、内层 Turn 调度、Phase 顺序、停止与恢复边界 | 具体业务策略 |
| LoopContext | 共享运行数据 | 外部持久化 |
| LoopControl | 原子生命周期迁移、停止请求、取消令牌、状态发布 | 用户反馈感知、外部 Followup |
| LoopHandle | 外部状态查询、中断、等待指定 Run 退出 | 修改业务上下文 |
| PhaseExecutor | 阶段前后扩展、Handler 执行、结果与错误归集 | 各阶段业务 |
| SteerQueue | 当前 Run 的 Steer 有序接收、领取、确认与归还 | 启动新的 Loop Run |
| LoopResumeCoordinator | 自然停止边界的恢复信号收集、第二检查点、revision 与 Seal 协调 | 执行 Turn Phase |
| TurnContinuationPolicy | 判断当前 Loop 是否需要下一 Turn | Loop 级恢复、Steer 消费 |
| LoopResumePolicy | 判断自然停止后是否恢复同一个 Loop | 绕过硬停止条件、执行模型请求 |
| Session Service | 为 Context Assembly 提供上下文，自行管理内部持久化 | Loop 调度 |
| Tool Executor | 工具并发、权限、取消、结果归集 | Loop 生命周期与续跑 |
| AgentRuntime / Host | 组件装配、外部运行管理、Loop 结束后的 Followup 调度 | Loop 内部 Turn 调度与 Resume |

LoopEngine 依赖 Handler 接口，而不是直接依赖 Session Service、模型实现或用户交互服务。两个 Policy 只接收只读决策输入，不拥有队列消费权。Steer 的领取、确认、归还与边界封闭由 LoopEngine/Coordinator 协调。

### 2.4 Loop Run、Resume Cycle 与外部 Followup

- **Loop Run**：一次独立运行，从成功取得运行资格到必要清理完成，具有唯一 `run_id`。
- **Resume Cycle**：同一个 Loop Run 内的一次内层 Turn Loop 执行区间。一个 Run 可以经历多个 Resume Cycle。
- **Resume**：内层 Turn Loop 自然停止后，外层根据恢复信号重新进入内层 Turn Loop；保留 RunId、LoopContext、累计预算和运行统计。
- **Followup**：当前 Loop 已完全结束后，由 AgentRuntime 根据外部后续输入启动新的 Loop Run，使用新的 RunId，不属于 LoopResumePolicy。

```mermaid
flowchart LR
    HOST[AgentRuntime / Host] --> RUN1[Loop Run A]
    RUN1 --> C1[Resume Cycle 1]
    C1 -->|自然停止 + Late Steer| C2[Resume Cycle 2 · 同一 RunId]
    C2 -->|最终结束| END1[Loop End]
    END1 --> F[Host Followup Queue]
    F -->|有后续输入| RUN2[Loop Run B · 新 RunId]
```

## 3. Loop、Turn 与 Phase

- **Loop Run**：一次独立运行，从成功取得运行资格到必要清理完成，具有唯一 RunId。
- **Resume Cycle**：Loop Run 内的一次内层 Turn Loop 执行区间。一个 Loop Run 可以包含多个 Resume Cycle。
- **Turn**：一次逻辑模型请求及其后续处理的执行单元。请求之前即开启 Turn；若未提交模型请求就退出，记录为未完成，不增加逻辑模型请求次数。
- **Phase**：Turn 内固定执行边界。单个 Loop Run 不并发执行多个 Turn；同一个 Tool Execution 阶段可以并发调用多个工具。

### 3.1 Turn Phase 定义

| Phase | 逻辑输入 | 逻辑输出 | 职责 |
|---|---|---|---|
| Context Assembly | 已有运行数据 | Model Context | 通过 Session Service 装配上下文 |
| Model Request | Model Context + 本 Turn Steer | Raw Response / 请求事实 | 构建最终请求、校验预算、调用模型 |
| Response Parsing | Raw Response | Parsed Response | 提取文本、工具调用、模型停止原因、用量 |
| Tool Execution | Parsed ToolCalls | ToolResults | 并发执行工具、归集结果 |
| Finalize | 本轮已知事实与退出原因 | 累计运行数据、结算结果、停止请求 | 统一归并、统计、检查限制 |

所有业务数据通过 LoopContext 传递。Response Parsing 不执行工具，Tool Execution 不负责解析模型协议。无 ToolCall 时仍进入 Tool Execution，保留前后扩展点，默认 Handler 空执行。ToolResult 属于当前 Loop 的模型工具调用协议结果；Followup 则属于 Loop 结束后的外部宿主输入，二者不可混淆。

### 3.2 两层循环的职责

| 层次 | 循环 | 负责 | 不负责 |
|---|---|---|---|
| LoopEngine 外层 | Loop Resume Loop | 自然停止后的恢复信号收集、第二 Steer 检查点、LoopResumePolicy、同一 Run 恢复 | 执行 Phase、启动新的 RunId |
| LoopEngine 内层 | Turn Loop | 连续执行 Turn、Can Continue Turn、TurnContinuationPolicy | 消费 Loop 边界恢复信号 |
| PhaseExecutor | 固定 Phase 序列 | 每个 Turn 的阶段协议 | 决定 Loop 是否恢复 |
| Tool Executor | 工具任务批次 | 有界并发执行、结果归集 | 开启下一 Turn 或 Loop |
| AgentRuntime / Host | 外部运行调度 | Loop 完全结束后的 Followup、新 Run 输入 | 当前 Loop 的内部 Resume |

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

V4.1 增加的 Steer Lease 属于 Run 级控制数据，不应塞入 LoopContext 的业务字段。外层第二个检查点领取的 Lease 暂存到下一 Turn；当前 Turn 已领取的 Lease 单独跟踪其模型提交状态。

```rust
struct RunExecutionState<'a> {
    run_id: RunId,
    ctx: &'a mut LoopContext,
    carried_steer: Vec<SteerLease>,
    current_turn_steer: Vec<SteerLease>,
}
```

`carried_steer` 保存第二个检查点已领取、但尚未提交给模型的 Steer；`current_turn_steer` 保存当前 Turn 第一个检查点领取的消息及其提交状态。二者均为 LoopEngine 的运行控制数据，不改变 LoopContext 的字段设计。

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

生命周期扩展包括 `loop/before-start`、`loop/start`、`loop/stopping`、`loop/resumed`、`loop/error`、`loop/interrupt`、`loop/before-end`、`loop/end`，以及 `turn/before-start`、`turn/start`、`turn/before-end`、`turn/end`。其中 `loop/stopping` 表示内层 Turn Loop 的自然停止候选边界，不代表 Loop 已不可逆结束；扩展可在该边界提交一次性 Loop Resume 信号。若外层策略决定恢复，发布 `loop/resumed`；只有最终 Finish 后才进入 `loop/before-end` / `loop/end`。`loop/interrupt` 是通知，不能阻塞 abort 生效；`loop/status-changed` 是状态通知，不能直接修改 LoopContext。运行级必要清理独立于普通监听器是否成功。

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
| Running | 运行已开始，包含 Turn 执行、自然停止候选、Loop Resume 决策与同一 Run 恢复 |
| Interrupting | 外部 abort 已受理，正在取消与收尾 |

Status、Phase、Outcome 相互独立。正常 Finalize 保持 Running；abort 后 Finalize 保持 Interrupting；Idle 时无活动 Phase。运行错误、限制耗尽和自然完成记录为 Outcome，不增加状态。 Loop Resume 不改变生命周期状态：同一 Run 的自然停止候选、第二个 Steer 检查点和恢复准备期间仍保持 Running；只有最终 Loop End 清理完成后才进入 Idle。

### 6.2 原子迁移及运行隔离

`begin_run()` 原子检查 Idle、生成或绑定唯一 run_id、建立本次取消令牌并切换 Running。并发启动只有一个成功。发布 Running 在可执行业务开始之前。一个 Loop Run 内发生多次 Loop Resume 时，保持同一 run_id、同一取消令牌和同一累计预算，不重新 begin_run。

`abort()` 仅对当前运行生效；原子切换 Running → Interrupting，并标记停止，再触发该运行的令牌。重复 abort 返回 AlreadyInterrupting；Idle 返回 NotRunning。abort 返回表示请求已受理，不表示运行已退出。状态和令牌绑定 run_id；旧运行的句柄、延迟任务不得取消新运行。受理与完成竞争由同一控制同步边界决定。

`finish_run()` 只有运行所有者可以调用，在 Turn Finalize、Turn End、Steer Lease 处理、Loop End 必要清理及当前 Run 信号入口封闭后发布最终 Outcome 与 Idle。宿主如需把自身必要清理纳入这一边界，可注册受控运行级清理回调；否则宿主自行延后其对外 Idle，Loop 不依赖宿主状态。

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

## 8. SteerQueue 与两个消费检查点

Steer 是当前 Loop Run 期间由用户或 Runtime 注入的干预消息。SteerQueue 由 LoopEngine 在两个明确检查点消费：第一个检查点保证每次模型请求前都能合并当前可用 Steer；第二个检查点捕获最后一次模型请求之后、内层 Turn Loop 自然停止之前到达的迟到 Steer。两个检查点都属于同一个 SteerQueue，不是两个独立队列。

### 8.1 Checkpoint 1：每个 Turn 的 Model Request 前

每个 Turn 在 Context Assembly 完成后、Model Request 开始前执行第一个检查点：

```text
Context Assembly
    → Stop Check
    → 合并 carried_steer 与本次新领取 Steer
    → 按 sequence 排序
    → 写入当前 Turn 的模型请求输入
    → Stop Check
    → model:before / model:start
    → 最终请求构建与预算校验
    → Submit Model Request
```

`carried_steer` 是第二个检查点为下一 Turn 暂存的 Lease；新领取消息来自 SteerQueue。两者按原始 sequence 合并，避免边界暂存消息与新消息顺序颠倒。

Checkpoint 1 不在模型请求提交前确认消费。Model Request Handler 必须返回明确的提交事实：

- **Submitted**：模型服务已不可撤销地接受请求提交，对应 Steer Lease 可以 Ack。
- **NotSubmitted**：请求确定未提交，例如 `model:before` 失败或预算预检拒绝；Lease 必须 Nack / 归还。
- **InDoubt**：提交结果未知；Lease 标记不确定状态，不盲目重放。

模型请求已经提交后即使流式响应中断，Steer 仍视为已交付，不因响应失败而重新注入。Finalize 负责处理本 Turn 未完成的 Lease 结算。

### 8.2 Checkpoint 2：内层 Turn Loop 自然停止后的边界

第二个检查点只在以下条件全部满足时执行：

1. 当前 Turn 已完成 Finalize 和 Turn End。
2. `Can Continue Turn` 通过，但 TurnContinuationPolicy 返回 Stop，内层 Turn Loop 因此自然停止。
3. `Can Resume Loop` 硬门禁通过。
4. `loop/stopping` 自然停止候选 Hook 执行完成，并再次通过 `Can Resume Loop`。

第二个检查点领取最后一次模型请求之后到达的 Steer。它不能修改已经完成的模型请求，也不能直接调用模型；领取的 Lease 暂存到 `carried_steer`。若 LoopResumePolicy 决定 Resume，外层重新进入内层 Turn Loop；下一 Turn 在 Checkpoint 1 合并 `carried_steer` 和新消息后，才提交模型请求。

Hard Stop 不进入第二个检查点。包括 abort、内部停止请求、`max_turn` / `max_tokens` / `max_duration` 耗尽、Finalize 失败、Turn End 失败及不可恢复错误。此时未消费 Steer 必须在 Loop End 归还或交接 Host，不得静默丢弃，也不能通过 Late Steer 绕过硬停止。

### 8.3 两个检查点的时机

| Steer 到达时间 | 处理位置 | 处理方式 |
|---|---|---|
| Context Assembly 前或期间 | Checkpoint 1 | 当前 Turn 领取并注入 |
| Checkpoint 1 领取之后、模型提交之前 | 后续边界或下一 Turn | 不修改当前已构建请求；按提交事实 Ack / Nack / InDoubt |
| Model Request 期间 | 下一 Turn Checkpoint 1，或自然停止后的 Checkpoint 2 | 不修改正在执行的请求 |
| Response Parsing / Tool Execution / Finalize 期间 | 下一 Turn Checkpoint 1，或自然停止后的 Checkpoint 2 | TurnPolicy Continue 则下一 Turn 消费；自然停止则第二检查点领取 |
| `loop/stopping` Hook 期间 | Checkpoint 2 | Hook 完成并通过硬门禁后领取 |
| Checkpoint 2 收集期间 | Coordinator revision 检查 | 版本变化则重新收集与决策 |
| 当前 Run 原子 Seal 之后 | 外部 Host | 作为下一次运行的输入处理 |

### 8.4 Claim / Ack / Nack 与 Lease

SteerQueue 采用批次领取，而不是直接 `pop_all()`。领取只建立 Lease，不代表消费完成。

```rust
struct SteerLease {
    claim_id: ClaimId,
    batch_id: BatchId,
    messages: Vec<SteerMessage>,
    revision: u64,
}

enum SubmissionState {
    Submitted,
    NotSubmitted,
    InDoubt,
}

struct ModelRequestReport {
    outcome: PhaseOutcome,
    submission: SubmissionState,
}
```

- Checkpoint 1 领取的 Lease 与当前 Turn 绑定；只有 Model Request 明确 Submitted 才 Ack。
- 确定未提交时 Nack；提交结果不确定时标记 InDoubt。
- Checkpoint 2 领取的 Lease 暂存到 `carried_steer`，直到下一 Turn 的 Model Request 明确提交后才 Ack。
- Loop End 前所有 Lease 必须 Ack、Nack、标记 InDoubt 或显式交接 Host，不允许静默丢弃。

### 8.5 自然停止与入队竞争

仅执行一次 `has_pending()` 不能解决“队列为空检查后、Loop End 前新 Steer 到达”的竞态。LoopResumeCoordinator 对当前 Run 的 Steer 及其他恢复信号使用统一 ingress gate 和单调 revision。

`claim_at_boundary()` 返回信号快照及 revision；若领取了 Steer，快照携带 `steer_claim` 标识，并在策略输入中映射为 `LateSteer` 信号。策略运行期间，Coordinator 内部继续持有实际 Lease，避免快照或 Policy Future 被丢弃时丢失消息。LoopResumePolicy 返回 Finish 后，Coordinator 执行 `seal_if_unchanged(run_id, revision)`：

- **Sealed**：revision 未变化，原子封闭当前 Run 的恢复信号入口；Coordinator 将本快照中未消费的 Steer Lease 显式交还 Host，然后进入 Loop End。
- **Changed**：检查期间有新 Steer 或其他恢复信号到达，原有未决 Lease 仍由 Coordinator 保管；重新收集快照并重新调用 LoopResumePolicy。
- **HardStop**：Abort 或其他硬停止已先于边界提交生效，不得恢复。

`steer()` 不隐式 abort，也不自动启动空闲 Loop。当前 Run Seal 后到达的消息由 AgentRuntime / Host 作为下一次运行输入处理。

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

## 10. 停止、Turn 续跑与 Loop Resume

停止与续跑分为两个层级。内层 Turn Loop 判断当前 Loop 是否需要下一 Turn；外层 Loop Resume Loop 判断内层自然停止后是否需要恢复同一个 Loop Run。两个层级各自先执行硬门禁，再调用对应 Policy。Policy 只表达业务意图，不能覆盖 abort、停止请求、预算耗尽或结算失败。

### 10.1 Can Continue Turn：内层硬门禁

Turn End 后，内层 LoopEngine 首先执行 `Can Continue Turn`，判断是否具备开启下一 Turn 的条件。至少检查：

- 当前 Loop Run 仍处于 Running，且没有 abort 或内部停止请求。
- 当前 Turn 已完成，TurnOutcome 允许继续。
- Finalize 与 Turn End 均成功，必要结算和 Turn 级资源关闭已完成。
- `max_turn`、`max_tokens`、`max_duration` 等硬限制未阻止继续。
- 没有其他不可恢复错误或运行级退出条件。

任一条件不满足，返回 Hard Stop，退出内层 Turn Loop；不调用 TurnContinuationPolicy，也不进入外层第二个 Steer 检查点。Can Continue Turn 由 LoopEngine 实现，策略不能覆盖硬约束。

### 10.2 TurnContinuationPolicy：是否需要下一 Turn

只有 Can Continue Turn 返回 Yes，才调用 `TurnContinuationPolicy::decide`，判断当前 Loop 是否有必要开启下一 Turn。

默认策略可依据：

- 工具结果是否需要再次提交模型处理。
- 当前模型响应是否完成当前任务，还是仍有明确的模型后续工作。
- 插件或当前 Turn 的运行策略是否明确请求下一 Turn。
- 是否存在其他本轮有效的模型后续处理事实。

TurnContinuationPolicy 不读取或消费 SteerQueue。Steer 的到达不由 TurnPolicy 处理：若 TurnPolicy 返回 Continue，下一 Turn 的 Checkpoint 1 会领取；若返回 Stop，则由外层第二个检查点捕获自然停止边界上的迟到 Steer。

### 10.3 Can Resume Loop：外层硬门禁

TurnContinuationPolicy 返回 Stop 后，内层 Turn Loop 返回 `NaturalStop`。此时不代表 Loop 已结束。外层先执行 `Can Resume Loop`，判断是否允许恢复同一个 Loop Run。至少检查：

- 当前 Run 仍处于 Running，没有 abort 或内部停止请求。
- 最后一 Turn 的 Finalize 和 Turn End 成功。
- 没有达到 `max_turn`、`max_tokens`、`max_duration` 等硬限制。
- 没有致命错误、结算失败或其他不可恢复退出条件。
- 当前 Run 的控制和恢复信号入口仍然有效。

任一条件不满足，直接 Hard Stop / Loop End，不进入第二个 Steer 检查点，也不调用 LoopResumePolicy。Loop Resume 不重置 RunId、预算或累计统计。

### 10.4 LoopResumeCoordinator 与 LoopResumePolicy

通过 Can Resume Loop 后，由 LoopResumeCoordinator 在自然停止边界收集恢复信号，包括第二个检查点领取的 Late Steer，以及未来可能增加的 Plugin Resume / External Resume 等信号。Coordinator 负责队列消费、Lease、revision 和边界封闭；Policy 不直接读取或消费 SteerQueue。

```rust
enum LoopResumeDecision {
    Resume { reasons: Vec<LoopResumeReason> },
    Finish,
}

#[async_trait]
trait LoopResumePolicy: Send + Sync {
    async fn decide(
        &self,
        input: LoopResumeInput,
    ) -> Result<LoopResumeDecision, LoopError>;
}
```

- **Resume**：先通过 LoopControl 的 Run 级同步边界确认当前仍可恢复；随后将 Steer Lease 暂存到 `carried_steer`，并确认其他已接受恢复信号的来源级消费状态，外层重新进入内层 Turn Loop。
- **Finish**：Coordinator 按 snapshot revision 原子 Seal；若返回 Changed，重新收集信号并重新决策；只有 Sealed 才进入 Loop End。快照中已领取但未使用的 Lease 必须交还 Host，不能因 Finish 而丢失。

默认策略可以在存在有效 Late Steer 或明确 Loop Resume 信号时返回 Resume，否则 Finish。未来新增信号源不需要修改 Phase Pipeline，但必须接入统一 ingress gate 和 revision。

### 10.5 外层恢复边界的顺序

```text
Inner Turn Loop → NaturalStop
    → Can Resume Loop
    → loop/stopping
    → Recheck Can Resume Loop
    → Steer Checkpoint 2 / Collect Resume Signals
    → LoopResumePolicy
        ├─ Resume → Commit Resume → 暂存 Lease → loop/resumed → Outer While
        └─ Finish → Atomic Seal
                       ├─ Changed → 重新收集与决策
                       └─ Sealed → Loop End
```

`loop/stopping` 只在自然停止候选时触发一次，允许扩展提交一次性恢复信号；Hook 之后必须重新检查硬门禁。LoopResumePolicy 的异步决策期间若发生 Abort，最终 Resume 提交必须通过 LoopControl 的 Run 级同步边界再次验证，不能在 Interrupting 状态下恢复。

### 10.6 外层 Resume 与外部 Followup 的区别

| 对比 | Loop Resume | 外部 Followup |
|---|---|---|
| 所属模块 | LoopEngine | AgentRuntime / Host |
| 发生时机 | 当前 Loop 尚未最终结束 | 当前 Loop 已完成 Loop End |
| RunId | 保持不变 | 创建新的 RunId |
| LoopContext | 保留 | 按新 Run 初始化 |
| 累计预算 | 不重置 | 新 Run 按宿主策略初始化 |
| 决策者 | LoopResumePolicy | 外部 AgentRuntime |

LoopEngine 不维护 FollowupQueue，也不负责消费外部 Followup。

### 10.7 取消与退出

内部停止不会默认取消正在等待的业务操作，因此不能保证立即退出；需要立即打断时调用 abort。模型、工具及耗时 Hook 应遵守取消协议，所有等待应具有可取消或有界退出能力。正常取消不通过直接销毁整个运行 Future 实现。Abort 优先于 Resume；一旦进入 Interrupting，外层恢复循环必须退出并进入统一 Loop End。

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

所有已开启 Turn（包括初始化部分失败）均建立结算义务。Finalize 归并已接收模型响应、工具结果、用量、当前 Turn Steer Lease 提交事实及 Turn 退出原因。结算以唯一 turn_id 及请求事实为依据，具备幂等语义，避免重复统计。部分归并失败应保留已知数据与错误，禁止续跑，而非伪造已完成结果。

| 限制 | V4 语义 |
|---|---|
| `max_turn` | 一个 Loop Run 内最多提交的逻辑模型请求次数；零或耗尽时禁止发起；失败/中断的已提交请求也计数；Loop Resume 不重置计数 |
| `max_tokens` | 默认累计实际输入与输出 Token，含已知重试用量；Finalize 事后检查，达到或超过时停止下一轮 |
| `max_tool_calls` | 可选扩展，计量口径及硬限制策略待定义 |
| `max_duration` | 可选扩展，是否包含用户等待及实时截止策略待定义 |
| 自定义限制 | 可由扩展读取 LoopContext 并设置停止请求 |

`max_tokens` 默认是结算阈值，不承诺绝对硬上限；单次请求可能超额。请求前已知预算耗尽时禁止请求。如需硬上限，需额外实现输入估算、输出上限、重试及提供商计量约束；未知 Usage 不等同于零，默认保守停止后续模型请求（新增建议，可配置）。核心限制字段不得由普通扩展随意回退；Finalize 后置扩展与 Turn End 后必须复核，下一次请求前仍检查。

`max_turn` 达到最后一轮时，默认仍允许该轮解析、工具执行和结算，不再开始下一次模型请求。若需要保证最后一轮生成自然语言答复，应另行制定模型/工具策略，不属于 Loop 保证。

Finalize 使用独立清理预算，前置插件失败不能阻止核心结算，后置错误不能跳过 Turn End。这里的“强制”指所有受控退出路径必尝试执行，不保证进程崩溃、不可恢复 panic、强行销毁 Future 或资源耗尽时一定成功。Loop End 负责运行级资源清理、未消费 Steer Lease 的归还或交接、当前 Run 信号入口封闭与最终状态发布，不重复归并 Turn。

## 12. Rust 核心接口及调度骨架

以下均为便于评审的 Rust 风格伪代码，省略实现细节及部分类型；Tokio、async_trait、watch、CancellationToken 为参考实现，不是强制架构依赖。V4.1 保留 V4.0 的 PhaseExecutor、Finalize 和 Tool Executor 边界，在此基础上增加双层循环、两个 Steer 检查点及两个独立续跑策略。

### 12.1 基础类型与控制

```rust
#[derive(Clone, Copy, Debug, PartialEq, Eq, Hash)]
enum LoopPhase {
    ContextAssembly,
    ModelRequest,
    ResponseParsing,
    ToolExecution,
    Finalize,
}

#[derive(Clone, Copy, Debug, PartialEq, Eq)]
enum LoopStatus {
    Idle,
    Running,
    Interrupting,
}

enum AbortResult {
    Accepted,
    AlreadyInterrupting,
    NotRunning,
    StaleRun,
}

enum PhaseOutcome {
    Completed,
    Stopped,
    Interrupted,
    Failed(LoopError),
}

enum TurnOutcome {
    Completed,
    Stopped(StopReason),
    Interrupted,
    Failed(LoopError),
}

enum LoopOutcome {
    Completed,
    Interrupted,
    Stopped(StopReason),
    Failed(LoopError),
}

enum TurnLoopExit {
    NaturalStop(TurnReport),
    HardStop {
        reason: StopReason,
        last_turn: Option<TurnReport>,
    },
    Failed {
        error: LoopError,
        last_turn: Option<TurnReport>,
    },
}

enum LoopExit {
    Completed {
        handed_off_steer: Vec<UnconsumedSteer>,
    },
    HardStopped {
        reason: StopReason,
        last_turn: Option<TurnReport>,
    },
    Interrupted,
    Failed {
        error: LoopError,
        last_turn: Option<TurnReport>,
    },
}

enum TurnContinuationDecision {
    Continue {
        reasons: Vec<TurnContinueReason>,
    },
    Stop,
}

enum LoopResumeDecision {
    Resume {
        reasons: Vec<LoopResumeReason>,
    },
    Finish,
}

enum ResumeCommit {
    Committed,
    Rejected(StopReason),
}

enum StopReason {
    Abort,
    Requested,
    MaxTurnReached,
    MaxTokensReached,
    MaxDurationReached,
    FinalizeFailed,
    Custom(String),
}

// RunControl、LoopContext、TurnReport 的具体字段本版不展开。
```

### 12.2 LoopControl

```rust
impl LoopControl {
    fn begin_run(
        &self,
        run_id: RunId,
    ) -> Result<RunGuard, LoopError>;

    fn abort(
        &self,
        run_id: RunId,
    ) -> AbortResult;

    fn request_stop(
        &self,
        run_id: RunId,
        reason: StopReason,
    );

    fn should_stop(
        &self,
        run_id: RunId,
    ) -> bool;

    fn status(&self) -> LoopStatus;

    fn status_for(
        &self,
        run_id: RunId,
    ) -> LoopStatus;

    fn subscribe_status(
        &self,
    ) -> StatusReceiver;

    // Resume 提交前再次验证当前 Run 仍处于 Running。
    fn try_commit_resume(
        &self,
        run_id: RunId,
    ) -> Result<ResumeCommit, LoopError>;

    fn finish_run(
        &self,
        guard: RunGuard,
        report: RunReport,
    );
}
```

RunReport 保存主 Outcome、附加错误、未消费 Lease 处理结果和必要退出事实。RunGuard 代表单运行资格，不应在 Drop 中直接宣布异步清理完成。宿主应持有运行任务，协作取消并等待退出。Loop Resume 不调用 `begin_run()`，也不创建新的 RunGuard。

### 12.3 两级 Policy 接口

```rust
struct TurnContinuationInput {
    turn_report: TurnReport,
    facts: TurnContinuationFacts,
}

struct TurnContinuationFacts {
    tool_results_require_followup: bool,
    explicit_turn_continue: bool,
    response_requires_recovery: bool,
}

enum TurnContinueReason {
    ToolResultsRequireFollowup,
    PluginRequested,
    ResponseRecovery,
}

enum LoopResumeReason {
    LateSteer,
    PluginRequested,
    ExternalResume,
    DeferredWork,
    Custom(String),
}

struct LoopResumeSignal {
    signal_id: SignalId,
    reason: LoopResumeReason,
    revision: u64,
}

#[async_trait]
trait TurnContinuationPolicy: Send + Sync {
    async fn decide(
        &self,
        input: TurnContinuationInput,
    ) -> Result<TurnContinuationDecision, LoopError>;
}

struct LoopResumeInput {
    run_id: RunId,
    last_turn: TurnReport,
    signals: Vec<LoopResumeSignal>,
    revision: u64,
}

#[async_trait]
trait LoopResumePolicy: Send + Sync {
    async fn decide(
        &self,
        input: LoopResumeInput,
    ) -> Result<LoopResumeDecision, LoopError>;
}
```

TurnContinuationPolicy 不读取 SteerQueue，只决定当前 Loop 是否需要下一 Turn。LoopResumePolicy 不执行 Turn Phase，也不拥有队列消费权限；它只读取 LoopResumeCoordinator 提供的信号快照。两个 Policy 都不能覆盖硬停止条件。

### 12.4 阶段与扩展接口

```rust
#[async_trait]
trait PhaseHandler: Send + Sync {
    async fn execute(
        &self,
        ctx: &mut LoopContext,
        scope: &PhaseScope,
    ) -> Result<PhaseOutcome, LoopError>;
}

#[async_trait]
trait WaterfallHook: Send + Sync {
    async fn apply(
        &self,
        ctx: &mut LoopContext,
        meta: &PhaseMeta,
    ) -> Result<(), LoopError>;
}

#[async_trait]
trait LifecycleListener: Send + Sync {
    async fn on_event(
        &self,
        ctx: &mut LoopContext,
        event: &LoopEvent,
    ) -> Result<(), LoopError>;
}

type PhaseHandlers = HashMap<LoopPhase, Arc<dyn PhaseHandler>>;

enum PhaseExecutionMode {
    Normal,
    Mandatory,
}
```

PhaseExecutor 的普通阶段执行与 Finalize 执行协议如下。Model Request 额外返回明确的提交状态，以支持 Steer Lease 的 Ack / Nack / InDoubt。

```rust
async fn execute_normal(
    &self,
    phase: LoopPhase,
    ctx: &mut LoopContext,
) -> PhaseOutcome {
    let execution = async {
        self.hooks.before(phase, ctx).await?;
        self.events.start(phase, ctx).await?;

        if should_stop(ctx) {
            return Ok(stop_phase_outcome(ctx));
        }

        self.handlers[&phase]
            .execute(ctx, &normal_scope(ctx))
            .await
    }.await;

    let outcome = classify_phase(execution);
    let after = self.hooks.after(phase, ctx, &outcome).await;
    let end = self.events.end(phase, ctx, &outcome, &after).await;

    merge_phase_results(outcome, after, end)
}

async fn execute_finalize(
    &self,
    ctx: &mut LoopContext,
    outcome: &TurnOutcome,
    current_turn_steer: &mut Vec<SteerLease>,
) -> FinalizeReport {
    // 独立清理作用域；不能被普通业务 CancellationToken 跳过。
    let cleanup = cleanup_scope();

    let before = self.hooks
        .before_finalize(ctx, outcome, &cleanup)
        .await;

    let start = self.events
        .start_finalize(ctx, outcome, &cleanup)
        .await;

    // 前置插件失败不能阻止核心结算尝试。
    let core = self.finalize_handler
        .execute(
            ctx,
            outcome,
            current_turn_steer,
            &cleanup.core_scope(),
        )
        .await;

    let after = self.hooks
        .after_finalize(ctx, &core, &cleanup)
        .await;

    let end = self.events
        .end_finalize(ctx, &core, &after, &cleanup)
        .await;

    let limits = recheck_limits(ctx);

    merge_finalize_results(before, start, core, after, end, limits)
}
```

Model Request 的特殊执行接口应返回 `ModelRequestReport`，其中包含 PhaseOutcome 和 `SubmissionState`。只有明确 Submitted 才能 Ack 当前 Turn 的 Steer Lease；NotSubmitted 必须 Nack；InDoubt 必须保留不确定状态。不能仅根据 Handler 的 `Result::is_ok()` 推断提交成功。

Finalize 的清理预算必须实际实现为有界执行；不能只创建一个 CancellationToken 却没有超时监督。核心结算错误、前置扩展错误和后置扩展错误分别归集。

PhaseScope 提供当前运行的控制句柄和适用取消令牌；Finalize 使用独立清理令牌。TurnOutcome 作为 Finalize 的元数据提供，不必展开 LoopContext 字段。PhaseOutcome 与 Result 的错误都通过统一分类函数处理，保留真实失败与中断区别。

### 12.5 SteerQueue 与 LoopResumeCoordinator

```rust
struct SteerLease {
    claim_id: ClaimId,
    batch_id: BatchId,
    messages: Vec<SteerMessage>,
    revision: u64,
}

struct LoopResumeSnapshot {
    run_id: RunId,
    revision: u64,
    steer_claim: Option<ClaimId>,
    signals: Vec<LoopResumeSignal>,
}

enum UnconsumedSteer {
    Queued(SteerMessage),
    Leased(SteerLease),
}

enum SealResult {
    Sealed {
        handed_off: Vec<UnconsumedSteer>,
    },
    Changed,
    HardStop(StopReason),
}

enum SubmissionState {
    Submitted,
    NotSubmitted,
    InDoubt,
}

trait SteerQueue: Send + Sync {
    // Checkpoint 1：每个 Turn 的 Model Request 前领取。
    fn claim_for_turn(
        &self,
        run_id: RunId,
        turn_id: TurnId,
    ) -> Result<Option<SteerLease>, SteerError>;

    // Checkpoint 2：内层 Turn Loop 自然停止后的边界领取。
    fn claim_at_boundary(
        &self,
        run_id: RunId,
    ) -> Result<LoopResumeSnapshot, SteerError>;

    fn ack(
        &self,
        lease: SteerLease,
    ) -> Result<(), SteerError>;

    fn nack(
        &self,
        lease: SteerLease,
    ) -> Result<(), SteerError>;

    fn mark_in_doubt(
        &self,
        lease: SteerLease,
    ) -> Result<(), SteerError>;

    // Finish 时原子封闭入口，并将本快照中未消费的 Lease 交还 Host。
    fn seal_if_unchanged(
        &self,
        run_id: RunId,
        revision: u64,
    ) -> Result<SealResult, SteerError>;

    fn close_run_and_drain(
        &self,
        run_id: RunId,
    ) -> Result<Vec<UnconsumedSteer>, SteerError>;
}

struct LoopResumeCoordinator {
    steer_queue: Arc<dyn SteerQueue>,
    // 其他 Loop Resume Signal Source 必须共享同一 ingress gate 与 revision。
}

impl LoopResumeCoordinator {
    async fn collect_at_boundary(
        &self,
        run_id: RunId,
    ) -> Result<LoopResumeSnapshot, LoopError>;

    fn try_finish_boundary(
        &self,
        run_id: RunId,
        revision: u64,
    ) -> Result<SealResult, LoopError>;

    // Resume 成功提交后，将已领取 Steer Lease 转交 RunExecutionState，
    // 并确认本次被接受的其他恢复信号。
    fn commit_resume_signals(
        &self,
        snapshot: LoopResumeSnapshot,
    ) -> Result<Vec<SteerLease>, LoopError>;

    fn close_run_and_drain(
        &self,
        run_id: RunId,
    ) -> Result<Vec<UnconsumedSteer>, LoopError>;
}
```

Coordinator 负责第二检查点的信号收集、Steer Lease、revision 和原子 Seal。边界快照只暴露 claim 标识与信号事实，实际 Lease 暂由 Coordinator 持有；Resume 提交成功后才转交 RunExecutionState，Finish 时交还 Host；Policy 只做决策。若 Policy 出错、Abort 先受理或运行提前退出，Loop End 仍能从 Coordinator 取回尚未提交的 Lease。所有已注册的 Loop Resume 信号源必须共享统一的接收门和 revision，或提供等价的线性化协议。Abort 与 Resume / Finish 提交也必须在 Run 级同步边界上协调，不能持锁 await。

### 12.6 Turn Pipeline：每个 Turn 的第一个 Steer 检查点

```rust
const TURN_PIPELINE: [LoopPhase; 4] = [
    LoopPhase::ContextAssembly,
    LoopPhase::ModelRequest,
    LoopPhase::ResponseParsing,
    LoopPhase::ToolExecution,
];

async fn execute_turn_pipeline(
    &self,
    run: &mut RunExecutionState,
    turn_id: TurnId,
) -> TurnOutcome {
    // 1. Context Assembly
    let context_result = self.executor
        .execute_normal(
            LoopPhase::ContextAssembly,
            &mut run.ctx,
        )
        .await;

    if !context_result.is_completed() {
        return context_result.into_turn_outcome();
    }

    if self.control.should_stop(run.run_id) {
        return stop_turn_outcome(&run.ctx);
    }

    // 2. Checkpoint 1：合并第二检查点暂存 Lease 与本 Turn 新领取消息。
    let fresh = match self.steer_queue
        .claim_for_turn(run.run_id, turn_id)
    {
        Ok(value) => value,
        Err(err) => return TurnOutcome::Failed(err.into()),
    };

    run.current_turn_steer = merge_steer_leases_in_sequence_order(
        std::mem::take(&mut run.carried_steer),
        fresh,
    );

    if self.control.should_stop(run.run_id) {
        return TurnOutcome::Stopped(StopReason::Requested);
    }

    // 3. Model Request：Handler 返回明确的请求提交事实。
    let model_result = self.executor
        .execute_model_request_with_steer(
            &mut run.ctx,
            &run.current_turn_steer,
        )
        .await;

    reconcile_steer_leases_with_submission(
        &self.steer_queue,
        &mut run.current_turn_steer,
        model_result.submission_state(),
    );

    if !model_result.is_completed() {
        return model_result.into_turn_outcome();
    }

    if self.control.should_stop(run.run_id) {
        return stop_turn_outcome(&run.ctx);
    }

    // 4. Response Parsing
    let parsing = self.executor
        .execute_normal(
            LoopPhase::ResponseParsing,
            &mut run.ctx,
        )
        .await;

    if !parsing.is_completed() {
        return parsing.into_turn_outcome();
    }

    if self.control.should_stop(run.run_id) {
        return stop_turn_outcome(&run.ctx);
    }

    // 5. Tool Execution
    self.executor
        .execute_normal(
            LoopPhase::ToolExecution,
            &mut run.ctx,
        )
        .await
        .into_turn_outcome()
}
```

上述代码展示逻辑顺序。`ModelRequestReport::submission_state()` 返回模型服务明确提供的提交事实。实际实现应将 Model Request 的 `model:before`、`model/start`、预算预检和提交边界纳入同一个提交事实协议。若前置 Hook 失败、预算预检拒绝或请求确定未提交，Steer Lease 不能 Ack；提交结果未知时标记 InDoubt。`Result::is_ok()` 不能代替模型服务的明确提交事实。

### 12.7 单个 Turn 与内层 Turn Loop

```rust
async fn run_turn(
    &self,
    run: &mut RunExecutionState,
) -> TurnReport {
    // 先建立 Turn 标识和结算义务。
    let turn = self.lifecycle.open_turn(run.run_id);

    let outcome = match self.lifecycle
        .start_turn(&turn)
        .await
    {
        Ok(()) => self.execute_turn_pipeline(run, turn.id()).await,
        Err(err) => TurnOutcome::Failed(err),
    };

    // 唯一 Turn 结算入口；未提交请求的当前 Turn Lease 在此归还/标记。
    let finalized = self.executor
        .execute_finalize(
            &mut run.ctx,
            &outcome,
            &mut run.current_turn_steer,
        )
        .await;

    // Finalize 失败也尝试 Turn End，不能提前 ?。
    let ended = self.lifecycle
        .end_turn(&turn, &finalized)
        .await;

    merge_turn_report(outcome, finalized, ended)
}

async fn run_turn_loop(
    &self,
    run: &mut RunExecutionState,
) -> TurnLoopExit {
    // 内层 while：同一个 Loop Run 中连续执行 Turn。
    loop {
        if let Err(reason) = self.check_can_start_turn(run) {
            return TurnLoopExit::HardStop {
                reason,
                last_turn: run.last_turn_report(),
            };
        }

        let report = self.run_turn(run).await;

        // Can Continue Turn：硬门禁。
        if !self.can_continue_turn(run, &report) {
            return TurnLoopExit::HardStop {
                reason: report.stop_reason(),
                last_turn: Some(report),
            };
        }

        // TurnContinuationPolicy：只决定是否需要下一 Turn。
        match self.turn_policy.decide(
            self.build_turn_continuation_input(&report),
        ).await {
            Ok(TurnContinuationDecision::Continue { .. }) => continue,

            Ok(TurnContinuationDecision::Stop) => {
                return TurnLoopExit::NaturalStop(report);
            }

            Err(err) => {
                return TurnLoopExit::Failed {
                    error: err,
                    last_turn: Some(report),
                };
            }
        }
    }
}
```

`check_can_start_turn()` 应返回具体阻止原因（Abort、内部停止、max_turn、max_tokens、max_duration 等），不能把不同硬停止原因统一误报为 TurnLimitReached。若 TurnContinuationPolicy 返回 Stop，内层循环返回 NaturalStop，由外层决定是否恢复；若硬门禁失败，则返回 HardStop，外层不得执行第二个 Steer 检查点。

### 12.8 外层 Loop Resume Loop

```rust
async fn run(
    &self,
    run_id: RunId,
    ctx: &mut LoopContext,
) -> Result<RunReport, LoopStartError> {
    // begin_run 失败时，不触碰其他活动 Run。
    let guard = self.control.begin_run(run_id)?;
    let mut run = RunExecutionState::new(run_id, ctx);

    // begin_run 之后所有受控退出路径都汇聚到 Loop End。
    let execution = async {
        self.lifecycle.start_loop(&mut run.ctx).await?;

        // 外层 while：同一 RunId 的 Loop Resume Loop。
        'resume: loop {
            match self.run_turn_loop(&mut run).await {
                TurnLoopExit::HardStop { reason, last_turn } => {
                    break 'resume Ok(LoopExit::HardStopped {
                        reason,
                        last_turn,
                    });
                }

                TurnLoopExit::Failed { error, last_turn } => {
                    break 'resume Ok(LoopExit::Failed {
                        error,
                        last_turn,
                    });
                }

                TurnLoopExit::NaturalStop(last_turn) => {
                    // 外层硬门禁：不通过则不触发第二个 Steer 检查点。
                    if !self.can_resume_loop(&run, &last_turn) {
                        break 'resume Ok(LoopExit::HardStopped {
                            reason: last_turn.stop_reason(),
                            last_turn: Some(last_turn),
                        });
                    }

                    // 自然停止候选 Hook，只执行一次；可提交一次性 Resume Signal。
                    if let Err(err) = self.lifecycle
                        .stopping(&mut run.ctx)
                        .await
                    {
                        break 'resume Ok(LoopExit::Failed {
                            error: err,
                            last_turn: Some(last_turn),
                        });
                    }

                    // Hook 可能触发 abort 或预算变化，必须重新检查。
                    if !self.can_resume_loop(&run, &last_turn) {
                        break 'resume Ok(LoopExit::HardStopped {
                            reason: last_turn.stop_reason(),
                            last_turn: Some(last_turn),
                        });
                    }

                    // 边界内若 revision 改变，重新收集并重新决策。
                    loop {
                        let snapshot = match self.resume_coordinator
                            .collect_at_boundary(run_id)
                            .await
                        {
                            Ok(snapshot) => snapshot,
                            Err(err) => {
                                break 'resume Ok(LoopExit::Failed {
                                    error: err,
                                    last_turn: Some(last_turn),
                                });
                            }
                        };

                        let decision = match self.loop_resume_policy
                            .decide(
                                self.build_loop_resume_input(
                                    &last_turn,
                                    &snapshot,
                                ),
                            )
                            .await
                        {
                            Ok(decision) => decision,
                            Err(err) => {
                                break 'resume Ok(LoopExit::Failed {
                                    error: err,
                                    last_turn: Some(last_turn),
                                });
                            }
                        };

                        match decision {
                            LoopResumeDecision::Resume { .. } => {
                                // 与 abort 使用同一 Run 级同步边界再次验证。
                                match self.control.try_commit_resume(run_id)? {
                                    ResumeCommit::Committed => {}
                                    ResumeCommit::Rejected(reason) => {
                                        // Coordinator 仍持有本次边界 Lease，Loop End 会统一交还 Host。
                                        break 'resume Ok(LoopExit::HardStopped {
                                            reason,
                                            last_turn: Some(last_turn),
                                        });
                                    }
                                }

                                // 成功提交 Resume 后，Coordinator 才转交 Lease 并确认来源信号。
                                let carried = self.resume_coordinator
                                    .commit_resume_signals(snapshot)?;
                                run.carried_steer.extend(carried);

                                if let Err(err) = self.lifecycle
                                    .resumed(&mut run.ctx)
                                    .await
                                {
                                    break 'resume Ok(LoopExit::Failed {
                                        error: err,
                                        last_turn: Some(last_turn),
                                    });
                                }

                                continue 'resume;
                            }

                            LoopResumeDecision::Finish => {
                                match self.resume_coordinator
                                    .try_finish_boundary(
                                        run_id,
                                        snapshot.revision,
                                    )
                                {
                                    Ok(SealResult::Sealed { handed_off }) => {
                                        break 'resume Ok(LoopExit::Completed {
                                            handed_off_steer: handed_off,
                                        });
                                    }

                                    Ok(SealResult::Changed) => {
                                        // 新 Steer / Resume Signal 到达，重新收集。
                                        continue;
                                    }

                                    Ok(SealResult::HardStop(reason)) => {
                                        break 'resume Ok(LoopExit::HardStopped {
                                            reason,
                                            last_turn: Some(last_turn),
                                        });
                                    }

                                    Err(err) => {
                                        break 'resume Ok(LoopExit::Failed {
                                            error: err,
                                            last_turn: Some(last_turn),
                                        });
                                    }
                                }
                            }
                        }
                    }
                }
            }
        }
    }.await;

    // Loop End：封闭入口、归还或交接未消费 Lease，再完成运行级清理。
    let unconsumed = self.resume_coordinator
        .close_run_and_drain(run_id);

    let cleanup = self.lifecycle
        .end_loop(&mut run)
        .await;

    let report = merge_loop_report(
        execution,
        cleanup,
        unconsumed,
        run.take_unconsumed_steer(),
    );

    self.control.finish_run(guard, report.clone());
    Ok(report)
}
```

`LoopResumePolicy::Finish` 后必须执行 revision 校验和原子 Seal，不能只检查队列为空后直接退出。`SealResult::Changed` 必须重新收集信号并重新决策。若 `try_commit_resume()` 发现 Abort 已先受理，则不得恢复；已领取 Lease 在 Loop End 统一归还或交接。实际 Rust 实现需根据具体错误类型调整标签和结果类型，并确保没有 `?` 提前跳过 Loop End。

### 12.9 Loop 级硬门禁

```rust
fn can_continue_turn(
    &self,
    run: &RunExecutionState,
    report: &TurnReport,
) -> bool {
    self.control.status_for(run.run_id) == LoopStatus::Running
        && !self.control.should_stop(run.run_id)
        && report.turn_completed()
        && report.finalize_succeeded()
        && report.turn_end_succeeded()
        && !runtime_limits_exhausted(&run.ctx)
}

fn can_resume_loop(
    &self,
    run: &RunExecutionState,
    last_turn: &TurnReport,
) -> bool {
    self.control.status_for(run.run_id) == LoopStatus::Running
        && !self.control.should_stop(run.run_id)
        && last_turn.finalize_succeeded()
        && last_turn.turn_end_succeeded()
        && !runtime_limits_exhausted(&run.ctx)
        && !run.has_fatal_error()
}
```

Can Continue Turn 和 Can Resume Loop 是两个独立硬门禁。前者决定是否允许开启下一 Turn；后者决定自然停止后是否允许进入恢复边界。Late Steer 不能绕过任何一个硬门禁。

### 12.10 Finalize 核心业务

```rust
async fn finalize_turn(
    ctx: &mut LoopContext,
    outcome: &TurnOutcome,
    current_turn_steer: &mut Vec<SteerLease>,
) -> Result<(), LoopError> {
    // 每项独立归并并保留错误，避免一项失败阻止其他必要结算。
    let data = merge_known_turn_data_once(ctx, outcome);
    let usage = account_usage_once(ctx);
    let steer = settle_steer_claims(current_turn_steer).await;
    let limits = check_and_request_stop(ctx);

    merge_errors(data, usage, steer, limits)
}
```

Finalize 只归并 LoopContext 与本轮控制事实，不调用 Session Service，不执行外部持久化。Steer Lease 的结算只确认其模型提交状态，不改变 Steer 消息的业务内容。

### 12.11 Tool Executor 边界

```rust
async fn execute_batch(
    &self,
    calls: Vec<ToolCall>,
    scope: ToolScope,
    token: CancellationToken,
) -> Vec<ToolExecutionResult> {
    let mut slots = result_slots(&calls);
    let mut jobs = self.scheduler.submit_batch(calls, scope, token);

    while let Some((index, result)) = jobs.next().await {
        slots.record(index, result);
    }

    slots.finish_in_original_order()
}
```

调度器必须将任务取消、失败、panic 或结果未知转换为对应结果槽位；取消期限后不得无限等待 jobs。等待用户反馈的工具持有并发 Permit，直到工具退出。上述执行边界不要求 Loop 订阅外部用户交互事件。

## 13. 工程结构（建议）

```text
agent-loop/
├── Cargo.toml
└── src/
    ├── lib.rs
    ├── engine.rs                  # 外层 Loop Resume Loop
    ├── turn_loop.rs               # 内层 Turn Loop
    ├── run_state.rs               # RunExecutionState / carried Steer Lease
    ├── context.rs
    ├── control.rs
    ├── handle.rs
    ├── status.rs
    ├── outcome.rs
    ├── continuation/
    │   ├── mod.rs
    │   ├── turn_policy.rs
    │   └── loop_resume_policy.rs
    ├── resume/
    │   ├── mod.rs
    │   ├── coordinator.rs
    │   └── signal.rs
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
        ├── queue.rs
        ├── lease.rs
        └── boundary.rs
```

目录是逻辑划分，不强制所有文件独立。Session Service、Tool Executor、ActionService 与 AgentRuntime 属于外部组件；Loop crate 仅依赖必要端口或通用接口，不包含 Action Registry、Pending Tracker、AgentStatus 或外部 Followup Dispatcher。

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
| T27 | Can Continue Turn 硬门禁不通过 | 不调用 TurnContinuationPolicy，不进入第二个 Steer 检查点，直接 Loop End |
| T28 | TurnContinuationPolicy 返回 Stop | 内层返回 NaturalStop；外层执行 Can Resume Loop、loop/stopping 和二次硬门禁；硬停止不可被 Hook 或 LoopResumePolicy 覆盖 |
| T29 | TurnContinuationPolicy 返回 Stop | 内层 Turn Loop 返回 NaturalStop，外层才进入 Can Resume Loop |
| T30 | TurnContinuationPolicy 返回 Continue | 直接开始下一 Turn，不执行第二个 Steer 检查点 |
| T31 | 每个 Turn 的 Checkpoint 1 | Context Assembly 后、Model Request 前领取并合并 Steer |
| T32 | Model Request 期间有 Steer 到达且 TurnPolicy Continue | 新消息由下一 Turn 的 Checkpoint 1 消费 |
| T33 | 最后一次模型请求后有 Steer 且 TurnPolicy Stop | 通过 Can Resume Loop 后由 Checkpoint 2 领取 |
| T34 | Checkpoint 2 领取后 Resume | Lease 暂存并在下一 Turn Checkpoint 1 合并，模型提交后 Ack |
| T35 | abort / max_turn / max_tokens / Finalize 失败后有 LateSteer | Hard Stop 优先，不执行 Checkpoint 2，不恢复 |
| T36 | LoopResumePolicy 返回 Finish 且 revision 未变化 | 原子 Seal 成功后 Loop End |
| T37 | Seal 期间新 Steer 或 Resume Signal 到达 | 返回 Changed，重新收集快照并重新决策 |
| T38 | Resume 多次发生 | RunId、LoopContext、CancellationToken、累计预算和统计保持不变 |
| T39 | Loop End 后 AgentRuntime 存在 Followup | Host 创建新 Loop Run，使用新的 RunId；不属于 Loop Resume |
| T40 | `loop/stopping` / `loop/resumed` 生命周期事件 | stopping 只在自然停止候选触发；成功恢复后发布 resumed |
| T41 | LoopResumePolicy / Coordinator 在第二检查点后失败 | 未提交 Lease 仍由 Coordinator 持有，Loop End 交还 Host，不丢消息 |
| T42 | Abort 在 Resume 决策后、Resume 提交前获胜 | try_commit_resume 拒绝恢复；不发布 loop/resumed；Lease 在 Loop End 交还 |

## 15. 文档级审查结论与待细化事项

### 15.1 V4.0 基线保留情况

| V4.0 设计内容 | V4.1 处理 |
|---|---|
| 四个普通 Phase + 一个强制 Finalize | 保留 |
| 20 个标准阶段扩展点 | 保留 |
| Waterfall / Lifecycle Event / Telemetry Event 语义 | 保留，并增加 `loop/resumed` |
| 三个 Loop 生命周期状态 | 保留 |
| LoopContext 单一写入者与工具局部上下文 | 保留 |
| Session Service 仅由 Context Assembly 调用 | 保留 |
| Tool Executor 有界并发与结果有序归集 | 保留 |
| 工具等待反馈期间保留执行并发额度 | 保留 |
| Finalize 唯一结算入口 | 保留 |
| max_turn / max_tokens / max_duration 约束 | 保留 |
| Can Continue 硬门禁与策略决策分离 | 保留并拆为两级 |

### 15.2 V4.1 增量设计

| 增量项 | 修改内容 |
|---|---|
| 双层循环 | 新增外层 Loop Resume Loop 和内层 Turn Loop |
| Resume Cycle | 明确同一个 Loop Run 可包含多个内层 Turn Loop 执行周期 |
| Steer Checkpoint 1 | 每个 Turn 的 Model Request 前消费 Steer |
| Steer Checkpoint 2 | 内层 Turn Loop 自然停止后再次领取迟到 Steer |
| carried_steer | 将第二检查点领取的 Lease 暂存到下一 Turn |
| 两级策略 | ContinuationPolicy 拆为 TurnContinuationPolicy 与 LoopResumePolicy |
| LoopResumeCoordinator | 负责第二检查点信号收集、Lease、revision 和原子 Seal |
| 自然停止事件 | 明确 `loop/stopping` 与 `loop/resumed` 的语义 |
| 外部 Followup | 明确 Followup 在 Loop End 后由 AgentRuntime 启动新的 Run |
| Rust 调度骨架 | 增加外层与内层 while、两个检查点及两个 Policy 的独立接口 |
| 工程验收 | 保留 V4.0 原有测试覆盖；T27-T28 按双层策略语义更新，新增 T29-T42 |

V4.0 已纳入且在 V4.1 中继续保留的约束包括：请求提交作为逻辑模型请求计数边界；未知用量默认保守停止后续模型请求；状态通知携带 RunId 与单调版本；Finalize 核心清理预算与插件预算分开；宿主级 Idle 与 Loop Idle 的边界明确；迟到工具结果隔离；请求前预算检查与 Finalize 结算复核分离。

### 15.3 关键一致性约束

1. TurnContinuationPolicy 不能读取或消费 SteerQueue。
2. LoopResumePolicy 不能直接读取或消费 SteerQueue；它只读取 LoopResumeCoordinator 提供的信号快照。
3. Checkpoint 1 每个 Turn 执行一次；Checkpoint 2 只在内层 Turn Loop 自然停止且 Can Resume Loop 通过后执行。
4. Hard Stop 不进入 Checkpoint 2，不调用 LoopResumePolicy。
5. Checkpoint 2 的 Steer Lease 在下一次 Model Request 明确提交前不能 Ack。
6. Resume 保留同一 RunId、LoopContext、CancellationToken 和累计预算；外部 Followup 才创建新 RunId。
7. Finish 必须通过 revision 校验和原子 Seal，不能只做一次空队列查询。
8. 任何未消费 Lease 在 Loop End 前必须 Ack、Nack、标记 InDoubt 或显式交接 Host，不可静默丢弃。
9. LoopContext 由主调度任务单一写入；并发工具通过独立上下文和结果槽位回传。
10. Finalize 失败、Turn End 失败或硬预算耗尽均禁止 Turn Continue 与 Loop Resume。
11. Abort 与 Resume / Finish 提交必须有 Run 级线性化边界；不能在 Interrupting 状态下恢复。
12. LoopEngine 不消费外部 Followup，也不负责创建新的 Loop Run。

### 15.4 后续工作

| 待细化项 | 内容 |
|---|---|
| LoopContext | 具体字段、数据生命周期、扩展数据及结算标识 |
| Session Service | 装配输入输出、最终结果交接契约；内部持久化仍在范围外 |
| Tool Executor | 具体调度、资源锁、取消超时及结果未知后的隔离策略 |
| SteerQueue | 内存/持久化选择、Lease 过期、InDoubt 恢复和 Host 交接协议 |
| LoopResumeCoordinator | 多信号源统一 revision、原子 Seal、Abort 竞争及并发注册实现 |
| Model Request | 提交确认接口、流式中断与未知提交状态 |
| Continuation Policies | 默认规则、策略优先级、响应不完整时的恢复策略 |
| Budget | 未知 Usage、硬 Token 预算、max_duration 是否计入恢复等待 |
| Lifecycle / Hooks | Hook 超时、错误归集、panic 监督、通知有序性 |
| AgentRuntime | 外部 Followup 队列与新 Loop Run 调度，独立设计 |

本文为架构设计，不是已完成的 Rust 实现。已进行文档级职责、双层循环、双 Steer 检查点、两级策略、停止边界及消息 Lease 一致性审查；实际 Rust 编译、并发竞态测试、取消测试和故障注入测试仍待工程实现。
