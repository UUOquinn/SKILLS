# Harness 与模型：一轮从输入到输出

上一轮你说「我在杭州」，这次只问「明天要带伞吗？」。回答里的**杭州来自历史，有雨来自天气工具，整句话由模型生成**。把这三件事接起来的程序叫 Harness（智能体运行时）。

先从底部 **(c)** 看完这一轮，再看 **HTTP、JSON、MCP** 的五步结构图，回到 **(a)** 看两次请求差在哪，最后用 **(b)** 追踪一个「伞」字。天气、分词、编号、概率和用量都是演算示例，不是实时预报或真实账单。

![Harness 将一次提问组装成两次模型请求；模型先提出天气查询，再根据结果逐个生成回答 Token。](harness-llm-inference.png)

[打开高清图](harness-llm-inference.png) · [可编辑图源（下载后用浏览器打开）](harness-llm-inference.html)

## (c) 一个问题为什么要请求两次模型？

顺着底部的箭头读。**蓝字是 Harness，紫字是模型侧**。为了看清边界，图中把分词、采样、解码等推理服务的工作也归在模型侧；神经网络本身负责算出候选分数。

1. **Harness 发送请求 ①。** 它收到问题，找出上一轮的地点，附上工具说明，向模型 API 发送 HTTP 请求。这时还没有天气预报。
2. **模型提出 Tool Call。** 它生成工具名 `weather` 和参数「杭州、明天」。这只是一条调用请求，天气工具还没运行。
3. **Harness 执行工具。** 它检查工具是否可用、参数是否有效，再调用天气服务。假设工具返回「有雨」。
4. **Harness 发请求 ②。** 它把刚才的调用和对应的返回结果一起放回上下文。现在模型才有了回答所需的预报。
5. **模型生成回答，Harness 负责显示。** 模型侧把新 Token 解码成文字片段（Detokenize）。Harness 收到一段就显示一段（Stream），最后保存对话并汇总用量（Usage）。

你看到的是：「杭州明天有雨，出门记得带伞。」

**一轮对话、一次模型请求、一次工具调用是三种计数。** 这个例子是 1 轮、2 次模型请求、1 次工具调用。如果只让模型改写一句话，它可以直接回答；如果还需要查别的资料，工具调用和重新请求也可以重复。

下面用竖向结构图把同样五步落到 **HTTP + JSON** 上（与上图数字一致）。

---

## HTTP、JSON、MCP 与五步结构图

**本天气例子没有走 MCP。** 工具由 Harness 自己接；文末单独画「若接上 MCP」时第 1、3 步多出来的那一层。

### 三个名词，各走哪条路

```
Harness ──HTTP + JSON──▶ 模型 API          （对话与 Tool Call）
   │
   └──HTTP / 本地代码──▶ 天气服务           （本例：无 MCP）
   │
   └──MCP 协议────────▶ MCP Server         （可选；不是模型 API 的别名）
```

| 名词 | 英文全称 | 一句中文 |
| --- | --- | --- |
| HTTP | HyperText Transfer Protocol | 发请求、收响应的互联网规矩 |
| JSON | JavaScript Object Notation | 花括号文本，程序读写 `messages`、响应体 |
| MCP | Model Context Protocol | Harness 发现、调用外部工具的标准协议 |

你在窗口里看到的汉字，**不是**模型 HTTP 响应里直接贴的作文；Harness 要从 JSON 里的 Token **Detokenize（反分词）** 再 **Stream（流式）** 显示。

### 总览：一轮里谁连着谁

```
你 ──「明天要带伞吗？」──▶ Harness
                              │
         ┌────────────────────┼────────────────────┐
         │ ① 请求            │ ③ 工具            │ ⑤ 显示
         ▼                    ▼                    ▼
    模型 API              天气服务              你的屏幕
         │                    │                    ▲
         │ ② tool_calls       │ 「有雨」           │
         └──────────▶ Harness 执行 ──▶ ④ 请求 ────┘
                              │
                         模型 API（第二次）
```

