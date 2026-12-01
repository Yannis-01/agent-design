# AgentRuntime 详细设计 V1.3

> Rust 风格架构设计 · AgentRuntime 与 Loop 双模块插件 · 以 `runAgent` 四步执行流程为主线 · 进程内运行 · 评审稿
>
> 基于 V1.2 增量演进。V1.3 把执行逻辑收敛为 `runAgent` 的四步：构建实例、查询并准备会话（存在则恢复、不存在则创建）、维护映射、调用 `runLoop(agentContext)`；同时去掉 AgentScope、独立任务监督组件和命令总线式协调器，把它们的约束并入实例与 RunWorker 的少量不变量。本文不展开 Loop 内部执行算法。
>
> Loop 侧接口按 **AgentLoop 最终版设计 V5** 对齐：每次 Run 由 `LoopFactory::create(LoopInput)` 准备、由 `LoopHandle::run()` 执行并返回 `LoopReport`；Runtime 只消费报告，不构造、不读取 `LoopContext`。

## 1. 定位与设计决策

AgentRuntime 是插件中的 Agent 管理模块，Loop 是同一插件中的执行模块。Runtime 对外只有一个运行入口 `runAgent`：按 `sessionId` 取得或创建 AgentInstance，通过会话插件查询会话是否存在，存在则调用 `resumeSession` 恢复、不存在则调用 `createSession` 创建（数据只进入会话插件内存），把实例登记到 `map<sessionId, agentInstance>`，然后由实例的 RunWorker 以该实例的 `agentContext` 调用 Loop 的 `runLoop`。Runtime 只持有运行中的实例、实例上下文和调度事实；会话历史始终只由会话插件持有。

| 决策 | V1.3 基线 |
|---|---|
| 运行入口 | 只有 `runAgent`；`submit` 命名废弃，不再保留第二个运行入口 |
| 实例模型 | 一个 SessionId 在同一 Runtime 内最多对应一个活跃 AgentInstance；实例可跨 Run 复用 |
| 执行逻辑 | 四步固定主线：① 构建或复用实例 ② 查询会话并创建或恢复 ③ 维护映射 ④ `runLoop(agentContext)` |
| 会话数据 | 只加载到会话插件内存；Runtime 不加载、不缓存、不复制会话历史 |
| 会话准备 | 先 `querySession` 定存在性：存在走 `resumeSession`，不存在走 `createSession`；两个动作不合并 |
| 上下文 | `AgentContext` 在实例创建时构造一次，`Arc` 共享、跨 Run 稳定，显式传入 Loop |
| 输入粒度 | 一次 `runAgent` 对应一条输入（SubmissionId）与一次 Run（RunId）；同实例的后续输入按 FIFO 串行 |
| 并发模型 | 不同 Session 的实例可并发；同一实例同一时刻最多一个 Run |
| 单实例驱动 | 实例内有且只有一个 RunWorker 任务，串行消费输入并调用 `runLoop`；不引入命令总线 |
| Loop 接缝 | 每个 Run 一个 `LoopHandle`：`create(LoopInput)` 只准备、`run()` 执行并返回 `LoopReport`、`abort()` 中断；Runtime 只消费 `LoopReport` |
| 作用域 | 不设 AgentScope；实例生命周期即资源边界，扩展点由 Loop 自身的扩展机制提供 |
| 任务监督 | 不设独立 TaskSupervisor；`JoinHandle` + `RunReport` + 实例代际校验承担全部监督职责 |
| 状态权威 | Runtime 管理实例生命周期与调度事实；Loop 模块管理 LoopStatus；AgentStatus 由 Runtime 派生 |
| Abort | 只中断当前 Run；排队输入不受影响，Run 结算后由新的 Run 继续执行；不销毁实例、不影响会话插件内存 |
| Dispose | 关闭实例并移出映射；不卸载、不删除会话 |
| 生命周期 | 进程内；不支持跨进程恢复，不承诺外部副作用 exactly-once |

### 1.1 非目标

不设计 Turn、Phase、模型请求、工具调度、Steer 消费、续跑策略或 Loop 内部状态机。Runtime 不加载或保存会话历史，不做上下文装配，不构造 LoopContext，不聚合审批状态，不做 Runtime 级 Steer / Redirect，不做跨进程恢复与持久化。Runtime 也不提供第二套运行状态机：`AgentStatus` 永远是派生值。

### 1.2 为什么去掉 AgentScope、协调器与独立监督组件

V1.2 曾在 Runtime 内叠加三层机制，V1.3 逐层收敛。三项约束全部保留，但不再各自成为组件。

| 被移除的机制 | V1.2 承担的职责 | V1.3 的替代 |
|---|---|---|
| AgentScope | 在实例之上再开一层注册/释放边界：工具集合、权限、Prompt 扩展、Waterfall 注册和释放回调 | `AgentContext` 只持有只读配置；可注册能力由 Loop 自身的扩展点（Waterfall / 生命周期事件）提供。资源释放边界就是实例的 `Closing → Closed`：停止收输入、取消活动 Run、等待 worker 退出 |
| AgentCoordinator 命令总线 | 用有界 mailbox 串行化所有改变调度事实的命令，并据此线性化 | 同一实例内 RunWorker 是唯一写入者；`Mutex<InstanceState>` 只做短临界区状态迁移。没有 mailbox，也就没有命令排队、命令饥饿和控制通道容量问题 |
| TaskSupervisor | ① spawn 并跟踪 Loop 任务；② 把"Loop 已结束"转成"Run 已安全退出"的证明；③ 隔离迟到通知与 panic | ① worker 每 Run `create` 后把 `run()` 放进独立子任务并 `await JoinHandle`，句柄由实例持有；② 安全退出的唯一证据是 `LoopReport` 折算出的 `RunReport` 且 `safe_exit == true`，取消/超时/失败一律按报告或故障结算；③ 子任务的 panic 表现为 `JoinError`，被实例捕获后转为 `NotProcessed(Faulted)` 与实例故障，涂改不了已结算的事实 |

保留的三条硬约束：**只有取得 RunReport 才算 Run 结束**；**只有 Run 结束才允许同实例的下一条输入启动**；**任何迟到结果都必须按 `AgentInstanceId + RunId` 校验，过期即丢弃**。这三条是实现约束，不需要一个独立组件来承载。

## 2. 插件与模块结构

![Agent Runtime 整体架构](./agent-runtime-design-v1.3-architecture.svg)

<details>
<summary>Mermaid 源码</summary>

```text
flowchart TD
    H["Host · 调用方"] -->|"runAgent(sessionId, prompt, agentOptions)"| RT["AgentRuntime · 运行入口"]
    subgraph PLG["Agent 插件"]
        subgraph RM["AgentRuntime 模块"]
            RT --> REG["AgentRegistry · map SessionId → AgentInstance"]
            RT --> FAC["AgentFactory"]
            REG --> INST["AgentInstance"]
            FAC -->|"构造实例 + AgentContext"| INST
            INST -->|"持有"| CTX["AgentContext"]
            INST --> IBX["PendingInputs + RunWorker"]
        end
        subgraph LM["Loop 模块"]
            LF["LoopFactory · create(LoopInput)"]
            LH["LoopHandle · run / abort / status"]
            ENG["LoopEngine · 单 Run 执行"]
            LCTX["LoopContext · Run 私有"]
            LF --> LH
            LH --> ENG
            ENG --> LCTX
        end
        IBX -->|"create(LoopInput) → run()"| LF
        LH -->|"LoopReport"| IBX
    end
    RT -->|"② querySession → resumeSession / createSession"| SP["会话插件 · 内存 Session"]
    ENG -->|"Context Assembly 按 sessionId"| SP
```

</details>

| 模块 | 具体职责 | 不负责 |
|---|---|---|
| AgentRuntime | `runAgent` 入口、Runtime 门禁、关闭 | Loop 内部执行、会话持久化 |
| AgentRegistry | `map<SessionId, AgentInstance>`、创建占位、发布、按代际摘除 | 运行调度、任务跟踪 |
| AgentFactory | 规范化 `AgentOptions`，构造 `AgentContext` 与实例骨架、注入 `LoopFactory`；构造完成后不再持有它们 | 会话查询/准备、排队 |
| AgentInstance | 上下文所有权、PendingInputs、RunWorker、ActiveRun、完成记录 | 模型请求、工具执行 |
| AgentContext | 实例身份、工具名单、模型快照与服务访问 | 单次输入、LoopContext、会话历史、并发上限 |
| SessionPlugin | `querySession` / `resumeSession` / `createSession`，把落盘会话加载到自身内存 | 运行调度、会话内容 |
| LoopFactory / LoopHandle | 为一次 Run 准备 Loop、执行并返回 `LoopReport`、维护 `LoopStatus` | 实例注册、队列、Followup |

依赖方向是单向的：`runtime` 依赖 `agent_loop` 的公开入口（`LoopFactory` / `LoopHandle` / `LoopReport`），`agent_loop` 不依赖 `runtime`。两者同属一个插件 crate，插件激活时装配为一个整体；外部只看到 `runAgent` 等服务入口，不区分两个模块。会话插件与 Loop 的阶段 Handler 由组合根在激活时注入，Runtime 不感知其内部实现。

## 3. 标识与生命周期

| 标识 | 用途 | 分配者 |
|---|---|---|
| RuntimeId | 标识 Runtime 实例 | 插件激活时 |
| SessionId | 外部路由键，关联会话 | 调用方 |
| AgentInstanceId | 区分同一 Session 的新旧代际（仅先后存在，不并存） | Runtime 单调递增 |
| RunId | 单次运行隔离；每条输入各一个 | Runtime：空闲输入在接纳时预留，排队输入在出队时分配 |
| SubmissionId | 每条已受理输入，用于等待与追踪 | Runtime 单调递增 |

Session 数据由会话插件持有，可以比 AgentInstance 存活更久。实例 Dispose 不等于删除会话；之后再次 `runAgent` 同一 Session，会创建新实例并重新走一次"查询 → 恢复或创建"（会话插件此时通常只是复用内存对象）。`RunId` 在 Runtime 与 Loop 模块之间是同一个标识，不重复定义两个运行 ID；Loop 在自己的运行资格上绑定该 RunId。`ExecutionId` 不作为核心结构，需要批次追踪时放进扩展元数据。

同一 Session 的实例是**先后替换**关系，任何时刻至多一个活体实例，新旧代际不并存：新实例只在前一实例移出映射之后才能创建。`AgentInstanceId` 正是用来区分这种先后代际，而不是表示多个实例同时存在。

![Agent 实例与 Run 生命周期](./agent-runtime-design-v1.3-instance-lifecycle.svg)

<details>
<summary>Mermaid 源码</summary>

```text
stateDiagram-v2
    state Active {
        [*] --> Idle
        Idle --> Running: 接纳输入 / RunWorker 启动
        Running --> Running: Run 安全退出且队列非空
        Running --> Interrupting: abort 受理
        Interrupting --> Idle: 取消收尾完成
        Running --> Idle: Run 安全退出且队列为空
        Running --> Faulted: run() panic / 报告 RunId 不匹配
        Idle --> Faulted: worker 异常退出
    }
    Active --> Closing: dispose / shutdown
    Closing --> Closed: Run 已退出、worker 已 join、映射已移除
    Closed --> [*]
```

</details>

| 对象 | 创建 | 释放 | 是否跨 Run |
|---|---|---|---|
| Global services（会话插件、模型、工具） | 宿主启动 | 其所有者关闭 | 是 |
| AgentInstance / AgentContext | AgentFactory | 实例 `Closed` | 是 |
| ActiveRun / RunInput | 每次接纳输入 | Run 结算完成 | 否 |
| LoopHandle / RunBinding | `begin_run` 时 `create` | Run 结算完成 | 否 |
| LoopContext | Loop 模块内部，每次 Run 一份 | Run 结束 | 否 |

## 4. `runAgent` 入口契约

### 4.1 请求类型

```rust
pub struct RunAgentRequest {
    pub session_id: SessionId,
    pub prompt: Prompt,
    pub agent_options: AgentOptions,
}

pub struct Prompt {
    pub text: String,
    pub attachments: Vec<Attachment>,
}
```

| 字段 | 必填 | 语义 |
|---|---|---|
| `session_id` | 是 | 路由键。Runtime 用它在映射中找实例，会话插件用它在自己内存中找会话 |
| `prompt` | 是 | 本次模型输入。`attachments` 默认空，只做透传，不做解析与存储 |
| `agent_options` | 是 | 构造 `AgentContext` 的实例属性。实例已存在时必须与既有配置一致 |

`runAgent` 只有这三个参数，没有第二层运行级参数结构。调用方幂等键与链路追踪都不进 Runtime：重复调用按新输入处理，观测标识由适配层在 Runtime 之外处理。

### 4.2 `AgentOptions` 字段

```rust
pub struct AgentOptions {
    // 进入 AgentContext 的业务身份
    pub agent_id: AgentId,
    pub parent_agent_id: Option<AgentId>,
    pub agent_name: String,
    pub agent_type: AgentType,
    // 进入 AgentContext 的扩展、工具名单与模型
    pub system_prompt: String,
    pub extras: AgentExtras,                  // 默认 {}
    pub tool_policy: Option<ToolPolicy>,      // 缺省为不额外限制
    pub model: Option<ModelRef>,              // 缺省取 RuntimeConfig.default_model
}

/// 只表达工具名单：Runtime 规范化后透传，不做工具解析与权限判定。
pub struct ToolPolicy {
    /// None = 不额外限制（是否可用由工具与权限模块裁决）；
    /// Some([]) = 禁用全部工具；Some([..]) = 仅允许列表内的工具。
    pub allow: Option<Vec<ToolName>>,
    /// 始终从允许集合中剔除；deny 优先于 allow。
    pub deny: Vec<ToolName>,
}
```

| 字段 | 进入 Context | 缺省 | 说明 |
|---|---|---|---|
| `agent_id` | 是 | 无 | 业务身份。根 Agent 与子 Agent 由调用方各自分配 |
| `parent_agent_id` | 是 | `None` | 父 Agent 关联。同一插件内并发运行的父子 Agent 使用不同 `sessionId` |
| `agent_name` / `agent_type` | 是 | 无 | 展示名与类型；参与日志与指标的低基数标签 |
| `system_prompt` | 是 | 无 | 实例级 system prompt。Loop 阶段装配时读取 |
| `extras` | 是 | `{}` | 按命名空间划分的扩展 JSON，Runtime 不解释 |
| `tool_policy` | 是 | `allow = None`、`deny` 为空（不额外限制） | 只含 allow / deny 名单；不含并发上限，也不做判定 |
| `model` | 是 | `RuntimeConfig.default_model` | provider / model / reasoning effort / max_tokens 的组合 |

`tool_policy` 是唯一的工具能力表达。Runtime 只负责规范化（去重、排序、剔除空名）并把结果写进 `AgentContext`；工具集解析、权限判定与执行并发全部由工具与权限模块负责，`allow = None` 也不是"一定可执行"的承诺，只是"Runtime 不额外收窄"。工作区、运行预算与实例队列容量都不是 Agent 属性：工作区属于会话配置，预算属于 Loop 模块，队列容量是 Runtime 的全局配置项，三者都不进入 `AgentOptions`。

### 4.3 补充参数的取舍

调用方最关心的是"这次让谁、用什么输入、跑一轮"。因此 V1.3 把参数分为两类，边界只有一条：**跨 Run 稳定的事实进 `AgentContext`，单次运行才需要的事实留在 `runAgent` 调用上**。

| 是否需要 | 参数 | 位置 | 理由 |
|---|---|---|---|
| 必须 | `sessionId` | 请求 | 唯一路由键；同时是会话插件的查找键 |
| 必须 | `prompt` | 请求 | 一次性输入。放进 Context 会让共享 `Arc` 随每次输入重建，破坏跨 Run 稳定性 |
| 必须 | `agentOptions` | 请求 | 实例构造参数，实例存在时用于一致性校验 |
| 补充 | `model` | Options → Context | 不同 Agent 可能用不同模型；属于实例配置，必须能被 Loop 的请求阶段读到 |
| 补充 | `toolPolicy` | Options → Context | 同一插件内不同 Agent（尤其子 Agent）需要不同工具子集；只保留 allow / deny，不承载并发 |
| 刻意不加 | 工作区 / 运行预算 / 实例队列容量 | — | 工作区属于会话配置，预算属于 Loop 模块，队列容量是 Runtime 全局配置；都不是 Agent 属性 |
| 刻意不加 | 会话历史、LoopContext、审批状态、Hook 注册表 | — | 分别属于会话插件、Loop 模块、交互模块；放进 Context 会形成第二所有权 |
| 刻意不加 | 回调函数 / 事件处理器 | — | Context 是纯数据，不持有回调；依赖由组合根在构造 Handler 时注入，避免 `Arc` 环与跨 Run 泄漏 |
| 刻意不加 | 幂等键 / 链路追踪标识 | — | 本版不做请求去重与链路透传；重复调用即两条独立输入，追踪由适配层在 Runtime 之外完成 |
| 刻意不加 | 调度优先级 / 插队标记 | — | 同一实例严格 FIFO；需要立即转向时先 `abort` 再 `runAgent`，不引入第二套插队语义 |
| 刻意不加 | 重试次数、熔断策略 | 请求之外 | 由调用方或编排层决定；Runtime 只保证"每次受理有确定终态" |

