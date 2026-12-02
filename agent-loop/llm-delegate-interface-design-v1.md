# LLM Delegate 接口设计

**版本：V1.0**  
**状态：设计审查稿**  
**范围：Agent Loop 与 LLM 能力之间的依赖抽象**

---

## 1. 设计目标

Agent Loop 由独立团队负责实现，LLM SDK 由另一个团队负责实现。为了让 Loop 不依赖具体 SDK，也不阻塞 Loop 的开发进度，需要在 Loop 模块内定义一个稳定的 `LlmDelegate` 接口。

设计目标：

1. Loop 只依赖自身定义的请求、响应和事件类型，不直接依赖 OpenAI SDK 或其他厂商 SDK 的类型。
2. 提供非流式和流式两种模型请求方式。
3. 非流式请求返回本次模型请求的完整响应。
4. 流式请求持续交付文本增量，但 Tool Call 必须先由 Delegate 聚合成完整、合法的工具调用对象，再作为一个完整事件交给 Loop。
5. Delegate 只负责模型通信和协议适配，不负责执行工具。
6. 在真实 LLM SDK 尚未交付时，可以使用 Mock 实现完整开发和测试；后续通过替换 Adapter 接入真实 SDK，不修改 Loop 核心逻辑。

## 2. 核心设计结论

### 2.1 两个接口

`LlmDelegate` 只提供两个核心方法：

- `complete`：非流式请求，返回完整 `ModelResponse`。
- `stream`：流式请求，返回 `ModelStream` 事件流。

### 2.2 Tool Call 的最小交付粒度

流式接口不向 Loop 暴露底层协议中的 Tool Call Delta，例如参数字符串片段、尚未完成的工具名称或 ID。

Delegate 必须在内部完成同一个 Tool Call 的聚合。只有当以下信息完整时，才可以发送 `ToolCall` 事件：

- Tool Call ID
- Tool Name
- 完整 Arguments
- Arguments 已成功解析为合法 JSON

一个 Tool Call 对应一个完整事件。多个 Tool Call 分别发送，保持模型给出的顺序。

### 2.3 不执行工具

Delegate 不执行本地工具，也不负责工具并发、权限确认、工具结果持久化或下一轮模型请求。

工具执行由 Loop 的工具调用阶段负责。即使流式过程中已经收到完整 Tool Call，Loop 也应先完成本次模型响应的接收与结算，再按 Loop 自身的调度策略执行工具。

---

## 3. 模块关系与依赖方向

```text
                    Agent Runtime
                          |
                          v
                      LoopEngine
                          |
                          v
                    LlmDelegate
                    /          \\
                   /            \\
          MockLlmDelegate    SdkLlmAdapter
                |                 |
          预设响应/事件       第三方 LLM SDK
                                  |
                           OpenAI / 其他模型
```

依赖原则：

- `LlmDelegate` 及其领域类型由 Loop 模块定义。
- `MockLlmDelegate` 实现 `LlmDelegate`，用于开发、单元测试和集成测试。
- `SdkLlmAdapter` 实现 `LlmDelegate`，负责将真实 SDK 的类型和事件转换为 Loop 领域类型。
- LoopEngine 只依赖 `dyn LlmDelegate`，不感知当前使用 Mock 还是实际 SDK。

这是依赖倒置：适配器依赖 Loop 定义的接口，而不是让 Loop 依赖某个 SDK。

---

## 4. 领域数据结构

以下为 Rust 风格接口草案。具体字段可结合现有 `LoopContext` 和消息结构统一，避免重复定义已有领域类型。

### 4.1 请求

```rust
pub struct ModelRequest {
    pub model: String,
    pub messages: Vec<Message>,
    pub tools: Vec<ToolDefinition>,
    pub parameters: ModelParameters,
}

pub struct ModelParameters {
    pub temperature: Option<f32>,
    pub max_output_tokens: Option<u32>,
    pub top_p: Option<f32>,
}
```

设计要求：

- `ModelRequest` 使用 Loop 定义的通用消息和工具定义类型。
- 不直接暴露 OpenAI SDK 的 Request 类型。
- 只纳入 Loop 当前确实需要的通用参数。
- 厂商特有参数不应无节制地进入核心领域结构；确有需要时，再通过受控的扩展字段或 Adapter 配置处理。

### 4.2 Tool Call

```rust
pub struct ToolCall {
    pub id: String,
    pub name: String,
    pub arguments: serde_json::Value,
}
```