**① 输入 36、输出 8；② 输入 48（可缓存 36）、输出 12；一轮 Usage 合计 Input 84 / Cache 36 / Output 20**（详见文末 Usage 表）。

### HTTP 一包信里有什么？

```
你 ──打字──▶ Harness（本机或云端程序）
                │
                │  HTTP 请求（通常 HTTPS，加密）
                ▼
           模型 API 服务器（例如某家云上的推理服务）
                │
                │  HTTP 响应（body 里是 JSON）
                ▼
            Harness 解析 JSON，再决定执行工具或继续显示文字
```

```
Harness
   │  组包：model + messages + tools（+ stream）
   │  带头：Authorization: Bearer sk-REDACTED（API Key，只证身份）
   │  方法：POST
   │  地址：https://api.example.com/v1/chat/completions（示意）
   ▼
模型 API 服务器
   │  算完：choices + usage
   │  body：仍是 JSON，不是聊天窗口最终排版
   ▼
Harness 读 JSON
   ├── 有 tool_calls ──▶ 去第 3 步执行工具
   └── 有 content / 流式片段 ──▶ Detokenize + Stream
```

**API Key** 写在请求头里，**不要**写进 `messages`，也不要在文档里贴真实密钥。

### 第 1 步 — 请求 ①（对应 (c) 第 1 点；还没有「有雨」）

```
你（已问过「我在杭州」）
   │
   ▼
Harness 组装上下文
   │  System · 系统提示                    8 Token
   │  History · 历史「我在杭州」          12 Token
   │  Prompt ·「明天要带伞吗？」           6 Token
   │  Tools · weather 说明书              10 Token
   │  ✗ 无 Tool Call / Tool Result / 预报文本
   ▼
Harness ──HTTPS POST + JSON body──▶ 模型 API
   │  Headers：Content-Type、Authorization（示意）
   │  Body 核心：model、messages[]、tools[]
   ▼
（等待）模型第一次推理  ← 输入合计 36 Token
```

**示意 JSON（删减，仅说明字段）：**

```json
{
  "model": "example-chat-model",
  "messages": [
    { "role": "system", "content": "用中文简短回答。" },
    { "role": "user", "content": "我在杭州" },
    { "role": "assistant", "content": "好的，已记住你在杭州。" },
    { "role": "user", "content": "明天要带伞吗？" }
  ],
  "tools": [{ "type": "function", "function": { "name": "weather", "...": "..." } }]
}
```

### 第 2 步 — 模型返回（对应 (c) 第 2 点；仍是 JSON，不是最终回答）

```
模型 API（只读 ① 的 36 Token + tools 说明书）
   │  Tokenizer → Transformer → 采样
   │  没有权限执行 weather；不会发天气 HTTP
   ▼
HTTP 响应 body = JSON
   │  message.role = assistant
   │  message.content = null
   │  message.tool_calls[] → name: weather, arguments: 杭州、明天
   │  usage.prompt_tokens: 36, completion_tokens: 8
   ▼
Harness 解析
   │  得到「模型想查天气」的调用意图
   │  屏幕上通常还不显示完整人话答案
   ▼
进入第 3 步
```

**示意 JSON：**

```json
{
  "choices": [{
    "message": {
      "role": "assistant",
      "content": null,
      "tool_calls": [{
        "id": "call_abc123",
        "function": {
          "name": "weather",
          "arguments": "{\"city\":\"杭州\",\"date\":\"明天\"}"
        }
      }]
    }
  }],
  "usage": { "prompt_tokens": 36, "completion_tokens": 8 }
}
```

此时 **天气 HTTP 还没发**；「有雨」不在模型上下文里。

### 第 3 步 — Harness 执行工具（对应 (c) 第 3 点；本例无 MCP）