### 4.4 受理回执与实例句柄

```rust
pub struct RunAgentReceipt {
    pub submission_id: SubmissionId,
    pub instance_id: AgentInstanceId,
    pub disposition: RunDisposition,
}

pub enum RunDisposition {
    Started { run_id: RunId },
    Queued { position: u32 },
}

#[derive(Clone)]
pub struct AgentHandle {
    identity: AgentIdentity,          // runtime_id + session_id + agent_instance_id
    control: InstanceControl,         // 只暴露该实例的控制面
}

impl AgentHandle {
    pub fn status(&self) -> AgentSnapshot;
    pub async fn wait(&self, submission_id: SubmissionId) -> Result<SubmissionReport, AgentError>;
    pub async fn wait_run(&self, run_id: RunId) -> Result<RunReport, AgentError>;
    pub async fn wait_idle(&self) -> Result<(), AgentError>;
    pub async fn abort(&self) -> Result<AbortReceipt, AgentError>;
    pub async fn abort_run(&self, run_id: RunId) -> Result<AbortReceipt, AgentError>;
    pub async fn dispose(&self) -> Result<(), AgentError>;
    pub fn subscribe_status(&self) -> StatusReceiver;
}
```

`Started` 表示实例空闲，已创建 `ActiveRun(Pending)`（含 RunId 与取消令牌）；`Queued` 表示实例正在运行，输入已受理并给出队列位置，RunId 在出队时分配。两者都返回 `SubmissionId`。回执不等待执行完成，避免把长任务塞进请求/响应路径；需要结果时用句柄等待。

`InstanceControl` 是该实例控制面的受限句柄（方法集为 `abort / abort_run / dispose / wait* / status / subscribe_status`），不暴露 Loop 内部对象。文中出现的 `ModelRef`、`ToolPolicy`、`Attachment`、`UsageSummary`、`LoopError`、`StatusReceiver` 等类型来自 Loop、会话与交互模块的既有契约；本文只规定 Runtime 侧的取值、补全与透传方式。

Runtime 级接口保持最小：

| 接口 | 入参与返回 | 说明 |
|---|---|---|
| `run_agent` | `RunAgentRequest → Result<RunAgentReceipt, AgentError>` | 唯一运行入口，四步流程 |
| `get` | `&SessionId → Option<AgentHandle>` | 只返回已发布实例；不提供 `get_context` |
| `status` / `list` | `&SessionId / () → Result<AgentSnapshot / Vec<AgentSnapshot>, AgentError>` | 只读快照 |
| `abort` | `&SessionId → Result<AbortReceipt, AgentError>` | 只中断当前 Run；排队输入继续；只知会话、不知 Run 时使用 |
| `dispose` | `&SessionId → Result<()>` | 关闭实例并移出映射，不动会话 |
| `shutdown` | `ShutdownMode → Result<()>` | 关闭 Runtime 门禁并收敛所有实例 |

Runtime 不提供 `get_context`，也不提供按会话的匿名 `wait`。`AgentContext` 是实例内部配置，只以 `runLoop` 参数的形式交给 Loop；结果领取属于实例能力，必须经 `AgentHandle::wait` 完成——句柄既携带实例代际，也能在实例 `Closed` 后继续读取未过期的终态，而按 `sessionId` 查询在映射移除后就只能得到 `NotFound`。

### 4.5 校验与配置一致性

- `session_id` 非空、`prompt.text` 非空、`agent_name` 非空；`parent_agent_id == agent_id` 直接拒绝（`InvalidInput`）。
- `agent_options` 先规范化再比较：字符串去首尾空白、`extras` 按键排序、缺省值补齐。实例已存在且规范化结果不同 → `AgentOptionsConflict`，且**在查询会话之前**失败，避免产生无意义的会话查询与准备。
- 本版不做请求去重：没有幂等键，重复提交同一 `prompt` 会产生两条独立输入，各自分配 `SubmissionId`，按 FIFO 各执行一次。去重与重试判定由调用方或编排层负责。
- Runtime 门禁为 `Closing/Closed` 时 → `RuntimeClosed`；实例处于 `Closing` 时 → `Closing`。

## 5. `runAgent` 四步执行流程

![runAgent 四步执行流程](./agent-runtime-design-v1.3-run-agent-flow.svg)

<details>
<summary>Mermaid 源码</summary>

```text
sequenceDiagram
    autonumber
    participant H as Host
    participant R as AgentRuntime
    participant G as AgentRegistry
    participant F as AgentFactory
    participant S as 会话插件
    participant I as AgentInstance / RunWorker
    participant LF as LoopFactory
    participant LH as LoopHandle
    H->>R: runAgent(sessionId, prompt, agentOptions)
    R->>R: 校验与配置规范化
    R->>G: ① 查找或预留实例
    alt 实例不存在
        G-->>R: Creating 占位
        R->>F: 构造 AgentContext 与 Loop 装配绑定（注入 LoopFactory）
        F-->>R: 未发布实例
    else 实例已存在
        G-->>R: Live 实例
    end
    R->>S: ② querySession(sessionId)
    S-->>R: InMemory / Persisted / Absent
    alt Absent（仅创建者路径）
        R->>S: createSession(sessionId)
    else Persisted
        R->>S: resumeSession(sessionId)
    else InMemory
        R->>R: 直接复用，无需加载
    end
    S-->>R: 会话可用（Created / Resumed / AlreadyInMemory）
    R->>G: ③ 发布 Live（map sessionId → instance）
    R->>I: ④ 提交本次输入
    alt 实例空闲
        I-->>R: Started(runId)
    else 实例运行中
        I-->>R: Queued(position)
    end
    R-->>H: RunAgentReceipt
    I->>LF: create(LoopInput)
    LF-->>I: LoopHandle
    I->>LH: run()
    LH-->>I: LoopReport
    I->>I: 折算 RunReport、结算、回收 ActiveRun、唤醒等待者
```

</details>

四步的顺序是设计约束，不是实现细节。各阶段涉及的数据结构见 §15.4 与 §15.5。**先有实例，才有会话准备的归属；先有会话，才能发布实例；实例发布后才允许接纳输入与执行**。会话准备失败时，未发布的实例直接回收，不进入映射，也不调用 Loop。

### 5.1 第一步：构建 AgentInstance（不存在则创建，存在则复用）

```rust
pub fn acquire(&self, session_id: &SessionId, options: &AgentOptions)
    -> Result<Acquired, AgentError>;

pub enum Acquired {
    /// 命中已发布实例：直接复用，不重建上下文。
    Live(Arc<AgentInstance>),
    /// 本请求赢得创建权：占位已插入，实例由 Factory 在锁外构造。
    Creating(Arc<Creation>),
    /// 另有请求正在创建：在锁外等待同一个发布点。
    Joining(Arc<Creation>),
}

struct Creation {
    instance_id: AgentInstanceId,
    cell: OnceCell<Result<Arc<AgentInstance>, AgentError>>,  // 唯一发布点
    waiters: Notify,
}

impl Creation {
    fn publish(&self, instance: Arc<AgentInstance>) -> Result<(), AgentError>;
    fn abandon(&self, err: AgentError);
    async fn wait(&self) -> Result<Arc<AgentInstance>, AgentError>;
}
```

`Acquired` 表达的是**本请求在“实例创建事务”里的角色**，三种角色对应三种后续动作：

| 变体 | 含义 | 调用方接下来做什么 |
|---|---|---|
| `Live` | 实例早已发布 | 跳过构造与发布，只做配置一致性校验，直接进入第二步 |
| `Creating` | 自己抢到了占位 | 在锁外调用 Factory 构造；第二步会话就绪后 `publish`；失败则 `abandon` |
| `Joining` | 别人正在创建 | 在锁外 `wait()` 同一个 `Creation`；成功后拿同一实例，失败透传同一错误，绝不另起一套初始化 |

1. 在注册表短临界区内查 `map<sessionId, instance>`。
2. 命中 `Live`：返回 `Acquired::Live`。调用方校验配置一致后直接复用，不构造新 Context、不重建 Loop 装配依赖（`LoopFactory`）。
3. 命中 `Creating`：返回 `Acquired::Joining`。等待在锁外进行，不占注册表锁；占位失败时所有等待者收到同一个错误。
4. 未命中：插入 `Creating{instance_id, cell}` 并返回 `Acquired::Creating`。调用方**释放注册表锁**后再调用 AgentFactory 构造实例。工厂只做本地初始化：规范化配置、构造 `AgentContext`、创建 `pending_inputs` 容器、注入同插件的 `LoopFactory`、把 `RuntimeConfig.max_pending_inputs` 固化到实例；worker 由接纳路径按需拉起；不触碰会话插件、不启动任何任务。
5. 构造失败：`abandon` —— 移除占位、唤醒等待者并返回错误。构造成功但会话准备失败（第二步）：关闭这个未发布的实例，同样 `abandon`。

构造顺序不能反过来：先准备会话再建实例，会让并发请求在没有实例归属的情况下各自准备会话，也就无法保证"同一 Session 只准备一次"。注册表占位把创建收敛成一个共享结果。

### 5.2 第二步：查询会话，存在则恢复、不存在则创建

会话插件端口拆成三个动作：一个只读查询，两个改变会话内存状态的操作。Runtime 先查询存在性，再决定调用哪一个，而不是把"创建或恢复"揉成一个接口。

```rust
#[async_trait]
pub trait SessionPlugin: Send + Sync {
    /// 只查询存在性：不加载数据，不创建会话，不改变会话状态。
    async fn query_session(&self, session_id: &SessionId)
        -> Result<SessionPresence, SessionError>;

    /// 恢复已存在的会话：把落盘数据加载到会话插件**自己的内存**。
    /// 已在内存时直接返回 AlreadyInMemory，不重复读盘。
    async fn resume_session(&self, session_id: &SessionId)
        -> Result<SessionReadiness, SessionError>;

    /// 创建新会话：在会话插件内存中建立会话，初始化由会话侧策略决定。
    /// 已存在时返回 AlreadyExists，由调用方回退到恢复。
    async fn create_session(&self, session_id: &SessionId)
        -> Result<SessionReadiness, SessionError>;
}

pub enum SessionPresence {
    InMemory,    // 已在会话插件内存
    Persisted,   // 有落盘数据，尚未加载
    Absent,      // 不存在
}

pub enum SessionReadiness {
    Created,
    Resumed,
    AlreadyInMemory,
}
```

`create_session` 不携带 Agent 侧属性：会话工作区、标题、初始 metadata 等由会话管理侧的创建配置决定，Runtime 不注入，避免同一份配置在 Agent 与会话两边各存一份。

第二步在 Runtime 侧只是一段**按表分支**的私有逻辑，不是新端口、也不需要再抽象一层：先调用 `query_session`，再按下表选择 `resume_session` 或 `create_session`，最后把 `SessionError` 翻译成 `AgentError`。`query_session` 自身的失败统一映射为 `SessionUnavailable`；`SessionError` 至少区分 `Unavailable`、`NotFound`、`AlreadyExists`、`Corrupted` 四类，其中 `Corrupted`（数据在但恢复不了）直接按 `SessionLoadFailed` 上抛，不做回退。

| 本次是否创建实例 | 查询结果 | 动作 | 失败映射 |
|---|---|---|---|
| 是（创建者路径） | `InMemory` | 直接可用，跳过 create/resume | — |
| 是 | `Persisted` | `resume_session` | `SessionLoadFailed`；`NotFound` → `SessionNotFound` |
| 是 | `Absent` | `create_session` | `SessionCreateFailed`；`AlreadyExists` 时回退一次 `resume_session` |
| 否（复用已有实例） | `InMemory` | 直接可用 | — |
| 否 | `Persisted` | `resume_session` | `SessionLoadFailed`；`NotFound` → `SessionNotFound` |
| 否 | `Absent` | 拒绝 | `SessionNotFound`（不静默新建） |

这一步是全设计的边界点，四条约束必须同时成立：

1. **加载目标是会话插件，不是 Runtime。** Runtime 不接收、不缓存、不复制会话历史；`AgentContext` 里也没有会话历史字段。Runtime 只拿到"会话可用"这一事实和 `SessionReadiness` 枚举。
2. **每轮 `runAgent` 都查询，即使实例已存在。** 实例存在只说明 Runtime 有实例，不代表会话仍在内存（会话插件可能按容量策略驱逐过内存对象）。查询是廉价只读调用；`InMemory` 命中时不再触发 create/resume。
3. **存在则恢复、不存在则创建，两个动作语义不合并。** 恢复假定数据已存在，不负责补建；创建假定数据缺失，不做隐式恢复。合并接口会让"会话是否已存在"这一事实被隐藏在实现里，Runtime 也就无法区分"新会话"与"恢复会话"。
4. **竞态由一次回退收敛，串行化责任在会话插件。** 同一 `sessionId` 的并发 create/resume 必须由会话插件串行化；Runtime 只对 `create_session` 的 `AlreadyExists` 做一次 `resume_session` 回退，绝不无限重试。`resume_session` 返回 `NotFound` 时不自动补建，统一按 `SessionNotFound` 上抛，避免"恢复失败就悄悄新建"造成会话身份漂移。

失败处理：新建实例路径失败时回收未发布实例，允许下一次重试；复用已有实例路径只让本次请求失败，实例与映射保持原样。Runtime 不因为一次会话准备失败就销毁一个已有实例——会话插件可能只是暂时不可用。

Runtime 不调用会话的保存、flush 或事务接口。最后一个 Turn 之后的持久化时机由 Loop 与会话插件的契约决定，不在本设计承诺。

### 5.3 第三步：维护 `map<sessionId, agentInstance>`

```rust
fn publish(&self, session_id: &SessionId, creation: &Creation)
    -> Result<Arc<AgentInstance>, AgentError>;

/// 仅当映射中仍是该实例代际时移除；已被新实例替换时返回 None。
fn try_remove(&self, session_id: &SessionId, instance_id: AgentInstanceId)
    -> Option<Arc<AgentInstance>>;
```

- 发布是**同一把锁内的一次替换**：`Creating{id}` → `Live(instance)`，并完成 `cell`，一次性唤醒所有等待者。等待者拿到的实例代际必须与占位一致。
- 创建期间实例已被 `dispose` 或 Runtime 已开始关闭：不再发布，关闭实例并返回 `Closing`，映射中不留下 `Live` 条目。
- 映射对外只暴露已发布实例：`get` / `list` 看不到 `Creating`。
- 移除按代际校验：`try_remove(session_id, instance_id)` 是一次 **compare-and-remove**——锁内先比对条目里的 `instance_id`，相等才删。同一 Session 的实例**前后代际不会并存**：新实例只在前一实例移出映射后才能创建。这条校验防的是**重复或迟到的清理动作**——例如 A 已摘除、同 Session 已建立新实例 B 之后，A 的一次迟到清理回调再次执行 removal；此时若按 `sessionId` 直接删，就会把 B 删掉。所以删除必须带代际比对，且动作本身要幂等。
- 映射的条目数与 `RuntimeConfig.max_instances` 挂钩；创建前预检，满则 `InstanceLimit`，不阻塞已有实例的运行。

映射不是缓存。它只回答"这个 Session 现在有没有活体实例"；会话是否存在、是否能恢复，由会话插件回答。两个问题分开，才不会出现 Runtime 持有陈旧会话视图的问题。

### 5.4 第四步：`runLoop(agentContext)` → `create` + `run()`

Loop V5 把"一次 Run"拆成两个动作：`LoopFactory::create(LoopInput)` 只准备、不执行；`LoopHandle::run()` 是唯一执行入口，返回 `LoopReport`。Runtime 的语义入口仍是 `runLoop(agentContext)`，落地为这两步加一次折算。

```rust
pub(crate) struct RunInput {
    pub run_id: RunId,
    pub submission_id: SubmissionId,
    pub prompt: Prompt,
    pub cancellation: CancellationToken,
}

/// Runtime 持有的当前 Run 绑定：句柄与 RunId 一对一。
pub(crate) struct RunBinding {
    pub run_id: RunId,
    pub handle: Arc<dyn LoopHandle>,
}

/// 把实例上下文与本次输入拼成 Loop 的入口参数。纯函数：无锁、无 IO。
pub(crate) fn build_loop_input(ctx: &AgentCtx, input: &RunInput) -> LoopInput {
    LoopInput {
        runtime_id: ctx.runtime_id,
        session_id: ctx.session_id.clone(),
        agent_instance_id: ctx.agent_instance_id,
        submission_id: input.submission_id,
        run_id: input.run_id,
        context: ctx.clone(),                   // 同一实例 Arc，跨 Run 稳定
        initial_input: AgentInput::from(&input.prompt),
        cancel: input.cancellation,
    }
}
```

