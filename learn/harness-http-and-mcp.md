# HTTP、JSON 与 MCP：天气例子里的五条链路

配套架构图见 [harness-llm-inference.md](harness-llm-inference.md)。上一轮「我在杭州」，这一轮「明天要带伞吗？」。下面用**同一种竖向结构图**串起一整轮；JSON 只作示意。

**本天气例子没有走 MCP。** 工具由 Harness 自己接；文末单独画「若接上 MCP」时第 1、3 步多出来的那一层。

---

## 三个名词，各走哪条路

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

---

## 总览：一轮里谁连着谁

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

数字与读图说明一致：**① 输入 36、输出 8；② 输入 48（可缓存 36）、输出 12；一轮 Usage 合计 Input 84 / Cache 36 / Output 20。**

---

## HTTP 一包信里有什么？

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

---

## 第 1 步 — 请求 ①（还没有「有雨」）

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

没有历史，模型不知道城市在哪；所以 ① 必须把杭州带进 `messages`。

---

## 第 2 步 — 模型返回（仍是 JSON，不是最终回答）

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

---

## 第 3 步 — Harness 执行工具（本例无 MCP）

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

若失败，Harness 也会把错误字符串写进 `role: tool`，再发 ②，让模型用自然语言解释。

---

## 第 4 步 — 请求 ②（比 ① 多两段消息）

```
Harness
   │  保留 ① 的全部 messages
   │  ＋ assistant 带 tool_calls（① 的输出，约 8 Token）
   │  ＋ tool 「有雨」（约 4 Token，id 对齐 call_abc123）
   │  仍带 tools 说明书、API Key
   ▼
Harness ──HTTPS POST + 更长 JSON──▶ 模型 API
   │  无状态 API：必须整包重发，模型不记住上次 TCP 连接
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

---

## 第 5 步 — 模型生成 + Harness 流式显示

### 5a 模型侧（第二次 HTTP 响应）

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

### 5b Harness 侧（你看到的字从这里出）

```
模型 API ──JSON 或 SSE 小块──▶ Harness
                                  │
                    ┌─────────────┴─────────────┐
                    ▼                           ▼
              Detokenize                    累加 Usage
              Token → 文字片段              Input 84 / Cache 36 / Output 20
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

**Stream** 不等于「模型一次打完」；Harness **收到一段就画一段**。完整句是拼出来的，不是复制某一段原始 HTTP body。

---

## MCP：接上以后，第 1 步和第 3 步怎么变？

**MCP 不是模型，也不是「把模型 API 的 URL 换成 MCP」。** 模型那条 `POST …/chat/completions` **仍然存在**。

### 第 1 步 — 没有 MCP（本例）

```
Harness 读本地配置 / 代码里登记的工具
   │
   ▼
拼进 HTTP body 的 tools[] ──POST──▶ 模型 API
```

### 第 1 步 — 有 MCP 时

```
MCP Server（对外提供工具目录）
   ▲
   │  list tools（列举工具）
   │
Harness（MCP Client）
   │  把 MCP 描述转成 API 所需的 tools[] JSON
   ▼
仍是 Harness ──POST + messages + tools──▶ 模型 API
   （URL、API Key、messages 规则与无 MCP 时相同）
```

### 第 3 步 — 没有 MCP（本例）

```
Harness ──直接调已注册的 weather 实现──▶ 天气 HTTP
   │
   ▼
得到「有雨」→ 写 role: tool → 进入请求 ②
```

### 第 3 步 — 有 MCP 时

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

## 自测

1. API Key 该在 HTTP 的哪一层？能放进 `messages` 吗？
2. ① 的响应里已有 `tool_calls` 时，天气服务被调用了吗？
3. 接上 MCP 后，模型 API 的 POST 地址要改成 MCP 地址吗？
4. ② 的 `prompt_tokens: 48` 是否包含「有雨」？

延伸阅读：[harness-llm-inference.md](harness-llm-inference.md) · [Harness 与模型怎么分工](harness-and-model-flow.md)