```
Harness 拿着 tool_calls 解析结果
   │  检查：工具在白名单？参数合法？
   ▼
Harness ──HTTP（或其它 RPC）──▶ 天气服务
   │  示意：GET/POST 某天气 API，参数 city=杭州, date=明天
   ▼
天气服务
   │  返回文本（本例）：「有雨」
   ▼
Harness 记在内存里
   │  准备写入 messages：role = tool, tool_call_id = call_abc123
   │  模型仍不参与这一步
   ▼
进入第 4 步
```

### 第 4 步 — 请求 ②（对应 (c) 第 4 点；比 ① 多两段消息）

```
Harness
   │  保留 ① 的全部 messages
   │  ＋ assistant 带 tool_calls（① 的输出，约 8 Token）
   │  ＋ tool 「有雨」（约 4 Token，id 对齐 call_abc123）
   │  仍带 tools 说明书、API Key
   ▼
Harness ──HTTPS POST + 更长 JSON──▶ 模型 API
   │  无状态（Stateless）API：必须整包重发，模型不记住上次连接
   ▼
模型第二次推理  ← 输入 36 + 8 + 4 = 48 Token
```

**② 比 ① 多什么（结构图）：**

```
messages 末尾：

  … user: 明天要带伞吗？
      │
      ▼
  assistant + tool_calls  ◀── 模型在 ① 里「写过」的调用（8 Token）
      │
      ▼
  tool: 有雨  ◀── Harness 在第 3 步填的真实结果（4 Token）
```

**示意 JSON（只标新增尾巴）：**

```json
{
  "messages": [
    "... 同请求 ① ...",
    {
      "role": "assistant",
      "tool_calls": [{ "id": "call_abc123", "function": { "name": "weather", "...": "..." } }]
    },
    { "role": "tool", "tool_call_id": "call_abc123", "content": "有雨" }
  ],
  "tools": [ "... 同 ① ..." ]
}
```

### 第 5 步 — 模型生成 + Harness 流式显示（对应 (c) 第 5 点）

**5a 模型侧（第二次 HTTP 响应）**

```
模型 API
   │  读 48 Token（含「有雨」）
   │  自回归生成 12 个输出 Token
   ▼
HTTP 响应
   ├── stream: false → 一段 JSON，content 里可有整句
   └── stream: true  → 多段 SSE（Server-Sent Events，服务器推送）
                       每小段仍是 JSON 片段，带 delta content
```

**示意（非流式，删减）：**

```json
{
  "choices": [{ "message": { "role": "assistant", "content": "杭州明天有雨，出门记得带伞。" } }],
  "usage": { "prompt_tokens": 48, "completion_tokens": 12 }
}
```

**5b Harness 侧（你看到的字从这里出）**

```
模型 API ──JSON 或 SSE 小块──▶ Harness
                                  │
                    ┌─────────────┴─────────────┐
                    ▼                           ▼
              Detokenize                    累加 Usage
              Token → 文字片段              （见下文 Usage 表）
                    │
                    ▼ Stream 到界面
              「杭州」→「明天」→ … →「伞。」
                    │
                    ▼
              追加 History，保存本轮对话
                    │
                    ▼
                 你的屏幕
```

### MCP：接上以后，第 1 步和第 3 步怎么变？

**MCP 不是模型，也不是「把模型 API 的 URL 换成 MCP」。** 模型那条 `POST …/chat/completions` **仍然存在**。

**第 1 步 — 没有 MCP（本例）**

```
Harness 读本地配置 / 代码里登记的工具
   │
   ▼
拼进 HTTP body 的 tools[] ──POST──▶ 模型 API
```

**第 1 步 — 有 MCP 时**

```
MCP Server（对外提供工具目录）
   ▲
   │  list tools（列举工具）
   │
Harness（MCP Client）
   │  把 MCP 描述转成 API 所需的 tools[] JSON
   ▼
仍是 Harness ──POST + messages + tools──▶ 模型 API
```

**第 3 步 — 没有 MCP（本例）**