调用关系是 `runLoop(agentContext)`：`AgentContext` 是实例身份与配置，跨 Run 不变；`RunInput` 是本次输入、本次 `RunId`、本次取消令牌，只活一次；`LoopInput` 是二者在接缝处的合并结果，只用于 `create`。把 `prompt` 放进 `AgentContext` 会让共享 `Arc` 每轮重建，并让"实例"与"输入"两个生命周期纠缠，因此不做。

入口本身是异步的，但 `runAgent` **不等待它返回**。第四步实际做两件事：

1. 把输入交给实例：分配/预留 RunId（空闲时）或入队（运行中），返回回执。
2. 由实例的 RunWorker 串行消费输入，每次消费时以同一个 `AgentContext` 完成 `create → run() → 折算`。

```rust
impl AgentInstance {
    pub fn followup(&self, prompt: Prompt) -> Result<RunAgentReceipt, AgentError>;
}

async fn run_worker(inst: Arc<AgentInstance>) {
    loop {
        // 取队首；队列为空则标记 worker_active = false 并退出，避免空转。
        let Some(input) = inst.take_next() else { inst.stop_worker(); return; };
        // 若 active 已是 Pending 且受理过 abort，这条输入不再进入 Loop。
        if inst.pending_aborted(&input) {
            inst.settle_cancelled(input);   // 未进入 Loop 的输入也要有终态
            continue;
        }
        let run = inst.begin_run(&input);                    // 复用 Pending 或新建：Pending → Running
        let exit = inst.run_once(&run, &input).await;        // create → run() → fold
        inst.finish_run(run, exit);                          // Running → Finishing → 结算
        // 队列空、实例停止排空、或已置 fault 时都退出；不能只判空。
        if !inst.has_pending() || inst.should_stop_worker() { inst.stop_worker(); return; }
    }
}

impl AgentInstance {
    /// 一次 Run 的全部执行动作，返回结算所需的 RunExit（定义见 §7.1）。
    async fn run_once(&self, run: &ActiveRun, input: &RunInput) -> RunExit {
        let loop_input = build_loop_input(&self.context, input);
        let handle = match self.loop_factory.create(loop_input).await {
            Ok(handle) => handle,
            Err(err) => return RunExit::StartFailed(err),    // 未进入 Loop，不产生 RunReport
        };
        self.bind_handle(run, &handle);                      // 写入 ActiveRun.binding

        // 每个 Run 独立子任务：run() panic 变成 JoinError，worker 不被带走。
        let task = tokio::spawn({
            let handle = handle.clone();
            async move { handle.run().await }
        });
        match task.await {
            Ok(report) => match fold_loop_report(report, run) {
                Some(report) => RunExit::Report(report),
                None => RunExit::Unsafe(LateResult),         // RunId 不匹配，按迟到结果处理
            },
            Err(join) => RunExit::Unsafe(WorkerPanic(join)),
        }
    }
}
```

![followup 与 RunWorker：登记入口与唯一执行者](./agent-runtime-design-v1.3-followup-worker.svg)

<details>
<summary>Mermaid 源码</summary>

```text
sequenceDiagram
    autonumber
    participant H as Host
    participant R as AgentRuntime
    participant I as AgentInstance 状态锁+PendingInputs
    participant D as RunWorker 唯一执行者
    participant LF as LoopFactory
    participant LH as LoopHandle
    H->>R: runAgent(sessionId, prompt, agentOptions)
    R->>I: followup(prompt)
    Note over I: 锁内短动作：校验状态与容量<br/>分配 SubmissionId
    alt 实例空闲（无活动 Run、worker 未运行）
        I->>I: 预留 RunId；worker_active = true
        I-->>R: Started(runId)
        I->>D: spawn（worker 未运行则拉起）
    else 实例运行中
        I->>I: 压入队尾，记录 position
        I-->>R: Queued(position)
    end
    R-->>H: RunAgentReceipt（立即返回，不等结果）
    loop 直到队列为空或实例关闭
        D->>I: take_next（锁内取队首）
        alt 队列为空
            I-->>D: None
            D->>I: worker_active = false，退出
        else 取到输入，但启动前已 abort
            D->>I: 结算 CancelledBeforeStart（不调 Loop）
        else 正常启动
            D->>I: begin_run → ActiveRun（Pending → Running）
            D->>LF: create(LoopInput)
            LF-->>D: LoopHandle
            D->>LH: run()
            LH-->>D: LoopReport
            D->>I: finish_run（折算 RunReport、终态、唤醒等待者）
        end
    end
    H->>I: handle.wait(submissionId)
    I-->>H: SubmissionReport
```

</details>

**容量不是调用参数**：`followup` 不接收 `capacity`。上限由实例在创建时从 `RuntimeConfig.max_pending_inputs` 固化到 `AgentInstance.max_pending_inputs`，`followup` 只读这个字段。这样同一实例的容量不会因调用方、调用次数而漂移，单次请求也无法绕过上限。

与 `run_worker` 成对的是 `followup`：前者是唯一执行者，后者是唯一登记入口。

| 方法 | 角色 | 在锁内做什么 | 不做什么 |
|---|---|---|---|
| `followup(prompt)` | 登记入口：接纳一条输入 | 校验生命周期与故障、校验队列容量、分配 `SubmissionId`、空闲时创建 `ActiveRun(Pending)` 并分配 `RunId`、入队、必要时拉起 worker、生成回执 | 不调用 Loop、不执行、不等待结果 |
| `run_worker(inst)` | 唯一执行者：按顺序执行 | 取队首、复用或新建 `ActiveRun`、`create` + `run()`、折算与写完成记录 | 不接纳输入、不做容量判断 |

`followup` 返回的 `Started` / `Queued` 只描述“输入被怎么排”，不代表结果；真正的执行全部发生在 `run_worker` 里。一个实例只有一个 worker，所以“同一时刻最多一个 Run”和 FIFO 是结构保证，不依赖调用方自觉。

**注意排队发生在哪一层**：不论实例是否空闲，输入都会进入该实例的 `pending_inputs`；`Started` 与 `Queued` 的差别只是**是否已经为这条输入建好 `Pending` 状态的 `ActiveRun`**，不是“入不入队”。实例是否存在由第一步的 `Acquired` 决定（`Live` / `Creating` / `Joining`），与 `followup` 无关。容量判断也只有一层：单实例 `pending_inputs` 上限 `RuntimeConfig.max_pending_inputs`，满了返回 `QueueFull`。

| 第四步的边界情况 | 行为 |
|---|---|
| 实例空闲 | 创建 `ActiveRun(Pending)`（RunId + 取消令牌）放入 `active`，回执 `Started`；worker 立即消费 |
| 实例运行中 | 入队并回执 `Queued`；worker 在当前 Run 结算后才取队首 |
| 入队时已 `Closing` | 拒绝，`Closing` |
| 队列已满 | 拒绝，`QueueFull`；已有输入不丢弃 |
| `ActiveRun` 仍为 `Pending` 时 abort | 不调用 Loop，按 `CancelledBeforeStart` 结算；不影响其他排队输入 |
| `create` 失败 | 该输入按 `NotProcessed(StartFailed)` 结算；实例保持 `Active`，可继续接输入 |
| `run()` 返回 `Failed` | 归集为 `RunReport` 的失败终态，实例不静默续跑 |
| `run()` panic / 报告 RunId 不匹配 | 实例置 `fault`（派生状态 `Faulted`），当前输入按 `NotProcessed(Faulted)` 结算 |
| `RunReport` 表明清理未完成 | 实例置 `fault`，拒绝新输入，等待 `dispose` 收敛 |

### 5.5 四步的失败与并发矩阵

| 失败点 | 映射状态 | 实例 | 等待者 | 可重试 |
|---|---|---|---|---|
| 入参校验失败 | 未创建 | 不变 | 无 | 是 |
| 实例构造失败 | 占位移除 | 部分资源释放 | 收到同一错误 | 是 |
| 查询会话失败 | 占位移除、实例关闭 | 未发布 | 收到 `SessionUnavailable` | 是 |
| 创建会话失败（新实例） | 占位移除、实例关闭 | 未发布 | 收到 `SessionCreateFailed` | 是 |
| 恢复会话失败（新实例） | 占位移除、实例关闭 | 未发布 | 收到 `SessionLoadFailed` | 是 |
| 会话不存在（复用已发布实例） | 映射不变 | 保持 Active | 收到 `SessionNotFound` | 需换 `sessionId` |
| 发布前开始关闭 | `Closing` | 关闭未发布实例 | 收到 `Closing` | 否 |
| 入队 `QueueFull` | 映射不变 | 保持原状 | 无 | 稍后重试 |
| `create` 失败 | 实例 Active | 实例不置 fault | 该输入 `NotProcessed(StartFailed)` | 视原因 |
| `run()` panic / 报告不可信 | 实例 Faulted | 置 `fault`，拒绝新输入 | 该输入 `NotProcessed(Faulted)` | 否，需 `dispose` |

并发要点：不同 Session 的 `runAgent` 完全并行，各自独立占位、独立加载、独立运行；同一 Session 的并发 `runAgent` 在创建阶段收敛为一个实例，在运行阶段收敛为一个 FIFO 队列。Runtime 没有全局串行点，只有注册表的短临界区和每个实例自己的 `Mutex<InstanceState>`。

## 6. `AgentContext` 与 AgentInstance

### 6.1 `AgentContext` 结构

```rust
pub type AgentCtx = Arc<AgentContext>;

pub struct AgentContext {
    // 业务身份（来自 AgentOptions，规范化后写入）
    pub agent_id: AgentId,
    pub parent_agent_id: Option<AgentId>,
    pub agent_name: String,
    pub agent_type: AgentType,

    // 扩展与工具名单（来自 AgentOptions）
    pub system_prompt: String,
    pub tool_policy: ToolPolicy,

    // 会话身份（来自 runAgent 路由参数）
    pub session_id: SessionId,

    // 扩展数据（来自 AgentOptions，默认 {}）
    pub extras: AgentExtras,

    // Runtime 补全：实例代际
    pub agent_instance_id: AgentInstanceId,
    pub runtime_id: RuntimeId,

    // Runtime 补全：模型快照（缺省已由 RuntimeConfig 填好）
    pub model: ModelRef,
}

pub type AgentExtras = BTreeMap<String, Value>;

pub struct AgentIdentity {
    pub runtime_id: RuntimeId,
    pub session_id: SessionId,
    pub agent_instance_id: AgentInstanceId,
}

impl AgentContext {
    pub fn identity(&self) -> AgentIdentity;
}
```

### 6.2 字段来源与构造规则

![AgentOptions 到 AgentContext 的构造](./agent-runtime-design-v1.3-context-construction.svg)

<details>
<summary>Mermaid 源码</summary>

```text
flowchart LR
    subgraph IN["AgentOptions · 调用方"]
        A1["agentId / parentAgentId<br/>agentName / agentType"]
        A2["systemPrompt / extras"]
        A3["model / toolPolicy"]
    end
    subgraph CFG["RuntimeConfig · 插件配置"]
        C1["默认模型 / 默认工具策略"]
    end
    subgraph OUT["AgentContext · 实例内 Arc 共享"]
        O1["业务身份（规范化）"]
        O2["能力与扩展"]
        O3["执行配置快照（已补全）"]
        O4["sessionId + agentInstanceId + runtimeId"]
    end
    A1 --> O1
    A2 --> O2
    A3 --> O3
    C1 -->|"补全缺省"| O3
    RUN["runAgent.sessionId"] --> O4
    RTM["Runtime 分配"] --> O4
```

</details>

| 来源 | 字段 | 规则 |
|---|---|---|
| `agentOptions` | `agent_id`、`parent_agent_id`、`agent_name`、`agent_type` | 原样写入，字符串去首尾空白；`parent_agent_id == agent_id` 拒绝 |
| `agentOptions` | `system_prompt` | 原样写入；允许为空，表示只用 Loop 的装配规则 |
| `agentOptions` | `tool_policy` | 规范化 allow / deny（去重、排序、剔除空名）；缺省 `allow = None`、`deny` 为空 |
| `agentOptions` | `extras` | 未提供时写入空对象 `{}`；键必须带命名空间前缀（如 `module.key`） |
| `agentOptions` | `model` | 未提供时用 `RuntimeConfig.default_model` 补全，写入**补齐后的快照**，后续不再变化 |
| `runAgent` | `session_id` | 路由参数直接写入，同时作为会话插件查找键 |
| Runtime | `agent_instance_id` | 每次实例创建单调递增；同一 Session 的新实例代际不同 |
| Runtime | `runtime_id` | 插件激活时分配 |

构造失败的时机严格限定在工厂内：规范化失败或默认配置缺失时返回 `InvalidInput` / `ConfigError`，此时尚未注册占位，也尚未接触会话插件，清理量最小。

### 6.3 Context 刻意不包含什么

- **不含会话历史或上下文装配结果。** 会话数据在会话插件内存里，Loop 的 Context Assembly 阶段按 `sessionId` 现取；把历史放进来等于在 Runtime 里造第二份真相。
- **不含 `prompt`。** 输入是一次性的，Context 跨 Run 复用。
- **不含 LoopContext。** 它是 Loop 模块的私有运行数据，Runtime 既不构造也不读取。
- **不含工具并发上限。** 并发是 Loop 的工具执行配置（按运行可配），不随 Agent 身份走。
- **不含审批 / 用户反馈状态。** 那是交互与权限模块的事实，Runtime 不做聚合。若对外需要 `requiresAction`，由适配层叠加观察结果，不改变 Runtime 的派生状态。
- **不含服务端口、回调或 Hook 注册表。** Context 是纯数据，不持有会话端口、`LoopFactory` / `LoopHandle` 或其他服务入口；这些依赖由组合根在构造 Loop Handler 时注入。这样即使外部仍持有 Context 的 `Arc`，也拿不到任何可产生副作用的入口，同时避免 `Arc` 环。

### 6.4 AgentInstance 结构

```rust
pub struct AgentInstance {
    context: AgentCtx,
    loop_factory: Arc<dyn LoopFactory>,  // 组合根注入；每个 Run 用一次 create
    state: Mutex<InstanceState>,
    max_pending_inputs: usize,           // 创建时从 RuntimeConfig 固化，调用方不可按次覆盖
}

struct InstanceState {
    lifecycle: InstanceLifecycle,        // Active / Closing / Closed
    fault: Option<InstanceFault>,        // run() panic、报告 RunId 不匹配等
    pending_inputs: VecDeque<AcceptedInput>,   // 待执行输入队列
    active: Option<ActiveRun>,
    worker_active: bool,
    worker: Option<JoinHandle<()>>,      // 由实例持有，dispose 时 join
    next_submission_seq: u64,
    next_run_seq: u64,
    outcomes: OutcomeTable,              // submissionId → 终态，有限保留
    version: u64,
}

enum InstanceLifecycle { Active, Closing, Closed }

enum RunStage { Pending, Running, Finishing }

struct ActiveRun {
    run_id: RunId,
    submission_id: SubmissionId,
    stage: RunStage,
    cancellation: CancellationToken,          // 本次 Run 的协作取消令牌，与 run_id 绑定
    binding: Option<RunBinding>,              // create 成功后写入：句柄与 RunId 一对一
    abort_requested: bool,                    // 已受理针对本次 Run 的 Abort（调度事实，不改写 Loop 结果）
    observed_loop_status: Option<LoopStatus>, // LoopStatus 的缓存观测值，只用于派生快照
}

struct AcceptedInput {
    submission_id: SubmissionId,
    prompt: Prompt,
}
```

`Mutex<InstanceState>` 只保护状态迁移，不跨越任何 `await`：会阻塞的事情（构造实例、会话准备、`create` + `run()`、join worker）都在锁外完成。`ActiveRun` 在预留时创建取消令牌，令牌与 RunId 绑定；旧令牌永远影响不到新 Run。`binding` 只在 `create` 成功后写入，`run()` 返回后随 `ActiveRun` 一起回收——句柄不跨 Run 复用。`OutcomeTable` 保存有限条数的终态，供 `wait` 命中；保留期由配置决定，过期返回 `ReportExpired`。

`AcceptedInput` 只描述**已受理、未开始**的输入：只有受理标识与内容。空闲时 `followup` 已经创建了 `ActiveRun(Pending)`（含 RunId 与取消令牌）并放进 `active`，队列元素不需要再存一份 RunId；worker 取队首时，若 `active` 已是 `Pending` 就沿用它，否则为队首新建 `ActiveRun`。回执里的队列位置 `position` 在入队时按 `pending_inputs.len()` 计算，只用于回执，不存进队列元素。

`RunStage` 是 Runtime 视角下**单次 Run 的进度**，与 Loop 的 `LoopStatus`、对外 `AgentStatus` 不是同一层：

| 阶段 | 含义 | 何时进入 |
|---|---|---|
| `Pending` | 已分配 RunId 与 `ActiveRun`，记录置于 `active`，worker 还没调用 `create` | `followup` 在实例空闲时预留 |
| `Running` | `create` 已成功、`run()` 执行中，执行权在 Loop | `begin_run` |
| `Finishing` | `LoopReport` 已返回并折算为 `RunReport`，Runtime 正在写终态、唤醒等待者、回收 `ActiveRun` | `finish_run` |