`arguments` 使用 `serde_json::Value`，而不是原始 JSON 字符串。这样 Loop 收到的就是已经解析完成的结构化参数。

约束：

- `id`、`name` 不得为空。
- `arguments` 必须是合法 JSON 值。
- Delegate 不负责校验参数是否符合具体工具的业务 Schema；该校验属于工具执行边界。
- 如果底层响应无法聚合成合法 Tool Call，应返回明确的协议或解析错误，不能发送半成品对象。

### 4.3 完整响应

```rust
pub struct ModelResponse {
    pub content: Option<String>,
    pub tool_calls: Vec<ToolCall>,
    pub finish_reason: FinishReason,
    pub usage: Option<Usage>,
}

pub enum FinishReason {
    Stop,
    ToolCalls,
    Length,
    ContentFilter,
    Other(String),
}
```

说明：

- `content` 表示本次响应中的文本内容；没有文本时为 `None`。
- `tool_calls` 包含本次响应的全部完整工具调用，按模型响应顺序排列。
- 文本和 Tool Call 可以同时存在，不应假设二者互斥。
- `finish_reason` 表示模型本次响应的结束原因，不等同于 Agent Loop 的停止原因。
- `usage` 在服务端提供时返回；未提供时为 `None`。

### 4.4 流式事件

```rust
pub enum ModelStreamEvent {
    /// 文本增量
    TextDelta {
        delta: String,
    },

    /// 已完成聚合的完整工具调用
    ToolCall {
        index: usize,
        tool_call: ToolCall,
    },

    /// 推理内容增量；仅在模型和 SDK 支持且上层需要时提供
    ReasoningDelta {
        delta: String,
    },

    /// 本次模型响应正常完成，且只发送一次
    Completed {
        finish_reason: FinishReason,
        usage: Option<Usage>,
    },
}
```

`index` 用于标识本次响应中 Tool Call 的顺序位置。它不是底层 Chunk 序号，而是完整 Tool Call 在本次响应中的稳定位置。

如果当前 Loop 不消费推理内容，可以在 V1 中不启用 `ReasoningDelta`，避免把非必要的模型特性带入核心接口。

---

## 5. Delegate 接口

```rust
pub type ModelStream = Pin<
    Box<
        dyn Stream<Item = Result<ModelStreamEvent, LlmError>>
            + Send
            + Unpin
    >
>;

#[async_trait]
pub trait LlmDelegate: Send + Sync {
    /// 非流式请求：返回本次模型请求的完整响应
    async fn complete(
        &self,
        request: ModelRequest,
    ) -> Result<ModelResponse, LlmError>;

    /// 流式请求：返回本次模型请求的事件流
    async fn stream(
        &self,
        request: ModelRequest,
    ) -> Result<ModelStream, LlmError>;
}
```

说明：

- `complete` 的返回值就是完整响应，不再要求 Loop 额外聚合。
- `stream` 返回事件流。建立流本身可能失败，因此方法返回 `Result<ModelStream, LlmError>`；流读取过程中也可能发生错误，因此每个 Stream Item 同样是 `Result`。
- 具体 Stream 类型可按项目使用的异步运行时和 Stream Trait 调整，但不应泄漏厂商 SDK 的流类型。
- 两个方法表达两种请求模式，不代表同一个请求可以同时调用两次。

---

## 6. 流式聚合行为约定

### 6.1 文本聚合

底层文本 Chunk 可以持续转换为 `TextDelta`。Loop 可以将增量转发为上层事件，也可以累积到本次响应的上下文数据中。

### 6.2 Tool Call 聚合

假设底层 SDK 收到以下片段：

```text
Chunk 1: tool_call_id = "call_001"
Chunk 2: name = "get_weather"
Chunk 3: arguments = "{\\"city\\":"
Chunk 4: arguments = "\\"Singapore\\"}"
```

Delegate 内部聚合后，只发送：

```rust
ModelStreamEvent::ToolCall {
    index: 0,
    tool_call: ToolCall {
        id: "call_001".into(),
        name: "get_weather".into(),
        arguments: serde_json::json!({
            "city": "Singapore"
        }),
    },
}
```

不得发送：

- 部分 ID 或部分 Name
- Arguments 字符串增量
- 尚未完成或无法解析的 JSON
- 需要 Loop 再次拼接才能使用的 Tool Call

### 6.3 发送时机