```
Harness ──直接调已注册的 weather 实现──▶ 天气 HTTP
   │
   ▼
得到「有雨」→ 写 role: tool → 进入请求 ②
```

**第 3 步 — 有 MCP 时**

```
Harness ──MCP call tool: weather(杭州, 明天)──▶ MCP Server
                                                  │
                                                  ▼
                                            天气 HTTP / 其它后端
                                                  │
                                                  ▼
Harness ◀──MCP 返回「有雨」──────────────────────┘
   │
   ▼
仍写 role: tool → 进入请求 ②（与无 MCP 相同）
```

**不变的两步：** 第 2 步仍是模型在 JSON 里吐 `tool_calls`；第 4 步仍是 Harness 把 call + result 塞进 `messages` 再 POST。

---

## (a) 两次请求里各有什么？

左上三叠纸表示信息来源。下面的阶梯表示把消息依次接到末尾，`+` 后的数是这段新增的 Token 数。**看数字算长度，台阶高度不代表数量。**

| 加入哪次请求 | 材料 | 例子 | 新增 Token |
| --- | --- | --- | ---: |
| ① 和 ② | System · 系统提示 | 用中文简短回答 | 8 |
| ① 和 ② | History · 历史对话 | 我在杭州 | 12 |
| ① 和 ② | Prompt · 本轮提问 | 明天要带伞吗？ | 6 |
| ① 和 ② | Tools · 工具定义 | `weather` 需要城市和日期 | 10 |
| 仅 ② | Tool Call · 模型提出的调用 | `weather(杭州, 明天)` | 8 |
| 仅 ② | Tool Result · 工具返回值 | 有雨 | 4 |

所以请求 ① 的输入是 `8 + 12 + 6 + 10 = 36`。请求 ② 的输入是 `36 + 8 + 4 = 48`。注意那 8 个调用 Token：它们先是请求 ① 的**输出**，写回后又成了请求 ② 的**输入**。工具返回的 4 个 Token 只算进第二次输入。

### 原来的 36 个为什么还要发？

图里用的是无状态 API。模型只根据当次提供的上下文（Context）计算。Harness 必须把有关的历史带上，否则「明天要带伞吗？」这句话里没有地点。有些服务允许用会话 ID 续接，由服务端取回历史，原理仍是把需要的内容提供给本次推理。

**Context window（上下文窗口）**限制一次推理能容纳的序列长度。以输入和输出共用窗口的模型为例，请求 ② 要容纳 48 个输入 Token 和 12 个回答 Token，共 60 个。Harness 组装请求时就要给输出留空间；装不下时可以截取历史、做摘要或缩短工具结果。

## (b) 模型怎么写出「伞」？

右上把两个时刻画在一起：上排左边取用户提问做分词示例；右边的候选分数则来自请求 ② 已经生成到「杭州明天有雨，出门记得带」的时刻。模型在预测接下来的一枚 Token。

### 文字变成向量

- **Tokenizer（分词器）**把提问切成 `明天 | 要 | 带 | 伞 | 吗 | ？`。7 个字符在这里对应 6 个 Token。真实切法取决于词表，不一定一字一块。
- **Token ID（词表编号）**依次为 `17 | 42 | 53 | 86 | 11 | 9`。绿色的「伞」对应 86；编号只是查表地址，数字大小不表示词义。
- **Embedding（嵌入）**给每个 ID 查出一行长度为 `d` 的向量。`T` 个 Token 组成 `T × d` 的矩阵。绿色的第 4 行与左侧的 86 对应。图中只画了提问的 6 行，实际输入还包括其他消息。

### 展开一层 Transformer Block

`Block × L` 表示串联 L 层，上一层的输出是下一层的输入。图中浅绿区域放大一层，省略了归一化、位置编码和多头拼接等细节。