完整的数据结构与属性定义见 §15。它只用于 Runtime 内部判断迁移是否合法：启动前 abort 看 `Pending`（可以完全不进 Loop），Abort 与完成竞争看 `Finishing`（结果已产生，不改写），下一条输入看是否已经离开 `Finishing`。LoopStatus 描述 Loop 自己的状态，AgentStatus 是对外派生值，三者不能互相替代。

`ActiveRun` 里的四个字段分工不同，不能互换：

- `cancellation` 是**机制**：一个与 RunId 绑定的协作令牌，随 `LoopInput` 交给 Loop，覆盖“未进 Loop”和“已进 Loop”两段；它只让等待变得可中断，不代表取消已被受理，实例关闭时也会被触发。
- `binding` 是**执行句柄**：`create` 成功后写入的 `RunBinding`，承载本次 Run 的 `LoopHandle`。取消只能作用于这个句柄；`run()` 返回后句柄失效，不参与后续任何 Run。
- `abort_requested` 是**事实**：记录“针对这次 Run 的 Abort 已被受理”。它用于回执幂等（重复 Abort → `AlreadyInterrupting`）、`AgentStatus::Interrupting` 派生和 `SubmissionReport.abort_requested`；不参与 Loop 判定，也不改写 `LoopReport`。不能用令牌代替，因为令牌还会因 dispose/shutdown 被取消。
- `observed_loop_status` 是**缓存观测**：Runtime 从 `LoopHandle::status()` 读到的 LoopStatus，只用于在状态锁内派生快照，避免派生时跨组件调用；它可能滞后于 Loop 权威值，绝不能当作启动门禁。

### 6.5 实例生命周期与释放

| 阶段 | 触发 | 允许的操作 | 拒绝的操作 |
|---|---|---|---|
| Active | 创建成功并发布 | `runAgent`、`abort`、`wait`、状态查询 | — |
| Faulted（Active 的子态） | `run()` panic、`RunReport.safe_exit == false` | `abort`、`wait`、`dispose`、只读查询 | 新 `runAgent`（`InstanceFaulted`）；不销毁实例，等待显式收敛 |
| Closing | `dispose`、Runtime 关闭 | `abort`（幂等）、`dispose`（等待同一结果）、只读查询；Graceful 关闭时已排队输入仍可排空 | 新 `runAgent` |
| Closed | 活动 Run 退出、worker join、映射移除 | 只读历史终态（未过期） | 一切控制操作 |

释放顺序固定为：停止接收输入 → 取消排队输入 → 取消活动 Run → 等待 worker 退出 → 移除映射 → 发布 `Disposed` → 唤醒 dispose 等待者。任何一步无法确认完成（例如 worker 在超时内没有退出），保持 `Closing` 并返回 `CleanupTimeout`，不发布虚假的 `Closed`。执行侧（Loop 或 Handler）在运行期间可能仍持有该 `AgentContext` 的 `Arc`；其中只有只读身份与配置，实例关闭后这些数据仍可读，但任何控制都必须走 Runtime 服务或 `AgentHandle`，Context 本身不提供入口。

## 7. Loop 模块接入契约

Runtime 与 Loop 之间只有一组传值（`LoopInput` / `LoopReport`）、一组控制（取消令牌 + `abort()` + `status()`）和一条证明（`run()` 返回且 `safe_exit`）。类型与语义按 Loop V5 的定义，Runtime 侧只加一层折算。

### 7.1 调用与返回：`create` → `run()` → `LoopReport`

```rust
// Loop 侧（Loop §14.1）：Runtime 直接依赖这三个入口。
trait LoopFactory: Send + Sync {
    async fn create(&self, input: LoopInput) -> Result<LoopHandle, LoopCreateError>;
}

trait LoopHandle: Send + Sync {
    fn run_id(&self) -> RunId;
    fn status(&self) -> LoopSnapshot;           // 只读观测
    async fn run(&self) -> LoopReport;          // 唯一执行入口
    async fn abort(&self) -> AbortResult;       // 只确认受理
}

// Runtime 侧：一次 Run 的结算载体，由 LoopReport 折算而来。
pub struct RunReport {
    pub run_id: RunId,
    pub outcome: LoopOutcome,          // 原样透出：Completed / Stopped / Interrupted / Failed
    pub turn_count: u32,               // turns.len()
    pub usage: UsageSummary,           // LoopReport.usage 直取
    pub safe_exit: bool,               // 见下
    pub errors: Vec<LoopError>,        // Loop 的结构化错误，原样透出
}

pub(crate) enum RunExit {
    Report(RunReport),                 // run() 正常返回并折算成功
    StartFailed(LoopCreateError),      // create 失败，未进入 Loop
    Unsafe(UnsafeExit),                // panic / RunId 不匹配，无可用报告
}
```

`LoopFactory` 由 Loop 模块自己实现（`agent_loop/handle.rs`，经 `mod.rs` 导出），Runtime 只持有注入的 `Arc<dyn LoopFactory>`。它没有 Run 级状态（Run 状态在 `LoopHandle` 与 `LoopContext` 里），所以一个工厂可以被多个实例共享；每调一次 `create` 才产出一个绑定 `RunId` 的句柄。

折算规则：

| `RunReport` 字段 | 来源 | 规则 |
|---|---|---|
| `run_id` | `LoopReport.run_id` | 必须等于 `ActiveRun.run_id`，否则按迟到结果丢弃 |
| `outcome` | `LoopReport.outcome` | 原样透出，Runtime 不改写、不重判 |
| `turn_count` | `LoopReport.turns.len()` | `TurnSummary` 只计数，明细留在 Loop |
| `usage` | `LoopReport.usage` | `UsageSummary` 直接携带 |
| `errors` | `LoopReport.errors` | `LoopError` 原样透出，不解析 `message` |
| `safe_exit` | `run()` 正常返回 且 `cleanup` 无失败 | 唯一能启动同实例下一 Run 的证明 |

`safe_exit` 是 Runtime 的派生字段，取自 `LoopReport.cleanup`：清理监听器全部返回且无失败才为 `true`（`Loop §13.1` 的 `CleanupReport` 汇总失败事实）。`LoopReport.continuation_history` 与清理明细不折进 `RunReport`——它们是 Loop 的内部审计，Runtime 一旦消费就会长出第二套续推判定。

失败分类只有三类，各自对应明确的终态：

| 失败点 | 终态 | 实例 |
|---|---|---|
| `create` 返回 `Err(LoopCreateError)` | 该输入 `NotProcessed(StartFailed)`，`run_id` 保留 | 保持 `Active`，可继续接输入 |
| `run()` 正常返回但 `RunId` 不匹配 | 该输入 `NotProcessed(Faulted)` | 置 `fault` |
| `run()` panic（`JoinError`） | 该输入 `NotProcessed(Faulted)`，等待者收到 `WorkerFaulted` | 置 `fault` |

Runtime 只在 `run()` 正常返回时产生 `RunReport`，不合成业务结论。`create` 后未 `run()` 就放弃的句柄（例如创建成功后实例立即进入故障或关闭）直接丢弃：`create` 只准备结构，不启动业务。

`UnsafeExit` 是 Runtime 的内部枚举，只有两个变体：`LateResult`（`LoopReport.run_id` 与当前 Run 不一致）与 `WorkerPanic(JoinError)`（子任务 panic）。两者都表示"这次 Run 没有可用的 `LoopReport`"，统一走实例故障路径。

### 7.2 取消与状态：句柄即边界

V5 把控制挂在句柄上，Runtime 不再需要与 Loop 同形的 `LoopControl` trait。三个动作的用法如下：

| 动作 | Loop 侧签名 | Runtime 用法 |
|---|---|---|
| 观测 | `status() -> LoopSnapshot`（同步） | 取 `LoopStatus` 缓存进 `observed_loop_status`，只用于派生快照 |
| 取消（已进 Loop） | `abort() -> AbortResult`（异步） | 锁外 `await`，只确认受理；实际结束等 `run()` 返回 |
| 取消（未进 Loop） | `LoopInput.cancel` | 触发令牌；worker 在 `create` / `run()` 前检查，按 `CancelledBeforeStart` 结算 |

两条取消路径都要发：令牌覆盖“还没进 Loop”，`abort()` 覆盖“已进 Loop、要按 Loop 的规则收尾”。受理回执与 Loop 的真实结果分开记录，`abort_requested` 不参与 `LoopOutcome` 的判定。

| Runtime 受理时刻 | 发给 Loop 的控制 | 回执 | 该输入终态 |
|---|---|---|---|
| `ActiveRun.stage == Pending` | 只触发令牌，不调 `abort()`；启动前放弃该 Run | `Accepted` | `CancelledBeforeStart` |
| `Running`（`binding` 已写入） | 令牌 + `handle.abort()` | `Accepted` / `AlreadyInterrupting` | 由 `LoopReport` 决定 |
| `Finishing`（`run()` 已返回） | 只置 `abort_requested`，不改写报告、不动队列 | `Accepted` | 已产生的 `RunReport` |
| 无活动 Run | 不预置任何状态 | `NotRunning` | 不产生输入 |

`StaleRun` 由 Runtime 判定：句柄与 `RunId` 一对一，句柄本身指不错 Run；Runtime 只要在转发前比对“调用方指定 `RunId` 与 `active.run_id`”，就能给出确定答案，绝不把旧目标重定向到当前 Run（`AgentHandle::abort_run` 走这条路径）。`LoopStatus::Idle` 不能作为“可以启动下一 Run”的依据：Loop 在 `Loop End` 并完成清理后才发布 `Idle`，但 Runtime 只认 `run()` 返回且 `safe_exit == true`。

停止请求不经过 Runtime：`StopReason` 由 Loop 内部登记（限制、主动停止、续推策略），Runtime 不提供 `request_stop` 式入口，也不解释预算。

### 7.3 运行预算的归属

运行预算（轮次 / Token / 时长 / 工具调用上限）由 Loop 模块自身的配置与策略决定：`LoopContext.limits` 在 `create` 时由 Loop 侧固化，Loop 在 Finalize 与硬门禁里判断是否耗尽。Runtime 不注入预算、不解释预算，也不提供第二套“运行截止时间”参数。

需要提前结束一次运行，调用方用 `abort(sessionId)`（只知会话时）或 `AgentHandle::abort_run(runId)`（持有句柄、要精确停某次 Run 时），取消后用 `wait` 取终态。这条路径不会伪造 Loop 的结果：`RunReport.outcome` 始终来自 Loop，Runtime 只在 `SubmissionReport` 里记录自己的调度事实（例如 `CancelledBeforeStart`、`NotProcessed(StartFailed)`）。

### 7.4 安全退出、panic 与超时

- **唯一的安全退出证明**：`run()` 正常返回、`LoopReport.run_id` 与当前 Run 一致、`cleanup` 无失败。`LoopStatus::Idle`、事件送达、调用方断开、超时都不算。
- **panic 隔离**：`run()` 在每 Run 的独立子任务里执行，worker 通过 `JoinHandle` 观测；panic 变成 `JoinError`，worker 存活并继续结算——当前输入 `NotProcessed(Faulted)`，实例置 `fault`。若直接在 worker 内 `await run()`，一次 panic 会让 worker 一起退出，这条输入就没有终态。
- **超时**：Loop 侧的清理没有超时参数，Runtime 用自己的 `drain_timeout` 兜底 `dispose` / `shutdown` 的等待。超时后保持 `Closing`（或 `Finishing`）并返回 `CleanupTimeout`，不发布虚假的 `Closed`。

## 8. 调度：单实例串行、Followup、Abort、Dispose

### 8.1 RunWorker：单实例唯一写入者

一个实例在任意时刻最多一个 worker 任务。`ensure_worker` 在状态锁内判断 `worker_active`，为 false 时置 true 并 spawn，保证并发 `runAgent` 不会 spawn 出两个 worker。

**worker 的作用域是单个 `AgentInstance`**：它串行化的是同一实例的 Run，不控制跨实例的并发。不同 Session 的实例各有自己的 worker，彼此并行执行；Runtime 没有全局 Run 并发池，也没有“Run 锁”。实例数量的上限是独立的 `RuntimeConfig.max_instances`，超限直接返回 `InstanceLimit`，不排队。

```rust
fn ensure_worker(inst: &Arc<AgentInstance>) {
    let mut s = inst.state.lock();
    if s.worker_active || s.lifecycle != InstanceLifecycle::Active || s.fault.is_some() { return; }
    s.worker_active = true;
    s.worker = Some(tokio::spawn(run_worker(inst.clone())));
}
```

worker 退出条件只有三个：队列为空（`stop_worker` 置 `worker_active = false` 后返回）；实例进入 `Closing` 且未开启排空（立即取消队列并退出）；worker 观察到 `Faulted`。Graceful 关闭会开启排空，worker 消费完队列后才退出。退出前把 `worker` 句柄置空。

worker 不在空队列上常驻等待，**空即退出、按需重新拉起**：`followup` 在状态锁内压入输入并检查 `worker_active`，为 false 就置 true 并 `spawn`；worker 只在锁内确认队列为空后才置 `worker_active = false` 并返回。两者共用同一把锁，因此不会出现“worker 刚判空返回、输入刚入队却没人消费”的丢唤醒，也不需要通知对象或超时轮询。

监督职责在此收敛为三点：

1. **panic 隔离。** 两级 `JoinHandle`：worker 的句柄由实例持有，`dispose` 时 join；每次 Run 的 `run()` 再包一层子任务，Runtime 观测它的 `JoinError`。Loop panic 只影响这一次 Run——该输入按 `NotProcessed(Faulted)` 结算、实例置 `fault`，worker 继续存活；只有 worker 自身 panic 才表现为实例级 `JoinError`。
2. **不悬挂等待者。** 每个 `SubmissionId` 最终都会写入 `OutcomeTable` 或被显式标记为实例故障；`dispose` 无法在超时内 join 时返回 `CleanupTimeout`，等待者收到明确的未完成状态。
3. **迟到结果隔离。** worker 只会拿到自己从队列取出的 `ActiveRun`；`LoopReport.run_id` 与当前 `ActiveRun.run_id` 不匹配时按迟到结果丢弃并置 `fault`，不污染已结算的事实。

### 8.2 Followup：同实例的下一条输入

![Followup 与串行 Run](./agent-runtime-design-v1.3-followup.svg)

<details>
<summary>Mermaid 源码</summary>

```text
sequenceDiagram
    participant H as Host
    participant R as AgentRuntime
    participant I as AgentInstance
    participant F as LoopFactory
    participant D as LoopHandle
    H->>R: runAgent(同 sessionId, prompt2, 相同 agentOptions)
    R->>R: 命中 Live 实例，规范化配置一致
    R->>I: followup(prompt2)
    I-->>R: Queued(position)
    R-->>H: RunAgentReceipt
    Note over I: Run 1 运行中，输入按 FIFO 排队
    D-->>I: LoopReport 1（cleanup 无失败）
    I->>I: 折算 RunReport 1、写入终态、唤醒等待者
    I->>F: create(LoopInput 2)
    I->>D: run()（新的句柄，新 RunId）
    D-->>I: LoopReport 2
```

</details>

- Followup 不引入新概念：它就是"同 `sessionId` 再调一次 `runAgent`"。实例命中即复用，`AgentContext` 不变，`RunId` 与 `SubmissionId` 各自新分配。
- 名字澄清：`followup()` 是实例的**接纳方法**，首次输入与后续输入都走它；业务语义上的"Followup"特指同一实例的后续输入。同名但不同层，读的时候按上下文区分。
- 严格 FIFO。不设优先级、不做插队；需要立即转向时先 `abort` 当前 Run，再 `runAgent`，语义清楚且不会形成两套队列规则。
- 队列上限由 `RuntimeConfig.max_pending_inputs` 统一控制；满时拒绝**新**输入，不丢已有输入。
- 当前 Run 没有安全退出（`safe_exit == false`）或实例已 `Closing` 时，队列输入不再启动，统一按 `NotProcessed(...)` 结算并通知等待者；`CancelledBeforeStart` 只用于“已预建 Pending 但未进入 Loop”的那一条输入。
- 同一实例的 Run 之间不合并上下文、不共享取消令牌、不共享 RunId；唯一共享的是 `AgentContext` 与实例级 `LoopFactory`，每个 Run 的 `LoopHandle` 各自独立。

| 前一 Run 的退出结果 | 队列处理 |
|---|---|
| `Completed` | 继续 FIFO |
| `Stopped(StopReason)` | 继续 FIFO。预算是按 Run 计的，停止只结束本次 Run，不禁止后续输入 |
| `Interrupted` 或已受理 Abort | 继续 FIFO。Abort 只结束当前 Run，队首输入以新的 Run 继续执行 |
| `Failed` | 不继续；队列输入按 `NotProcessed(Failed)` 结算，并保留失败原因 |
| `safe_exit == false` | 不继续；实例置 `fault`，队列输入按 `NotProcessed(Faulted)` 结算 |
| 实例 `Closing` | 不继续；队列输入按 `NotProcessed(Closing)` 结算 |