当某个 Tool Call 已经完整聚合且参数解析成功时，Delegate 可以立即发送该 `ToolCall` 事件，不必等待整个模型响应结束。

但是，Loop 是否立即执行这个工具属于 Loop 的调度决策。V1 建议 Loop 在收到 `Completed`、确认本次响应正常结束后，再统一进入工具调用阶段。

这样可以保持 Loop Phase 边界清晰：模型请求阶段负责接收响应，响应解析阶段负责形成完整结果，工具调用阶段负责执行工具。

### 6.4 事件顺序

- 文本增量按模型输出顺序发送。
- 每个 Tool Call 只发送一次完整事件。
- 多个 Tool Call 保持模型响应中的顺序，并通过 `index` 明确顺序。
- 不要求文本事件与 Tool Call 事件之间能完整重建模型内部 token 级别的时间顺序；除非上层产品确实依赖该语义，否则不把这种保证加入 V1 契约。

---

## 7. 完成、错误与取消语义

这是接口契约的一部分，Mock 和真实 Adapter 必须遵守。

### 7.1 正常完成

- 正常结束时必须发送且只发送一次 `Completed`。
- `Completed` 是本次模型响应的终止事件。
- `Completed` 之后不得再发送其他事件。
- 流正常结束前没有 `Completed`，应视为协议错误，而不是成功响应。

### 7.2 错误

- 建立请求失败：`stream()` 直接返回 `Err`。
- 流读取期间发生网络、协议或解析错误：Stream Item 返回 `Err`，随后终止。
- Tool Call 无法完整聚合或 Arguments 不是合法 JSON：返回明确错误，不得发送半成品 Tool Call。
- 错误终止时不要求再发送 `Completed`；`Completed` 只代表正常完成。

### 7.3 取消

Loop Abort 时需要能够终止正在进行的模型请求。

V1 可以先约定：Loop 取消并释放 `complete` Future 或 `ModelStream` 后，Adapter 应尽可能取消底层请求并释放网络资源。

真实 SDK Adapter 接入时必须验证其 Drop/取消行为。如果底层客户端无法可靠取消，再增加显式的取消令牌或取消句柄；不建议在 V1 尚无实际需求时提前扩大 Delegate 接口。

---

## 8. Loop 侧接入方式

### 8.1 非流式模式

```rust
async fn request_model(
    ctx: &mut LoopContext,
    llm: &dyn LlmDelegate,
) -> Result<(), LoopError> {
    let request = assemble_model_request(ctx)?;

    let response = llm.complete(request).await?;

    ctx.set_model_response(response);

    Ok(())
}
```

### 8.2 流式模式

```rust
async fn request_model_stream(
    ctx: &mut LoopContext,
    llm: &dyn LlmDelegate,
) -> Result<(), LoopError> {
    let request = assemble_model_request(ctx)?;
    let mut stream = llm.stream(request).await?;

    let mut response = ModelResponseBuilder::default();

    while let Some(event) = stream.next().await {
        match event? {
            ModelStreamEvent::TextDelta { delta } => {
                response.append_text(delta.clone());
                emit_text_delta(delta);
            }

            ModelStreamEvent::ToolCall { index, tool_call } => {
                response.add_tool_call(index, tool_call);
            }

            ModelStreamEvent::ReasoningDelta { delta } => {
                response.append_reasoning(delta);
            }

            ModelStreamEvent::Completed {
                finish_reason,
                usage,
            } => {
                response.set_completion(finish_reason, usage);
            }
        }
    }

    let response = response.finish()?;
    ctx.set_model_response(response);

    Ok(())
}
```

`ModelResponseBuilder` 是 Loop 侧的示意结构，用于把流式事件归并成与非流式接口相同的完整响应语义。它不负责拼接 Tool Call 参数；Tool Call 已由 Delegate 完成聚合。

如果 Loop 需要在流式输出期间向 Runtime 或调用方转发事件，应通过 Loop 自己的事件机制完成，不让 LLM SDK 直接依赖 Runtime。

### 8.3 后续 Phase

流式和非流式请求最终都应在 LoopContext 中形成统一的 `ModelResponse`。后续响应解析、工具调用和 Finalize 不应因为请求模式不同而分裂成两套业务逻辑。

---

## 9. Mock 实现方案

真实 SDK 尚未交付时，先实现 `MockLlmDelegate`。