1. **Attention（注意力）**从输入表示 `X` 算出 Q（Query，查什么）、K（Key，用什么匹配）、V（Value，提供什么内容）。例如生成「伞」时，前文的「有雨」可以提供线索。
2. **权重矩阵**：一个注意力头计算 `A = softmax(QKᵀ / √dₖ + M)`。`dₖ` 是键向量的维数。因果掩码 `M` 禁止看未来的位置，所以格子的右上角留白。每行权重加起来是 1，`A V` 按权重汇总信息。
3. **FFN / MLP（前馈网络）**对每个位置的表示分别做变换。图中两个 `+` 是残差连接（Residual），分别把 Attention 和 FFN 各自的输入加回它们的输出。

首次处理输入叫 **Prefill**。之后逐个生成叫 **Decode**。推理服务可以把各层已经算过的 K、V 存在 **KV Cache** 里，解码时复用前面的位置，减少重复计算。

### 把分数变成下一个 Token

**LM Head（输出层）**把最后位置的表示变成词表中每个候选的分数（Logits）。为了方便手算，假设只有三个候选，用温度 1 做 Softmax：

| 候选 | 伞 | 包 | 水 |
| --- | ---: | ---: | ---: |
| Logits | 3 | 1 | 0 |
| 概率 | 84.4% | 11.4% | 4.2% |

「伞」的概率为 `e³ / (e³ + e¹ + e⁰) ≈ 84.4%`。这里的 Softmax 在**候选词之间**分配概率，Attention 里的 Softmax 在**上下文位置之间**分配权重。

这一次采样选中了「伞」。沿紫色虚线回到上排，把新 Token 接到序列后，再预测下一枚，直到遇到停止条件。采样不保证每次都选最高分。图中回答的一种示意切法是 `杭州 | 明天 | 有 | 雨 | ， | 出 | 门 | 记 | 得 | 带 | 伞 | 。`，共 12 个 Token。

## 回到底部：怎么读 Usage？

本例假设服务支持前缀缓存（Prompt Cache），请求 ② 的前 36 个输入 Token 全部命中，并采用「输入总数包含缓存命中」的口径。实际服务的最小缓存长度、计数和计价方式可能不同。

| 模型请求 | 输入 Input | 其中缓存命中 | 输出 Output |
| --- | ---: | ---: | ---: |
| ① 提出工具调用 | 36 | 0 | 8 |
| ② 根据结果回答 | 48 | 36 | 12 |
| 本轮合计 | **84** | **36** | **20** |

**36 已包含在 84 里。** 两次请求合计处理的输入和输出是 `84 + 20 = 104` 个 Token。不能再加 36，也不能拿 104 与一次请求的窗口上限直接比较。

- **History** 解决“这次能看到哪些旧消息”。即使不命中缓存，带进来的历史仍然可见。
- **KV Cache** 是推理内部保存的键和值。**Prompt Cache** 是服务在请求之间复用相同前缀计算的能力，底层可以复用 KV。它不等于 Harness 保存的聊天记录，也不等于应用直接缓存一次天气查询的结果。

## 自测

**读图与 Token**

1. 如果工具调用还没执行，模型手里有没有「有雨」这条信息？
2. 请求 ② 为什么是 48 个输入 Token，而不是新增的 12 个？其中哪 8 个来自模型？
3. 为什么算「伞」的概率和算 Attention 都会用到 Softmax？两次分别在比较什么？
4. 如果前缀缓存没命中，但两次请求内容没变，模型能看到的历史会变吗？输入总数会变吗？

**HTTP / MCP**

5. API Key 该在 HTTP 的哪一层？能放进 `messages` 吗？
6. 请求 ① 的响应里已有 `tool_calls` 时，天气服务被调用了吗？
7. 接上 MCP 后，模型 API 的 POST 地址要改成 MCP 地址吗？
8. `usage.prompt_tokens: 48` 是否包含「有雨」那 4 个 Token？

延伸阅读：[Harness 与模型怎么分工](harness-and-model-flow.md) · [LLM 推理：一轮怎么跑完](ai-beginner-execution-panorama.md)