上表的“不继续”由 `finish_run` 在结算时一次完成：先按对应原因把队列输入写入终态，再让 worker 在锁内判空退出。这样 worker 的循环条件仍然只需要“队列空 / 停止排空 / fault”三条。

### 8.3 Abort

![Abort 调用链](./agent-runtime-design-v1.3-abort.svg)

<details>
<summary>Mermaid 源码</summary>

```text
sequenceDiagram
    participant H as Host
    participant R as AgentRuntime
    participant I as AgentInstance
    participant D as LoopHandle
    H->>R: abort(sessionId)
    R->>I: 目标实例与当前 Run 校验
    I->>I: abort_requested = true；只作用于当前 Run，不动队列
    I->>D: abort() + 触发取消令牌
    I-->>R: Accepted / AlreadyInterrupting / NotRunning / StaleRun
    R-->>H: AbortReceipt
    D-->>I: run() 返回 LoopReport（Interrupted）
    I->>I: 折算后再回收 ActiveRun；队列非空则启动新 Run，否则派生 Idle
```

</details>

```rust
pub enum AbortDisposition { Accepted, AlreadyInterrupting, NotRunning, StaleRun }
pub struct AbortReceipt { pub instance_id: AgentInstanceId, pub run_id: Option<RunId>, pub disposition: AbortDisposition }
```

| 时刻 | 行为 |
|---|---|
| Run 已预留但 worker 未取到 | 置 `abort_requested`，触发令牌；worker 在调用 `create` / `run()` 前检查，按 `CancelledBeforeStart` 结算，不产生 Run |
| Run 已进入 Loop | `handle.abort()` + 令牌双发；以 Loop 的实际收尾为准 |
| Run 已结束但尚未结算 | 接受 Abort，但不改写已有 `RunReport`；队列不受影响 |
| 队列中的输入 | 不属于当前 Run，Abort 不取消它们；当前 Run 结算后按 FIFO 继续启动 |
| Abort 期间的新 `runAgent` | 正常受理并排队（`Queued`）；当前 Run 结算后进入下一次 Run，不因中断被拒 |
| 空闲 / 落在两个 Run 之间 | `NotRunning`，不预置取消状态；队首输入照常启动 |
| 指定旧 RunId（句柄侧 `abort_run`） | `StaleRun`，不得重定向到当前 Run |
| `Closing` / `Closed` | `Closing` / `Disposed`，由关闭流程统一处理 |

`AbortDisposition::Accepted` 只代表"已登记并派发取消"，不代表已经退出。等待实际结果必须用 `wait_run(run_id)` 或 `wait(submission_id)`。Runtime 接受过 Abort 与 Loop 的真实结果是两条独立事实：前者只结束当前 Run 的调度，后者决定 `RunReport.outcome`，不互相改写，也都不波及排队输入。

**Abort 与 Dispose 的队列语义相反**：Abort 只停当前 Run，队列继续；Dispose 关闭实例，取消排队输入。这是刻意保留的差异——"停一下"和"关掉"不是同一个动作。

被取消的 Run 结束后，队首输入启动的是一次**全新的 Run**：新的 `RunId`、新 `create` 出来的 `LoopHandle` 与 `LoopContext`，不继承被取消 Run 的任何运行状态（不共享取消令牌、不共享 Turn 计数）。`AgentContext` 与 `AgentInstance` 不变，所以下一次 Run 仍复用同一实例与会话。

### 8.4 Dispose

![Dispose 流程](./agent-runtime-design-v1.3-dispose.svg)

<details>
<summary>Mermaid 源码</summary>

```text
flowchart TD
    A["dispose(sessionId)"] --> B{"实例存在且代际匹配?"}
    B -->|否| Z["NotFound / StaleInstance"]
    B -->|是| C["lifecycle = Closing，拒绝新输入"]
    C --> D["结算当前 Run：Pending 直接取消，Running 发协作取消"]
    D --> E["取消并结算 pending_inputs 中的排队输入"]
    E --> F{"worker 已 join 且 LoopReport 已折算?"}
    F -->|否，超时| K["保持 Closing，返回 CleanupTimeout"]
    F -->|是| G["try_remove(sessionId, instanceId) 摘除映射"]
    G --> H["lifecycle = Closed，发布 Disposed"]
    H --> I["唤醒 dispose 等待者"]
```

</details>

每条输入按 `SubmissionId` 只结算一次：若 `active` 已是 `Pending`，它对应的队首输入在“结算当前 Run”这一步已处理，后续“取消排队输入”必须跳过它，避免同一输入出现两个终态。

Dispose 与 Abort 的区别：Dispose 关闭实例、移出映射、释放实例级资源；它**不**卸载会话、不删除会话数据、不影响会话插件内存。重复 `dispose` 复用同一完成等待（`OnceCell` 语义），不重复释放。Dispose 后旧 `AgentHandle` 只能读取未过期的历史终态，不能控制新实例。

### 8.5 Runtime Shutdown

```rust
pub enum RuntimeLifecycle { Open, Closing, Closed }
pub enum ShutdownMode { Graceful, AbortActive }
```

1. 原子切换门禁 `Open → Closing`：拒绝新建实例与新的 `runAgent`；创建中的请求要么在门禁关闭前完成发布，要么在发布点被拒绝。
2. `Graceful`：已接纳的输入继续排空。实例进入 `Closing` 时带上排空标记：入口立即关闭（新 `runAgent` 被拒绝），worker 按 FIFO 消费完队列后才退出并收敛为 `Closed`。
3. `AbortActive`：不开启排空。先结算当前 Run（Pending 直接取消、Running 发协作取消），再取消排队输入，按 `SubmissionId` 去重后进入清理。
4. 并发对所有实例发起关闭，等待每个实例 `Closed`。
5. 全部清理完成后发布 `Closed`；超时返回 `CleanupTimeout` 并保持 `Closing`，不谎报资源已释放。重复 Shutdown 继续等待同一完成，不重新开放入口。

Shutdown 不是“对每个实例批量 dispose”：`dispose` 面向单个实例，直接取消排队输入；`shutdown` 面向整个 Runtime，先关门禁再逐个实例收敛，且 `Graceful` 会先排空队列。只有 `AbortActive` 才表现为“批量取消后关闭”。两者的共同点是都不触碰会话——会话插件的内存对象与落盘数据由它自己管理。

## 9. 状态与快照

### 9.1 AgentStatus 是派生值

```rust
pub enum AgentStatus {
    Idle,
    Running,
    Interrupting,
    Faulted,
    Disposing,
    Disposed,
}

pub struct AgentSnapshot {
    pub identity: AgentIdentity,
    pub status: AgentStatus,
    pub active_run: Option<RunId>,
    pub loop_status: Option<LoopStatus>,
    pub abort_requested: bool,
    pub queued_inputs: usize,
    pub version: u64,
}

fn derive_agent_status(s: &InstanceState) -> AgentStatus {
    match s.lifecycle {
        InstanceLifecycle::Closed => return AgentStatus::Disposed,
        InstanceLifecycle::Closing => return AgentStatus::Disposing,
        InstanceLifecycle::Active => {}
    }
    if s.fault.is_some() { return AgentStatus::Faulted; }
    if let Some(run) = &s.active {
        if run.abort_requested || run.observed_loop_status == Some(LoopStatus::Interrupting) {
            return AgentStatus::Interrupting;
        }
    }
    if s.active.is_some() || s.worker_active || !s.pending_inputs.is_empty() {
        return AgentStatus::Running;
    }
    AgentStatus::Idle
}
```

优先级：`Disposed > Disposing > Faulted > Interrupting > Running > Idle`。它不存储、不迁移、不能直接写入；任何 `set_status` 式入口都不存在。`LoopStatus` 取自 `LoopHandle::status()`，可能比 Loop 权威值略迟，只参与派生，不作为启动门禁。

| 事实 | 权威层 | 写入者 |
|---|---|---|
| `InstanceLifecycle` | Runtime | RunWorker / dispose 流程 |
| `pending_inputs`、`active Run`、`abort_requested` | Runtime | RunWorker / abort 流程 |
| `LoopStatus` | Loop 模块 | `LoopControl`（经 `LoopHandle::status()` 观测） |
| `AgentStatus` | Runtime 对外视图 | 纯派生 |

### 9.2 状态快照与日志

状态以 `watch` 发布最新快照，允许合并中间变化；订阅者变慢不得阻塞 worker，丢弃中间值、从下一次快照恢复即可。`subscribe_status` 返回该 watch 的接收端，快照只反映派生结果，不承担状态迁移。

日志建议字段：`runtime_id`、`session_id`、`agent_instance_id`、`run_id`、`submission_id`、`queue_depth`、`status`、`outcome`、`error_code`、`duration`；默认不记录完整输入与敏感上下文。

### 9.3 等待与完成记录

```rust
pub struct SubmissionReport {
    pub submission_id: SubmissionId,
    pub run_id: Option<RunId>,
    pub outcome: SubmissionOutcome,
    pub abort_requested: bool,
    pub errors: Vec<AgentErrorInfo>,
}

pub enum SubmissionOutcome {
    Executed(RunReport),
    CancelledBeforeStart,
    NotProcessed(NotProcessedReason),
}

pub enum NotProcessedReason {
    Failed,
    StartFailed,
    Faulted,
    Closing,
}
```

等待在实例内完成：`wait` 先查 `OutcomeTable`，命中直接返回；未命中则在同一把锁内注册等待者，避免"先查后注册"错过终态。终态保留量与 TTL 可配置；过期返回 `ReportExpired`，未知标识返回 `UnknownId`，都不解释成成功。`wait_run` 只在存在 `RunReport` 时返回报告；该 Run 因 `create` 失败或 panic 没有报告时，分别返回 `LoopCreateFailed` / `WorkerFaulted`，不以伪造报告冒充成功。`wait_idle` 只能等待"当前派生状态为 Idle"，可能错过短暂空闲，不能用于判断特定输入完成。

## 10. 配置与错误模型

```rust
pub struct RuntimeConfig {
    pub max_instances: usize,
    pub max_pending_inputs: usize,
    pub creation_timeout: Duration,
    pub drain_timeout: Duration,
    pub outcome_retention: Duration,
    pub outcome_capacity: usize,
    pub default_model: ModelRef,
    pub default_tool_policy: ToolPolicy,     // 默认 allow = None、deny 为空
}

pub enum AgentError {
    InvalidInput, ConfigError,
    NotFound, Closing, ClosingDuringCreation, Disposed, RuntimeClosed,
    InstanceLimit, QueueFull, CreationTimeout, WorkerFaulted, InstanceFaulted,
    LoopCreateFailed,
    SessionUnavailable, SessionLoadFailed, SessionCreateFailed, SessionNotFound,
    AgentOptionsConflict,
    StaleInstance,
    CleanupTimeout, ReportExpired, UnknownId,
}
```

`WorkerFaulted` 表示 worker 任务 panic / join 失败（或 `run()` 抛出 `JoinError`）；`InstanceFaulted` 表示实例已处于 `Faulted` 子态，拒绝新输入。两者都保留实例与映射，等待 `dispose` 收敛，绝不静默重建同名实例。`LoopCreateFailed` 表示 `LoopFactory::create` 返回 `LoopCreateError`：该输入未进入 Loop，实例不受影响。`creation_timeout` 约束第一、二步的总时长（构造 + 会话准备），`drain_timeout` 约束 `dispose` / `shutdown` 等待 worker 退出的时长。

| Rust 错误 | 对外错误码 | 场景 |
|---|---|---|
| `InvalidInput` | `agent.runtime.invalid_input` | 必填缺失、身份自引用、附件格式非法 |
| `ConfigError` | `agent.runtime.config_error` | 默认模型/工作区缺失，插件配置非法 |
| `NotFound` | `agent.runtime.instance_not_found` | 按 `sessionId` 找不到实例 |
| `Closing` / `Disposed` | `agent.runtime.instance_closing` / `.disposed` | 实例已进入关闭或已关闭 |
| `RuntimeClosed` | `agent.runtime.shutting_down` | Runtime 门禁已关闭 |
| `InstanceLimit` / `QueueFull` | `agent.runtime.instance_limit` / `.queue_full` | 容量拒绝 |
| `CreationTimeout` | `agent.runtime.creation_timeout` | 构造 + 会话准备超过 `creation_timeout` |
| `ClosingDuringCreation` | `agent.runtime.instance_closing` | 实例在发布前已被关闭 |
| `SessionUnavailable` / `SessionLoadFailed` / `SessionCreateFailed` | `agent.runtime.session_unavailable` / `.session_load_failed` / `.session_create_failed` | 查询、恢复或创建会话失败 |
| `SessionNotFound` | `agent.runtime.session_not_found` | 复用已有实例时查询到会话不存在 |
| `AgentOptionsConflict` | `agent.runtime.options_conflict` | 同 Session 实例配置不一致 |
| `StaleInstance` | `agent.runtime.stale_instance` | 旧实例句柄或代际过期 |
| `LoopCreateFailed` | `agent.runtime.loop_create_failed` | `LoopFactory::create` 失败，输入未进入 Loop |
| `CleanupTimeout` | `agent.runtime.cleanup_timeout` | Dispose / Shutdown 清理超时 |
| `WorkerFaulted` / `InstanceFaulted` | `agent.runtime.worker_faulted` / `.instance_faulted` | worker panic / 实例已被标记为不可用 |
| `ReportExpired` / `UnknownId` | `agent.runtime.report_expired` / `.unknown_id` | 完成记录已回收或标识未知 |

错误只透出分类、稳定的对外码和关联标识，原始依赖细节留在内部诊断。所有错误都是"对本次调用的确定回答"：不存在既没有错误也没有终态的被受理输入。

## 11. Rust 模块划分

```text
agent-plugin/
└── src/
    ├── lib.rs               # 插件注册/卸载：装配两个模块、注入会话端口
    ├── runtime/
    │   ├── mod.rs           # AgentRuntime：runAgent / abort / status / dispose / shutdown
    │   ├── request.rs       # RunAgentRequest / AgentOptions / Prompt
    │   ├── context.rs       # AgentContext / AgentIdentity
    │   ├── registry.rs      # map<SessionId, AgentInstance> / Creating 占位 / publish / try_remove
    │   ├── factory.rs       # 规范化配置、构造实例（不加载会话）
    │   ├── session.rs       # SessionPlugin 端口 / SessionPresence / SessionReadiness
    │   ├── instance.rs      # AgentInstance / PendingInputs / ActiveRun / RunWorker / OutcomeTable
    │   └── status.rs        # AgentSnapshot / AgentStatus 派生 / watch
    └── agent_loop/
        ├── mod.rs           # 门面：re-export LoopFactory / LoopHandle / LoopReport（Runtime 的唯一依赖面）
        ├── handle.rs        # LoopFactory 的具体实现 + LoopHandle（每个 Run 一个，绑定 RunId）
        ├── control.rs       # LoopControl（Loop 私有）
        └── context.rs       # LoopContext（Loop 私有，Runtime 不可见）
```

`LoopFactory` 由 **Loop 模块自己实现**（`agent_loop/handle.rs`，经 `mod.rs` 导出）；Runtime 侧只持有注入的 `Arc<dyn LoopFactory>`，不构造 `LoopEngine` / `LoopContext` 等内部对象。装配顺序是：`lib.rs`（组合根）解析配置 → 构造 `LoopFactory` → 注入 `AgentFactory` → `AgentFactory` 构造 `AgentInstance` 时写入 `loop_factory` 字段。

`agent_loop/` 的其余内部模块（Turn、Phase、Finalize、Continuation、Lifecycle）按 Loop V5 的模块结构组织，Runtime 不引用：`runtime` 只依赖 `LoopFactory::create`、`LoopHandle::{run, abort, status}` 与 `LoopReport`。

`lib.rs` 是唯一的装配点：解析配置、创建注册表与状态 watch、注入会话端口，并注册 Runtime 服务。`runtime` 依赖 `agent_loop` 的公开入口；反向依赖禁止。插件卸载调用 Runtime 的 `shutdown`，等待实例全部 `Closed` 后再释放服务与端口。

## 12. 核心不变量