```rust
pub struct MockLlmDelegate {
    // 测试预设的完整响应
    responses: Mutex<VecDeque<ModelResponse>>,

    // 测试预设的流式事件序列
    streams: Mutex<VecDeque<Vec<Result<ModelStreamEvent, LlmError>>>>,
}
```

Mock 至少应支持：

- 按预设响应返回非流式结果。
- 按预设事件顺序返回流式结果。
- 模拟请求建立失败。
- 模拟流读取中途失败。
- 模拟多个 Tool Call。
- 模拟文本和 Tool Call 混合响应。
- 模拟缺失 `Completed`、重复 `Completed` 等协议违规场景。
- 记录收到的 `ModelRequest`，供测试断言。

建议将测试用例与 Mock 行为分开组织，避免 Mock 变成包含大量业务分支的第二套模型实现。

---

## 10. 测试验收标准

| 编号 | 测试场景 | 验收标准 |
|---|---|---|
| T01 | 非流式纯文本 | 返回完整文本和结束原因 |
| T02 | 非流式单个 Tool Call | 返回完整 ID、Name、合法 Arguments |
| T03 | 非流式多个 Tool Call | 全部返回，顺序正确 |
| T04 | 流式文本 | 按增量收到 TextDelta |
| T05 | 流式 Tool Call | 每个工具只收到一个完整 ToolCall 事件 |
| T06 | Tool Call 参数分多个 Chunk | Loop 不接触参数增量，最终参数为合法 JSON |
| T07 | 文本与 Tool Call 混合 | 两类事件均能正确接收，最终响应结构完整 |
| T08 | 流式正常结束 | 只收到一次 Completed，且它是最后一个事件 |
| T09 | 流式中途错误 | 返回错误，不伪装为正常完成 |
| T10 | Tool Call 参数非法 | 不发送半成品 ToolCall，明确报错 |
| T11 | Loop Abort | 请求流被释放，底层取消行为符合 Adapter 契约 |
| T12 | 两种模式语义一致 | 等价输入下，流式聚合结果与非流式响应语义一致 |

---

## 11. 与 LLM SDK 团队的协作边界

SDK 团队需要提供的能力：

1. 非流式请求：完整 `ModelResponse`。
2. 流式请求：文本增量、完整 Tool Call 事件和正常完成事件。
3. 内部处理底层 SSE/Chunk 解析与 Tool Call 聚合。
4. 对错误、结束原因和 Token Usage 提供统一映射。
5. 支持请求取消，或明确说明底层取消能力及限制。

Loop 团队负责：

1. 定义 `LlmDelegate` 和 Loop 领域数据结构。
2. 实现 Mock。
3. 实现 Loop 的模型请求阶段。
4. 将流式事件聚合成统一的 `ModelResponse`。
5. 实现响应解析、工具调度、并发执行和 Finalize。
6. 实现真实 SDK Adapter 的集成与契约测试；如果 Adapter 由 SDK 团队提供，则双方按相同契约联调。

---

## 12. V1 不纳入的内容

为控制接口复杂度，以下能力不在 V1 的 `LlmDelegate` 核心接口内：

- 本地工具执行和工具并发调度。
- 工具权限确认、Ask/Reply 生命周期。
- Agent Loop 的续推策略。
- Steering / Followup。
- Session 持久化。
- SDK 内部 Chunk 或供应商原始事件透传。
- 厂商特有能力的完整抽象。
- 显式取消令牌，除非真实 SDK 的取消能力验证后证明必须提供。

这些能力由 Loop、Runtime 或具体 Adapter 按各自职责处理。

---

## 13. 最终设计原则

1. **接口由使用方定义**：Loop 定义自己需要的 LLM 能力，SDK 通过 Adapter 满足接口。
2. **两种模式、一套语义**：非流式和流式最终形成一致的 `ModelResponse`。
3. **Tool Call 原子交付**：流式 Tool Call 以完整、合法的工具调用对象作为最小交付单位。
4. **SDK 不执行工具**：工具执行权、并发策略和结果结算始终属于 Loop。
5. **Mock 优先**：先用 Mock 完成 Loop 开发和测试，再接入真实 SDK。
6. **控制接口规模**：先稳定 `complete` 和 `stream` 两个方法，不为尚未验证的未来需求提前引入复杂抽象。

**最终目标：Agent Loop 可以在没有真实 LLM SDK 的情况下独立开发、运行和测试；真实 SDK 接入只改变 Delegate 的具体实现，不改变 Loop 的核心逻辑。**