1. 同一 Runtime、同一 Session 同时最多一个 `Live` 实例；创建占位也必须排他。
2. `AgentContext` 在实例创建时构造一次，跨 Run 使用同一 `Arc`；运行级参数不得写回 Context。
3. 会话数据只存在于会话插件；Runtime 不加载、不缓存、不复制会话历史。
4. `runAgent` 的四步顺序固定：实例 → 会话 → 映射 → `runLoop`；任何一步失败都在该步收敛，不跨越进入下一步。
5. 同一实例同一时刻最多一个活动 Run；只有 `run()` 返回且 `safe_exit == true`，才能启动下一 Run。
6. 每一条已受理的 `SubmissionId` 都有确定且唯一的终态，或明确处于"尚未安全终结"的可见状态；结算按 `SubmissionId` 幂等。
7. Runtime 不写 `LoopStatus`；`AgentStatus` 只派生，不存在直接写入入口。
8. Abort 可以发生在 Run 预留之后、`run()` 返回之前的任何时刻；Abort 受理不改写已有 `LoopReport`。
9. Abort 只作用于当前 Run；排队输入不因 Abort 被取消，在 `run()` 返回后继续以新的 Run 执行。
10. Dispose 必须完成"停止接收 → 取消 → join → 移出映射"；执行侧即使仍持有 `AgentContext` 的 `Arc`，也不代表实例仍可运行。
11. 不持注册表锁、也不持跨越 `await` 的状态锁，去调用会话插件或 Loop。
12. `LoopStatus::Idle`、调用方断开、超时都不能作为"Run 已安全退出"的证明。
13. 若 `active` 为 `Pending`，它对应的输入必定是 `pending_inputs` 的队首；两者在同一状态锁内推进。
14. 一个 `RunId` 只对应一个 `LoopHandle`、一次 `run()`；句柄不跨 Run 复用，`create` 不执行任何业务。
15. `RunReport` 只能由 `LoopReport` 折算产生；Runtime 不合成 `LoopOutcome`，也不解析错误文本。
16. 迟到结果与控制一律按 `(agent_instance_id, run_id)` 校验，不匹配即丢弃。

## 13. 验收与测试矩阵

| ID | 场景 | 预期 |
|---|---|---|
| T01 | 并发 `runAgent` 同一 Session | 只构建并发布一个实例；会话只准备一次；其余请求共享结果 |
| T02 | 不同 Session 并发运行 | 实例、上下文、队列、Run 完全隔离 |
| T03 | 工厂构造失败 | 不插入残留占位；等待者收到同一错误；可重试 |
| T04 | 查询为 `Absent` 后创建会话失败 | 未发布实例被回收；映射无 `Live` 条目；不调用 Loop |
| T05 | 查询为 `Persisted` 后恢复失败 | 本次请求失败；实例与映射保持原状；可重试 |
| T06 | 查询为 `InMemory` | 不调用 create/resume；实例复用；正常回执 |
| T07 | 同一实例跨三次 Run | `AgentContext` 引用一致；`RunId` 各不相同 |
| T08 | 空闲 `runAgent` | 回执 `Started(runId)`，Run 立即开始 |
| T09 | 忙碌 `runAgent` | 回执 `Queued(position)`；不启动第二个活动 Run |
| T10 | Followup 切换 | 前 Run 结算后才启动；不发布虚假 Idle；无输入丢失 |
| T11 | 队列满 | 拒绝新输入 `QueueFull`；已有输入不丢 |
| T12 | 预留后、进入 Loop 前 Abort | 不调用 Loop；按 `CancelledBeforeStart` 结算 |
| T13 | 运行中 Abort | 令牌与 `LoopHandle::abort()` 都生效；`LoopReport` 保留真实结果，`RunReport` 不改写 |
| T14 | 旧 RunId Abort | 返回 `StaleRun`；不影响当前 Run |
| T15 | 旧实例 Handle Abort | 返回 `StaleInstance`；不影响同 Session 新实例 |
| T16 | Abort 与 Run 完成竞争 | 已结算的 `RunReport` 不被改写；当前 Run 结束后队列继续以新 Run 执行 |
| T17 | Dispose 与 `runAgent` 并发 | 新输入被拒绝；已在途输入有终态；不出现新旧实例重叠 |
| T18 | Dispose 后 Loop/Handler 仍持有 Context `Arc` | 只读身份可读；控制端口返回 `Disposed`；不能复活实例 |
| T19 | Dispose 不卸载会话 | 会话插件内存对象仍在；再次 `runAgent` 复用会话、新建实例 |
| T20 | 关闭超时 | 保持 `Closing`，返回 `CleanupTimeout`；不发布 `Closed` |
| T21 | `ShutdownMode::Graceful` | 排空已受理输入后关闭；新请求 `RuntimeClosed` |
| T22 | `ShutdownMode::AbortActive` | 活动 Run 与队列被取消并结算；随后关闭 |
| T23 | `run()` panic | 子任务 `JoinError` 被观测；该输入 `NotProcessed(Faulted)`；实例置 `fault`，`dispose` 后才 `Closing → Closed`；等待者不悬挂；已结算结果不被覆盖 |
| T24 | `LoopReport.cleanup` 有失败 | `safe_exit == false`；不启动下一 Run；实例置 `fault`，`Faulted` 并拒绝新输入 |
| T25 | 重复提交同一 `prompt` | 无幂等去重：两条独立输入、两个 `SubmissionId`，按 FIFO 各执行一次 |
| T26 | 同 Session 不同 `AgentOptions` | `AgentOptionsConflict`；发生在会话查询之前 |
| T27 | 调用方放弃等待 | 已受理输入继续执行；结果可后查；Runtime 不因此取消 Run，也不产生"超时"终态 |
| T28 | 状态派生优先级 | `Disposing/Disposed` 覆盖运行态；`Faulted` 覆盖 `Interrupting` |
| T29 | 完成记录过期 | `ReportExpired`，不返回成功 |
| T30 | 查询 `Absent` 后并发创建 | 仅一个 `createSession` 成功；其余收到 `AlreadyExists` 并回退一次 `resumeSession`，不重复创建 |
| T31 | 复用已有实例但会话不存在 | 返回 `SessionNotFound`；不静默新建、不改写实例 |
| T32 | `toolPolicy` 边界 | `allow = Some([])` 禁用全部工具；`deny` 优先于 `allow`；Runtime 不执行判定，交由工具/权限模块 |
| T33 | Abort 后仍有排队输入 | 当前 Run 取消；队首输入以新 RunId、新 `create` 出的句柄与新 LoopContext 启动，不丢输入、不继承取消状态 |
| T34 | `create` 返回 `LoopCreateError` | 该输入 `NotProcessed(StartFailed)`，`run_id` 保留；实例保持 `Active`；后续输入照常执行 |
| T35 | `LoopReport` 折算 | `outcome` 原样透出；`turn_count` = `turns.len()`；`usage` / `errors` 直取；`safe_exit` 由 `cleanup` 决定 |
| T36 | `run()` panic | 子任务 `JoinError` 被观测；worker 存活；该输入 `NotProcessed(Faulted)`；`wait_run` 返回 `WorkerFaulted` |
| T37 | `LoopReport.run_id` 不匹配 | 报告被丢弃；实例置 `fault`；不覆盖已结算的终态 |
| T38 | `create` 后未 `run()` 即放弃 | 句柄直接丢弃；不调用 `abort()`；该输入 `CancelledBeforeStart` |

### 13.1 接口覆盖核对

| 边界 | Rust 责任锚点 | 验收场景 |
|---|---|---|
| 统一运行入口、参数校验与配置一致性 | `runtime::AgentRuntime::run_agent`、`runtime::request::RunAgentRequest` | T08、T25、T26、T32 |
| 实例创建/复用与映射维护 | `runtime::registry::AgentRegistry::acquire/publish/try_remove`、`runtime::factory::AgentFactory::build` | T01、T03、T04、T17、T19、T30 |
| 会话查询、创建、恢复的语义与失败 | `runtime::session::SessionPlugin::query_session/resume_session/create_session` | T04、T05、T06、T30、T31 |
| 上下文跨 Run 稳定与 Loop 调用 | `runtime::context::AgentContext`、`runtime::instance::build_loop_input`、`agent_loop::LoopFactory::create` / `LoopHandle::run` | T07、T10、T34、T35 |
| 串行 Run、取消与关闭 | `runtime::instance::RunWorker`、`agent_loop::LoopHandle::abort` / `status` | T08–T16、T20–T23、T27、T33 |
| 安全退出与故障隔离 | `runtime::instance::run_once`（子任务 + `JoinError`）、`safe_exit` 折算 | T23、T24、T36、T37 |

## 14. 实施顺序与 V1.2 差异

### 14.1 实施顺序

1. `AgentContext`、`AgentOptions` 规范化、`AgentInstance` 骨架与 `AgentRegistry` 占位/发布/按代际摘除；用并发 `runAgent` 验证只创建一个实例。
2. 接入会话端口的 `querySession` / `resumeSession` / `createSession` 与失败回滚；验证"查询先行、存在恢复、缺失创建"以及一次竞态回退。
3. `PendingInputs` + `RunWorker` + `LoopFactory::create` / `LoopHandle::run` 接缝；实现 `Started/Queued` 回执、`LoopReport` 折算、Run 结算与 `wait`。
4. Abort、Dispose、Shutdown、worker 故障监督与状态派生；补齐状态快照与完成记录。
5. 容量、超时与压力测试；校准 `QueueFull`、`CreationTimeout`、`CleanupTimeout`、`ReportExpired` 的边界。

### 14.2 V1.2 → V1.3 变更摘要

| 项目 | V1.2 | V1.3 |
|---|---|---|
| 运行入口 | `runAgent` 已替代 `submit`；仍保留 `SubmissionId` / `SubmissionReport` 输入标识 | `runAgent` 为唯一入口；回执统一为 `RunAgentReceipt`，输入标识只保留 `SubmissionId` |
| 执行逻辑 | 实例 → 会话 → 发布 → Coordinator 受理 → 监督启动 | 实例 → 会话 → 映射 → `runLoop(agentContext)` 四步 |
| 入参 | `sessionId`、`prompt`、`agentOptions`（8 字段） | 去掉 `canUseTools`、`loopLimits`；增补 `model`、`toolPolicy`；工作区、运行预算、队列容量都不作为 Agent 参数 |
| 上下文 | 含 `scope`、`loop_limits`、`can_use_tools`、`services` | 去掉 `scope`、`loop_limits`、`can_use_tools`、`services`；补 `model`、`tool_policy`；只保留纯数据 |
| 实例驱动 | AgentCoordinator 命令总线 + TaskSupervisor | 单 RunWorker 任务 + `Mutex<InstanceState>` 短临界区 |
| 监督 | 独立组件负责启动许可、join、退出证明 | 两级 `JoinHandle` + `LoopReport` 折算 + `(instanceId, runId)` 校验，约束保留、组件取消 |
| 作用域 | AgentScope 承担注册与释放 | 去掉；实例生命周期即边界，扩展点归 Loop |
| 状态 | `Idle/Running/Interrupting/RequireAction/Disposing/Disposed` | 增加 `Faulted`；`RequireAction` 交由交互/权限模块投影，Runtime 不聚合 |
| 会话 | 已由会话插件持有 | 强化为显式约束：加载只发生在会话插件，Runtime 无任何会话数据副本 |
| 会话准备 | 单一 `createOrResumeSession` 端口 | 拆成 `querySession` / `resumeSession` / `createSession`：先查询存在性，再二选一 |
| 幂等与追踪 | `clientRequestId` 请求去重、请求级标识 | 本版移除；重复调用按新输入处理，去重与追踪由调用方或适配层负责 |
| Action 聚合 | 可选 ActionProjection | 移除；Runtime 只透传，不聚合 |
| Steer / Redirect | 未定义 | 明确不在 Runtime；需要立即转向用 `abort` + `runAgent` |

### 14.3 待评审项

- `max_pending_inputs` 与 `outcome_capacity` 的默认值，以及实例上限与工作区配额是否需要在 Runtime 之外再分一层。
- 实例空闲后是否引入 TTL 自动回收（当前明确不做，实例常驻直到 `dispose` 或 Runtime 关闭）。
- `AgentOptions` 规范化规则中，`system_prompt` 与 `extras` 的空白/空对象归一化是否足够，避免"语义相同但比较不等"导致误报冲突。
- `safe_exit` 判据要求 `LoopReport.cleanup` 能看出"全部监听器成功"。若 Loop 侧只汇总失败而不暴露失败项，Runtime 需要在联调前与 Loop 对齐该字段的可判定形态（否则只能把"有失败"与"未完成"合并处理）。
- `create` 后未 `run()` 即放弃的句柄：Runtime 直接丢弃。若 Loop 侧的 `create` 可能持有需显式释放的资源，需要 Loop 提供取消或 `Drop` 语义，避免准备阶段漏资源。
- 创建会话所需的初始属性（工作区、标题、初始 metadata）由会话管理侧的创建配置决定；若后续确认需要 Runtime 透传，再扩展 `create_session` 参数，当前不预留空结构。
- `ToolPolicy` 的 allow / deny 与权限模块既有规则如何合并（交集、并集还是权限优先）需要与工具/权限模块对齐；Runtime 只规范化并透传，不定义合并规则。

### 14.4 与 Loop V5 的接缝对齐（本版修订）

V1.3 初稿的 Loop 接入契约按 V1.2 的门面写法（`LoopEngine::run_loop` 返回 `RunReport`）。Loop V5 把入口拆成 `create` + `run` 并以 `LoopReport` 交付结果，本版据此修订：

| 项目 | 修订前 | 本版（对齐 Loop V5） |
|---|---|---|
| Loop 入口 | `LoopEngine::run_loop(ctx, RunInput) -> Result<RunReport, LoopError>` | `LoopFactory::create(LoopInput)` + `LoopHandle::run() -> LoopReport` |
| 实例依赖 | `AgentInstance.loop_engine: Arc<LoopEngine>` | `AgentInstance.loop_factory: Arc<dyn LoopFactory>` + `ActiveRun.binding` |
| 控制面 | 同步 `LoopControl::{status, abort(run_id), request_stop}` | `LoopHandle::{status, abort}`（`abort` 为异步）+ `LoopInput.cancel` |
| 结果来源 | `RunReport` 由 Loop 直接返回 | `RunReport` 由 `LoopReport` 折算；`safe_exit` 由 `cleanup` 派生 |
| 错误类型 | `LoopErrorInfo` | `LoopError`（Loop 侧结构化错误原样透出） |
| 用量类型 | `Usage` | `UsageSummary`（`LoopReport.usage` 直取） |
| 启动失败 | 与运行失败合并为"失败终态" | `create` 失败 → `NotProcessed(StartFailed)`；实例不受影响 |
| panic | worker 内直接 `await`，panic 会带走 worker | 每 Run 独立子任务 + `JoinHandle`，panic → `NotProcessed(Faulted)` + 实例 `fault` |
| 新增类型 | — | `RunBinding`、`RunExit`、`UnsafeExit`、`NotProcessedReason::StartFailed`、`AgentError::LoopCreateFailed` |

对齐后的判定口径只有一句话：**Runtime 只认 `run()` 返回的 `LoopReport`，只折算、不改写；`safe_exit` 是启动下一 Run 的唯一证明。**

## 15. 附录：数据结构、类图与阶段映射

本章把散落在各节的数据结构集中展示：先给阶段编号，再给三张类图，再逐类说明字段，最后给出“阶段标注的总体时序图”和阶段—类型矩阵。**本章不引入新设计**，只做汇总与索引；与正文冲突时以正文为准。

### 15.1 阶段编号

| 编号 | 阶段 | 触发点 | 一句话 |
|---|---|---|---|
| S0 | 启动与配置 | 插件激活 | 解析 `RuntimeConfig`，装配注册表、会话端口与 Runtime 服务 |
| ① | 实例构建/复用 | `runAgent` 第一步 `acquire` | 抢占位、构造或复用 `AgentInstance` 与 `AgentContext` |
| ② | 会话准备 | 第二步 | `querySession` → `resumeSession` / `createSession` |
| ③ | 映射发布 | 第三步 `publish` | `Creation → Live`，实例对外可见 |
| ④ | 输入接纳 | 第四步 `followup` | 分配 `SubmissionId`，入 `pending_inputs`，必要时预建 `ActiveRun(Pending)` |
| ⑤ | Run 执行 | worker 取队首后 | `ActiveRun(Pending → Running)`，`create` → `run()` → 折算 |
| ⑥ | Run 结算 | `RunReport` 返回后 | 写 `OutcomeTable`、生成 `SubmissionReport`、回收 `ActiveRun` |
| ⑦ | 控制与观测 | `abort` / `dispose` / `status` / `wait`，贯穿 | `AbortReceipt`、`AgentSnapshot`、`AgentError` |

### 15.2 类图

#### 15.2.1 图 A · 入口、配置、实例与会话端口（S0 / ① / ② / ④）

![数据结构类图 A：入口、配置、实例与会话端口](./agent-runtime-design-v1.3-data-model-entry.svg)

<details>
<summary>Mermaid 源码</summary>

```text
classDiagram
    class RunAgentRequest {
      +SessionId session_id
      +Prompt prompt
      +AgentOptions agent_options
    }
    class Prompt {
      +String text
      +Vec~Attachment~ attachments
    }
    class AgentOptions {
      +AgentId agent_id
      +Option~AgentId~ parent_agent_id
      +String agent_name
      +AgentType agent_type
      +String system_prompt
      +AgentExtras extras
      +Option~ToolPolicy~ tool_policy
      +Option~ModelRef~ model
    }
    class ToolPolicy {
      +Option~Vec~ToolName~~ allow
      +Vec~ToolName~ deny
    }
    class RuntimeConfig {
      +usize max_instances
      +usize max_pending_inputs
      +Duration creation_timeout
      +Duration drain_timeout
      +Duration outcome_retention
      +usize outcome_capacity
      +ModelRef default_model
      +ToolPolicy default_tool_policy
    }
    class AgentContext {
      +AgentId agent_id
      +Option~AgentId~ parent_agent_id
      +String agent_name
      +AgentType agent_type
      +String system_prompt
      +ToolPolicy tool_policy
      +SessionId session_id
      +AgentExtras extras
      +AgentInstanceId agent_instance_id
      +RuntimeId runtime_id
      +ModelRef model
    }
    class AgentIdentity {
      +RuntimeId runtime_id
      +SessionId session_id
      +AgentInstanceId agent_instance_id
    }
    class Creation {
      +AgentInstanceId instance_id
      +OnceCell cell
      +Notify waiters
    }
    class Acquired {
      <<enumeration>>
      Live
      Creating
      Joining
    }
    class AgentInstance {
      +AgentCtx context
      +Arc~LoopFactory~ loop_factory
      +Mutex~InstanceState~ state
      +usize max_pending_inputs
    }
    class SessionPlugin {
      <<interface>>
      +query_session()
      +resume_session()
      +create_session()
    }
    class SessionPresence {
      <<enumeration>>
      InMemory
      Persisted
      Absent
    }
    class SessionReadiness {
      <<enumeration>>
      Created
      Resumed
      AlreadyInMemory
    }
    class RunAgentReceipt {
      +SubmissionId submission_id
      +AgentInstanceId instance_id
      +RunDisposition disposition
    }
    class RunDisposition {
      <<enumeration>>
      Started
      Queued
    }
    RunAgentRequest --> Prompt
    RunAgentRequest --> AgentOptions
    AgentOptions --> ToolPolicy
    RuntimeConfig --> ToolPolicy : default_tool_policy
    RuntimeConfig --> AgentOptions : 补全缺省
    AgentOptions ..> AgentContext : 规范化 + 补全
    AgentContext --> AgentIdentity : identity()
    Creation ..> AgentInstance : Factory 构造
    Acquired --> Creation
    Acquired --> AgentInstance
    AgentInstance --> AgentContext
    SessionPlugin --> SessionPresence
    SessionPlugin --> SessionReadiness
    RunAgentRequest ..> RunAgentReceipt : 受理后返回
    RunAgentReceipt --> RunDisposition
```

</details>

读图要点：

- `RunAgentRequest` 是唯一入口载体，`Prompt` 与 `AgentOptions` 是它的两个子结构；`AgentOptions` 之后不再单独出现。
- `RuntimeConfig` 只做两件事：为 `AgentOptions` 补缺省、提供全局容量与超时；它不进入 `AgentContext`。
- `AgentContext` 一旦构造完成即固定（同 `Arc` 跨 Run），字段全部是数据，没有服务端口。
- `Creation` / `Acquired` 只存在于创建事务期间：创建完成后 `Creation` 被 `Live` 取代，`Acquired` 不再出现。
- `SessionPlugin` 的三个方法分别配合 `SessionPresence`（查询结果）与 `SessionReadiness`（操作结果）。

#### 15.2.2 图 B · 实例运行时状态（④ / ⑤ / ⑥）

![数据结构类图 B：实例运行时状态](./agent-runtime-design-v1.3-data-model-runtime.svg)

<details>
<summary>Mermaid 源码</summary>

```text
classDiagram
    class AgentInstance {
      +AgentCtx context
      +Arc~LoopFactory~ loop_factory
      +Mutex~InstanceState~ state
      +usize max_pending_inputs
    }
    class InstanceState {
      +InstanceLifecycle lifecycle
      +Option~InstanceFault~ fault
      +VecDeque~AcceptedInput~ pending_inputs
      +Option~ActiveRun~ active
      +bool worker_active
      +Option~JoinHandle~ worker
      +u64 next_submission_seq
      +u64 next_run_seq
      +OutcomeTable outcomes
      +u64 version
    }
    class InstanceLifecycle {
      <<enumeration>>
      Active
      Closing
      Closed
    }
    class AcceptedInput {
      +SubmissionId submission_id
      +Prompt prompt
    }
    class ActiveRun {
      +RunId run_id
      +SubmissionId submission_id
      +RunStage stage
      +CancellationToken cancellation
      +Option~RunBinding~ binding
      +bool abort_requested
      +Option~LoopStatus~ observed_loop_status
    }
    class RunStage {
      <<enumeration>>
      Pending
      Running
      Finishing
    }
    class RunInput {
      +RunId run_id
      +SubmissionId submission_id
      +Prompt prompt
      +CancellationToken cancellation
    }
    class RunReport {
      +RunId run_id
      +LoopOutcome outcome
      +u32 turn_count
      +UsageSummary usage
      +bool safe_exit
      +Vec~LoopError~ errors
    }
    class RunBinding {
      +RunId run_id
      +Arc~LoopHandle~ handle
    }
    class RunExit {
      <<enumeration>>
      Report
      StartFailed
      Unsafe
    }
    AgentInstance *-- InstanceState
    InstanceState *-- AcceptedInput : pending_inputs
    InstanceState o-- ActiveRun : active
    InstanceState --> InstanceLifecycle
    ActiveRun --> RunStage
    ActiveRun --> RunBinding : binding
    RunInput --> Prompt : 本次输入
    ActiveRun ..> RunInput : 启动时构造
    RunReport ..> ActiveRun : 结算依据
    RunExit --> RunReport : Report 时
```

</details>

读图要点：

- `AgentInstance` 只有一个 `InstanceState`；所有调度事实都在后者内部，加锁的对象也是它。
- `pending_inputs` 可以有 N 条 `AcceptedInput`；`active` 至多 1 条 `ActiveRun`，这是“同一实例最多一个 Run”的结构表达。
- `ActiveRun` 与 `RunReport` 是**同一次 Run 的两端**：前者记录调度事实，后者记录执行结果；两者都按 `RunId` 关联。
- `RunInput` 不是存储结构，只在 `create` 前组装为 `LoopInput`，包含本次输入与取消令牌。

#### 15.2.3 图 C · 结果、控制与观测（⑥ / ⑦）

![数据结构类图 C：结果、控制与观测](./agent-runtime-design-v1.3-data-model-result.svg)

<details>
<summary>Mermaid 源码</summary>

```text
classDiagram
    class SubmissionReport {
      +SubmissionId submission_id
      +Option~RunId~ run_id
      +SubmissionOutcome outcome
      +bool abort_requested
      +Vec~AgentErrorInfo~ errors
    }
    class SubmissionOutcome {
      <<enumeration>>
      Executed
      CancelledBeforeStart
      NotProcessed
    }
    class NotProcessedReason {
      <<enumeration>>
      Failed
      StartFailed
      Faulted
      Closing
    }
    class AgentSnapshot {
      +AgentIdentity identity
      +AgentStatus status
      +Option~RunId~ active_run
      +Option~LoopStatus~ loop_status
      +bool abort_requested
      +usize queued_inputs
      +u64 version
    }
    class AgentStatus {
      <<enumeration>>
      Idle
      Running
      Interrupting
      Faulted
      Disposing
      Disposed
    }
    class AbortReceipt {
      +AgentInstanceId instance_id
      +Option~RunId~ run_id
      +AbortDisposition disposition
    }
    class AbortDisposition {
      <<enumeration>>
      Accepted
      AlreadyInterrupting
      NotRunning
      StaleRun
    }
    class AgentError {
      <<enumeration>>
      InvalidInput
      ConfigError
      NotFound
      Closing
      ClosingDuringCreation
      Disposed
      RuntimeClosed
      InstanceLimit
      QueueFull
      CreationTimeout
      WorkerFaulted
      InstanceFaulted
      LoopCreateFailed
      SessionUnavailable
      SessionLoadFailed
      SessionCreateFailed
      SessionNotFound
      AgentOptionsConflict
      StaleInstance
      CleanupTimeout
      ReportExpired
      UnknownId
    }
    class RuntimeLifecycle {
      <<enumeration>>
      Open
      Closing
      Closed
    }
    class ShutdownMode {
      <<enumeration>>
      Graceful
      AbortActive
    }
    class RunReport {
      <<external · 见 §7.1>>
    }
    class AgentIdentity {
      <<external · 见 §6.1>>
    }
    SubmissionReport --> SubmissionOutcome
    SubmissionReport --> RunReport : Executed 时
    SubmissionOutcome --> NotProcessedReason
    AgentSnapshot --> AgentStatus
    AgentSnapshot --> AgentIdentity
    AbortReceipt --> AbortDisposition
    ShutdownMode ..> RuntimeLifecycle : 关闭迁移
```

</details>

读图要点：

- `SubmissionReport` 是**对外可见**的结果载体；`RunReport` 是 Loop 的原始结论，`Executed` 时被包进 `SubmissionReport`。
- `AgentSnapshot` 是只读派生视图，字段全部可由 `InstanceState` + `LoopStatus` 现算；它不是存储结构。
- `AgentError` 是唯一的错误枚举，覆盖入口、会话、控制、清理四类失败；不再按模块各搞一套。
- `RuntimeLifecycle` / `ShutdownMode` 只在 Runtime 关闭路径使用。

### 15.3 属性定义

#### 15.3.1 标识与基础别名

| 类型 | 定义 | 含义 | 阶段 |
|---|---|---|---|
| `RuntimeId` | 不透明标识 | Runtime 实例标识，插件激活时生成 | S0–⑦ |
| `AgentId` | 不透明标识 | 业务 Agent 身份，由调用方分配 | ①–⑦ |
| `AgentType` | 枚举/标签 | Agent 类型，用于策略与观测 | ①–⑦ |
| `SessionId` | 不透明标识 | 会话路由键，也是会话插件的查找键 | ①–⑦ |
| `AgentInstanceId` | 单调递增整数 | 同一 Session 的新旧代际（只先后、不并存） | ①–⑦ |
| `RunId` | 单调递增整数 | 单次 Run 标识，与 Loop 的运行资格绑定 | ④–⑥ |
| `SubmissionId` | 单调递增整数 | 每条已受理输入的标识 | ④–⑥ |
| `AgentCtx` | `Arc<AgentContext>` | 实例上下文的共享句柄 | ①–⑥ |
| `AgentExtras` | `BTreeMap<String, Value>` | 按命名空间划分的扩展数据 | ①–⑤ |
| `OutcomeTable` | 有界表：`SubmissionId → 终态` | 完成记录，供 `wait` 命中 | ⑥–⑦ |

#### 15.3.2 `RunAgentRequest`（阶段 ①–④）

| 字段 | 类型 | 含义 |
|---|---|---|
| `session_id` | `SessionId` | 路由键：找实例、找会话 |
| `prompt` | `Prompt` | 本次模型输入（一次性） |
| `agent_options` | `AgentOptions` | 实例配置；实例已存在时用于一致性比对，冲突返回 `AgentOptionsConflict` |

#### 15.3.3 `Prompt`（阶段 ④–⑤）

| 字段 | 类型 | 含义 |
|---|---|---|
| `text` | `String` | 输入正文；为空时入口校验拒绝 |
| `attachments` | `Vec<Attachment>` | 附件引用，Runtime 只透传，不解析、不存储 |

#### 15.3.4 `AgentOptions`（阶段 ①）

| 字段 | 类型 | 含义 |
|---|---|---|
| `agent_id` | `AgentId` | 业务身份；根 Agent 与子 Agent 各自分配 |
| `parent_agent_id` | `Option<AgentId>` | 父 Agent 关联；与 `agent_id` 相同则拒绝 |
| `agent_name` | `String` | 展示名，参与日志低基数标签 |
| `agent_type` | `AgentType` | 类型标签，供策略与观测使用 |
| `system_prompt` | `String` | 实例级 System Prompt，允许为空 |
| `extras` | `AgentExtras` | 扩展数据，缺省空对象 |
| `tool_policy` | `Option<ToolPolicy>` | 工具名单；缺省表示不额外限制 |
| `model` | `Option<ModelRef>` | 模型选择；缺省取 `RuntimeConfig.default_model` |

#### 15.3.5 `ToolPolicy`（阶段 ①→⑤）

| 字段 | 类型 | 含义 |
|---|---|---|
| `allow` | `Option<Vec<ToolName>>` | `None` = 不额外限制；`Some([])` = 禁用全部；`Some([..])` = 仅允许列表内 |
| `deny` | `Vec<ToolName>` | 始终从允许集合剔除；`deny` 优先于 `allow` |

Runtime 只做规范化（去重、排序、剔除空名）；工具解析、权限判定与执行并发不在 Runtime。

#### 15.3.6 `RuntimeConfig`（阶段 S0）

| 字段 | 类型 | 含义 |
|---|---|---|
| `max_instances` | `usize` | 活跃实例上限，超出返回 `InstanceLimit` |
| `max_pending_inputs` | `usize` | 单实例队列上限，超出返回 `QueueFull`；创建时固化进实例 |
| `creation_timeout` | `Duration` | 第一步 + 第二步的总时限，超出返回 `CreationTimeout` |
| `drain_timeout` | `Duration` | dispose / shutdown 等待 worker 退出的时限 |
| `outcome_retention` | `Duration` | 完成记录保留期，过期返回 `ReportExpired` |
| `outcome_capacity` | `usize` | 每实例完成记录条数上限 |
| `default_model` | `ModelRef` | `AgentOptions.model` 的缺省值 |
| `default_tool_policy` | `ToolPolicy` | `AgentOptions.tool_policy` 的缺省值（默认不额外限制） |

#### 15.3.7 `AgentContext`（阶段 ①–⑤）

| 字段 | 类型 | 含义 |
|---|---|---|
| `agent_id` | `AgentId` | 规范化后的业务身份 |
| `parent_agent_id` | `Option<AgentId>` | 父 Agent 关联 |
| `agent_name` | `String` | 展示名 |
| `agent_type` | `AgentType` | 类型 |
| `system_prompt` | `String` | 实例级 System Prompt |
| `tool_policy` | `ToolPolicy` | 规范化后的工具名单（缺省已补全） |
| `session_id` | `SessionId` | 会话路由键 |
| `extras` | `AgentExtras` | 扩展数据 |
| `agent_instance_id` | `AgentInstanceId` | Runtime 分配，实例代际 |
| `runtime_id` | `RuntimeId` | 所属 Runtime |
| `model` | `ModelRef` | 补全后的模型快照 |

`AgentContext` 是纯数据：不含 prompt、会话历史、LoopContext、服务端口或回调。

#### 15.3.8 `AgentIdentity`（阶段 ⑦）

| 字段 | 类型 | 含义 |
|---|---|---|
| `runtime_id` | `RuntimeId` | 所属 Runtime |
| `session_id` | `SessionId` | 会话 |
| `agent_instance_id` | `AgentInstanceId` | 实例代际 |

用于事件、快照、日志的身份三元组；`AgentContext::identity()` 生成。

#### 15.3.9 `Creation`（阶段 ①–③）

| 字段 | 类型 | 含义 |
|---|---|---|
| `instance_id` | `AgentInstanceId` | 本次创建事务的实例代际 |
| `cell` | `OnceCell<Result<Arc<AgentInstance>, AgentError>>` | 唯一发布点；赢家填一次，等待者共享 |
| `waiters` | `Notify` | 唤醒同 Session 的并发等待者 |

配套方法：`publish(instance)`（填 cell 并唤醒）、`abandon(err)`（移除占位并唤醒）、`wait()`（等待发布结果）。

#### 15.3.10 `Acquired`（阶段 ①）

| 变体 | 负载 | 含义 |
|---|---|---|
| `Live` | `Arc<AgentInstance>` | 实例已发布，直接复用 |
| `Creating` | `Arc<Creation>` | 本请求赢得创建权，负责构造并发布 |
| `Joining` | `Arc<Creation>` | 他人正在创建，等待同一发布点 |

#### 15.3.11 `AgentInstance`（阶段 ①–⑦）

| 字段 | 类型 | 含义 |
|---|---|---|
| `context` | `AgentCtx` | 实例上下文，跨 Run 共享 |
| `loop_factory` | `Arc<dyn LoopFactory>` | 同插件的 Loop 门面；每个 Run 调用一次 `create` |
| `state` | `Mutex<InstanceState>` | 全部调度事实；短临界区，不跨 `await` |
| `max_pending_inputs` | `usize` | 队列上限，创建时从配置固化 |

#### 15.3.12 `SessionPlugin` / `SessionPresence` / `SessionReadiness`（阶段 ②）

| 接口/类型 | 成员 | 含义 |
|---|---|---|
| `SessionPlugin` | `query_session(session_id)` | 只查询存在性，不加载、不创建 |
| | `resume_session(session_id)` | 把落盘数据加载到会话插件内存；已在内存时返回 `AlreadyInMemory` |
| | `create_session(session_id)` | 在会话插件内存中新建会话；已存在时返回 `AlreadyExists` |
| `SessionPresence` | `InMemory` / `Persisted` / `Absent` | 查询结果：已在内存 / 有落盘数据 / 不存在 |
| `SessionReadiness` | `Created` / `Resumed` / `AlreadyInMemory` | 会话可用状态 |

`SessionError` 至少区分 `Unavailable` / `NotFound` / `AlreadyExists` / `Corrupted`，由 Runtime 映射为 `SessionUnavailable` / `SessionNotFound` / `SessionLoadFailed` / `SessionCreateFailed`。

#### 15.3.13 `InstanceState`（阶段 ④–⑦）

| 字段 | 类型 | 含义 |
|---|---|---|
| `lifecycle` | `InstanceLifecycle` | 实例生命周期 |
| `fault` | `Option<InstanceFault>` | 故障标记（`run()` panic、报告 RunId 不匹配） |
| `pending_inputs` | `VecDeque<AcceptedInput>` | 待执行输入队列（FIFO） |
| `active` | `Option<ActiveRun>` | 当前 Run；空表示未占用 |
| `worker_active` | `bool` | worker 是否在跑；与 `pending_inputs` 同锁推进 |
| `worker` | `Option<JoinHandle<()>>` | worker 任务句柄，dispose 时 join |
| `next_submission_seq` | `u64` | `SubmissionId` 分配计数器 |
| `next_run_seq` | `u64` | `RunId` 分配计数器 |
| `outcomes` | `OutcomeTable` | 完成记录 |
| `version` | `u64` | 快照版本，单调递增 |

#### 15.3.14 `InstanceLifecycle`（阶段 ③–⑦）

| 变体 | 含义 | 可做 |
|---|---|---|
| `Active` | 已发布，可接纳输入 | 执行、abort、wait |
| `Closing` | 正在清理 | abort（幂等）、dispose、只读查询 |
| `Closed` | 已关闭并移出映射 | 只读历史终态 |

#### 15.3.15 `AcceptedInput`（阶段 ④–⑤）

| 字段 | 类型 | 含义 |
|---|---|---|
| `submission_id` | `SubmissionId` | 本条输入的标识，回执与 `wait` 的键 |
| `prompt` | `Prompt` | 输入内容，被 worker 消费后移出队列 |

#### 15.3.16 `ActiveRun`（阶段 ④–⑥）

| 字段 | 类型 | 含义 |
|---|---|---|
| `run_id` | `RunId` | 本次 Run 标识 |
| `submission_id` | `SubmissionId` | 触发它的输入 |
| `stage` | `RunStage` | 本次 Run 的进度 |
| `cancellation` | `CancellationToken` | 协作取消令牌，随 `LoopInput.cancel` 交给 Loop |
| `binding` | `Option<RunBinding>` | `create` 成功后写入的句柄绑定；`run()` 返回后随 `ActiveRun` 回收 |
| `abort_requested` | `bool` | 是否已受理针对本次 Run 的 Abort（调度事实，不改写结果） |
| `observed_loop_status` | `Option<LoopStatus>` | LoopStatus 的缓存观测，仅用于派生快照 |

#### 15.3.17 `RunStage`（阶段 ④–⑥）

| 变体 | 含义 | 进入点 |
|---|---|---|
| `Pending` | 已分配 RunId 与取消令牌，worker 还没调用 `create` | 空闲接纳时预留 |
| `Running` | `create` 已成功、`run()` 执行中，控制权在 Loop | `begin_run` |
| `Finishing` | `LoopReport` 已返回并折算为 `RunReport`，Runtime 结算中 | `finish_run` |

#### 15.3.18 `RunInput`（阶段 ⑤）

| 字段 | 类型 | 含义 |
|---|---|---|
| `run_id` | `RunId` | 本次 Run 标识 |
| `submission_id` | `SubmissionId` | 触发输入 |
| `prompt` | `Prompt` | 本次输入 |
| `cancellation` | `CancellationToken` | 协作取消令牌 |

只在 `create` 前组装为 `LoopInput`，随句柄创建一次性使用，不持久保存；`LoopContext` 由 Loop 在 `run()` 内部构造。

#### 15.3.19 `RunReport` / `RunExit`（阶段 ⑤–⑥）

| 字段 | 类型 | 含义 |
|---|---|---|
| `run_id` | `RunId` | 与 `ActiveRun.run_id` 对齐 |
| `outcome` | `LoopOutcome` | `LoopReport.outcome` 原样透出：Completed / Interrupted / Stopped / Failed |
| `turn_count` | `u32` | `LoopReport.turns.len()` |
| `usage` | `UsageSummary` | `LoopReport.usage` 直取 |
| `safe_exit` | `bool` | `run()` 正常返回且 `LoopReport.cleanup` 无失败；`false` 时实例置 `fault` |
| `errors` | `Vec<LoopError>` | `LoopReport.errors` 原样透出 |

`RunExit` 是一次 Run 的结算输入：`Report(RunReport)` 表示拿到报告；`StartFailed(LoopCreateError)` 表示未进入 Loop；`Unsafe(UnsafeExit)` 表示没有可用报告（`UnsafeExit { LateResult, WorkerPanic(JoinError) }`）。后两者不产生 `RunReport`。

#### 15.3.20 `RunAgentReceipt` / `RunDisposition`（阶段 ④）

| 类型 | 字段 | 含义 |
|---|---|---|
| `RunAgentReceipt` | `submission_id` | 本次输入标识 |
| | `instance_id` | 受理它的实例代际 |
| | `disposition` | 见下 |
| `RunDisposition` | `Started { run_id }` | 实例空闲：`ActiveRun(Pending)` 已建，携带 RunId |
| | `Queued { position }` | 实例忙碌：输入在队列中的位置（1 起，入队后队列长度） |

#### 15.3.21 `SubmissionReport` / `SubmissionOutcome` / `NotProcessedReason`（阶段 ⑥–⑦）

| 类型 | 字段/变体 | 含义 |
|---|---|---|
| `SubmissionReport` | `submission_id` | 本条输入 |
| | `run_id` | 实际执行的 Run；未启动为 `None` |
| | `outcome` | 见下 |
| | `abort_requested` | Runtime 是否受理过 Abort |
| | `errors` | Runtime 侧错误归集（`AgentErrorInfo`） |
| `SubmissionOutcome` | `Executed(RunReport)` | 已执行，包装折算后的 Loop 报告 |
| | `CancelledBeforeStart` | 启动前被取消，未调用 Loop |
| | `NotProcessed(NotProcessedReason)` | 已受理但未执行 |

| `NotProcessedReason` | 含义 |
|---|---|
| `Failed` | 前一 Run 非正常结束 |
| `StartFailed` | `LoopFactory::create` 失败，未进入 Loop（实例不 fault） |
| `Faulted` | 实例进入 `fault`（`run()` panic / 报告不可信） |
| `Closing` | 实例进入 `Closing` |

#### 15.3.22 `AgentSnapshot` / `AgentStatus`（阶段 ⑦）

| 类型 | 字段/变体 | 含义 |
|---|---|---|
| `AgentSnapshot` | `identity` | 实例身份三元组 |
| | `status` | 派生状态 |
| | `active_run` | 当前 RunId |
| | `loop_status` | 观测到的 LoopStatus |
| | `abort_requested` | 当前 Run 是否受理过 Abort |
| | `queued_inputs` | `pending_inputs` 长度 |
| | `version` | 快照版本 |
| `AgentStatus` | `Idle` / `Running` / `Interrupting` / `Faulted` / `Disposing` / `Disposed` | 优先级：`Disposed > Disposing > Faulted > Interrupting > Running > Idle` |

#### 15.3.23 `AbortReceipt` / `AbortDisposition`（阶段 ⑦）

| 类型 | 字段/变体 | 含义 |
|---|---|---|
| `AbortReceipt` | `instance_id` | 目标实例代际 |
| | `run_id` | 被取消的 Run；空闲时为 `None` |
| | `disposition` | 见下 |
| `AbortDisposition` | `Accepted` | 已登记并派发取消 |
| | `AlreadyInterrupting` | 已处于中断流程 |
| | `NotRunning` | 无活动 Run |
| | `StaleRun` | 指定 RunId 已过期（仅句柄侧 `abort_run`） |

#### 15.3.24 `RuntimeLifecycle` / `ShutdownMode`（阶段 S0 / ⑦）

| 类型 | 变体 | 含义 |
|---|---|---|
| `RuntimeLifecycle` | `Open` / `Closing` / `Closed` | Runtime 门禁 |
| `ShutdownMode` | `Graceful` / `AbortActive` | 关闭策略：排空 / 取消后关闭 |

#### 15.3.25 `AgentError`（全程）

| 变体 | 含义 |
|---|---|
| `InvalidInput` / `ConfigError` | 入参或配置非法 |
| `NotFound` / `Closing` / `ClosingDuringCreation` / `Disposed` / `RuntimeClosed` | 生命周期与代际 |
| `InstanceLimit` / `QueueFull` / `CreationTimeout` | 容量与超时 |
| `WorkerFaulted` / `InstanceFaulted` | worker / 实例故障 |
| `LoopCreateFailed` | `LoopFactory::create` 失败，输入未进入 Loop |
| `SessionUnavailable` / `SessionLoadFailed` / `SessionCreateFailed` / `SessionNotFound` | 会话准备失败 |
| `AgentOptionsConflict` | 同 Session 配置不一致 |
| `StaleInstance` | 旧实例句柄失效 |
| `CleanupTimeout` / `ReportExpired` / `UnknownId` | 清理与结果查询 |

#### 15.3.26 `AgentHandle`（阶段 ④ / ⑦）

| 字段 | 类型 | 含义 |
|---|---|---|
| `identity` | `AgentIdentity` | 能力凭证绑定的实例身份 |
| `control` | `InstanceControl` | 受限控制面：`abort` / `abort_run` / `dispose` / `wait*` / `status` / `subscribe_status` |

`AgentHandle` 不是存储结构，而是调用方持有的能力凭证；实例 `Closed` 后仍可读取未过期的历史终态。

#### 15.3.27 外部契约类型（不在本设计定义）

| 类型 | 来源 | 用途 | 阶段 |
|---|---|---|---|
| `ModelRef` | 模型模块 | provider / model / reasoning effort / max_tokens | ①–⑤ |
| `Attachment` | 交互/输入模块 | 附件引用，Runtime 透传 | ④–⑤ |
| `ToolName` | 工具模块 | 工具名 | ①–⑤ |
| `LoopStatus` | Loop 模块 | Idle / Running / Interrupting，Runtime 只读 | ⑤–⑦ |
| `LoopSnapshot` | Loop 模块 | `status()` 的返回，Runtime 从中取 `LoopStatus` | ⑤–⑦ |
| `LoopOutcome` / `LoopError` | Loop 模块 | Run 主结论与结构化错误 | ⑤–⑥ |
| `LoopReport` | Loop 模块 | 一次 Run 的完整报告，`RunReport` 的折算来源 | ⑤–⑥ |
| `UsageSummary` | Loop 模块 | Token 等用量汇总 | ⑤–⑥ |
| `InstanceControl` / `StatusReceiver` | Runtime 自身 | 控制面与快照订阅句柄 | ④–⑦ |
| `LoopInput` | Loop 模块 | `create` 的入参，由 `RunInput` + `AgentContext` 拼装 | ⑤ |
| `LoopHandle` / `AbortResult` | Loop 模块 | 执行、取消与状态观测；`abort()` 只确认受理 | ⑤–⑦ |
| `LoopFactory` / `LoopCreateError` | Loop 模块 | 每次 Run 的创建入口与创建失败原因 | ⑤ |
| `StopReason` | Loop 模块 | 停止原因，由 Loop 内部登记，Runtime 只透传 | ⑤–⑦ |
| `AgentInput` | Loop 模块 | 本次输入，由 `Prompt` 转换 | ④–⑤ |
| `InstanceFault` | Runtime 内部 | 故障标记（panic / 报告不可信），本设计不展开 | ⑤–⑥ |
| `SessionError` | 会话插件 | 会话错误分类：Unavailable / NotFound / AlreadyExists / Corrupted | ② |
| `AgentErrorInfo` | Runtime 内部 | `SubmissionReport.errors` 的元素类型 | ⑥–⑦ |

### 15.4 阶段标注的总体时序

![阶段标注的总体时序：从 runAgent 到结算](./agent-runtime-design-v1.3-data-model-stages.svg)

<details>
<summary>Mermaid 源码</summary>

```text
sequenceDiagram
    autonumber
    participant H as Host
    participant R as AgentRuntime
    participant G as AgentRegistry
    participant S as 会话插件
    participant I as AgentInstance
    participant W as RunWorker
    participant F as LoopFactory
    participant D as LoopHandle
    Note over H,R: 阶段① 实例：RunAgentRequest / AgentOptions → AgentContext；Creation / Acquired → AgentInstance
    H->>R: runAgent(RunAgentRequest)
    R->>G: acquire(sessionId)
    G-->>R: Acquired::Live / Creating / Joining
    alt 新建实例
        R->>R: Factory 构造 AgentInstance + AgentContext
    end
    Note over R,S: 阶段② 会话：SessionPresence → resume / create → SessionReadiness
    R->>S: querySession(sessionId)
    S-->>R: SessionPresence
    R->>S: resumeSession / createSession
    S-->>R: SessionReadiness
    Note over R,G: 阶段③ 发布：Creation → Live（map SessionId → AgentInstance）
    R->>G: publish(sessionId, creation)
    Note over R,W: 阶段④ 接纳：SubmissionId + AcceptedInput → pending_inputs；空闲时 ActiveRun(Pending)
    R->>I: followup(prompt)
    I-->>R: RunAgentReceipt（Started / Queued）
    R-->>H: RunAgentReceipt
    Note over W,F: 阶段⑤ 执行：ActiveRun(Pending→Running) + LoopInput（由 RunInput + AgentContext 拼装）
    W->>I: 取队首 AcceptedInput
    W->>F: create(LoopInput)
    F-->>W: LoopHandle（写入 ActiveRun.binding）
    W->>D: run()
    D-->>W: LoopReport
    Note over W,I: 阶段⑥ 结算：LoopReport → RunReport → SubmissionReport；OutcomeTable；ActiveRun 回收
    W->>I: finish_run
    Note over R,I: 阶段⑦ 控制与观测（贯穿）：AbortReceipt / AgentSnapshot / AgentError
    H->>I: handle.wait(submissionId)
    I-->>H: SubmissionReport
```

</details>

### 15.5 阶段—类型矩阵

| 阶段 | 产生 | 读取/消费 | 销毁/回收 |
|---|---|---|---|
| S0 启动与配置 | `RuntimeConfig` | — | 插件停用 |
| ① 实例 | `AgentInstance`、`AgentContext`、`AgentIdentity`、`Creation`、`Acquired` | `RunAgentRequest`、`AgentOptions`、`RuntimeConfig` | `Creation` 被 `Live` 取代；构造失败即回收 |
| ② 会话 | `SessionPresence`、`SessionReadiness` | `SessionPlugin`、`SessionId` | 无（结果值即用即弃） |
| ③ 发布 | `Live` 映射项 | `Creation`、`AgentInstance` | 无 |
| ④ 接纳 | `SubmissionId`、`AcceptedInput`、`RunAgentReceipt`/`RunDisposition`、`ActiveRun(Pending)`（空闲时） | `Prompt`、`AgentInstance` | 被 worker 取走；`QueueFull` 时拒绝 |
| ⑤ 执行 | `RunInput`、`LoopInput`、`RunBinding`/`LoopHandle`、`LoopReport`→`RunReport`、`RunExit`、`ActiveRun(Pending→Running)`（排队输入首次取到） | `AgentContext`、`ActiveRun`、`LoopStatus` | `RunInput` / `LoopInput` 随调用结束；`LoopHandle` 随 `run()` 返回失效 |
| ⑥ 结算 | `SubmissionReport`/`SubmissionOutcome`/`NotProcessedReason`、`OutcomeTable` 条目 | `RunExit`、`ActiveRun(Finishing)` | `ActiveRun` 回收；`AcceptedInput` 已不在队列 |
| ⑦ 控制与观测 | `AbortReceipt`/`AbortDisposition`、`AgentSnapshot`/`AgentStatus` | `AgentHandle`、`AgentInstance` | 快照值即用即弃；完成记录按 TTL 回收 |

### 15.6 生命周期速查

| 对象 | 创建 | 销毁 | 跨 Run |
|---|---|---|---|
| `RuntimeConfig` | 插件激活 | 插件停用 | 是 |
| `AgentInstance` / `AgentContext` | 阶段① Factory | `Closed` 后释放 | 是 |
| `Creation` | 阶段① 抢占位 | 发布或 `abandon` | 否 |
| `AcceptedInput` | 阶段④ 入队 | 被 worker 取走 | 否 |
| `ActiveRun` | 阶段④（空闲预建）/⑤（取队首新建） | 阶段④/⑤（启动前取消）或⑥（结算完成） | 否 |
| `RunInput` | 阶段⑤ `create` 前 | `create` 调用结束（内容已并入 `LoopInput`） | 否 |
| `LoopHandle` / `RunBinding` | 阶段⑤ `create` | `run()` 返回并结算 | 否 |
| `RunReport` | 阶段⑤ `LoopReport` 折算 | 阶段⑥ 写入 `SubmissionReport` 后 | 否 |
| `SubmissionReport` | 阶段⑥ | 完成记录 TTL | 是（可后查） |
| `AgentSnapshot` | 阶段⑦ 查询时现算 | 即用即弃 | 否 |