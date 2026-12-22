# HTTP、JSON 与 MCP：天气例子里的五条链路

配套架构图见 [harness-llm-inference.md](harness-llm-inference.md)。上一轮你说「我在杭州」，这一轮问「明天要带伞吗？」。下文用同一条故事，把 **Harness 和模型之间到底传了什么**、**和 MCP 是什么关系**讲细。

**重要声明：这次天气例子没有走 MCP。** 工具是 Harness 自己接好的「天气服务」；后面单独用一小段说明：如果接上 MCP，第 1 步和第 3 步会多发生什么。

---

## 先分清三件事

| 名字 | 一句话 | 谁在用 |
| --- | --- | --- |
| **HTTP**（超文本传输协议） | 互联网上「发一封信、收一封回信」的规矩 | Harness ↔ 模型 API；Harness ↔ 天气服务 |
| **JSON**（JavaScript 对象表示法） | 用花括号和引号写成的结构化文本，程序好解析 | 请求体、模型 API 的响应体 |
| **MCP**（Model Context Protocol，模型上下文协议） | Harness **发现、列举、调用外部工具**时用的一种标准协议 | 只在「工具层」；**不是**模型本身，也**不是** HTTP 的另一个名字 |

模型 API 的对话几乎总是：**Harness 发 HTTP，信里装 JSON；模型服务算完，再 HTTP 回 JSON。** 你在聊天窗口里看到的汉字，是 Harness 根据 JSON 里的 Token 再解码、再拼出来的，不是响应体里直接有一段「最终作文」。

---

## HTTP 请求是什么？

可以把一次 **HTTP Request（HTTP 请求）** 想成 Harness 向模型服务商的某个 **Endpoint（端点，可理解为网址 + 路径）** 投递的一包数据。

### 谁发给谁？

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

- **发请求的一方**：Harness（或它内部的 HTTP 客户端库）。
- **收请求的一方**：模型提供商的 **API Server（API 服务器）**。
- **你**不直接跟模型 API 握手；你的问题先进入 Harness，由 Harness 组包、带密钥、发 HTTP。

### 地址与方法

- **URL**（Uniform Resource Locator，统一资源定位符）：例如 `https://api.example.com/v1/chat/completions`。**示意地址，不是真实厂商链接。**
- **Method（方法）**：这类对话接口几乎总是 **POST**（提交一段内容让服务器处理）。GET 一般用来「只取不改变」，不适合塞进很长的对话。

### 请求头 Request Headers（元数据，不进「正文故事」）

常见几项（名字因厂商略有不同，角色类似）：

| 请求头（示意名） | 作用 |
| --- | --- |
| `Content-Type: application/json` | 告诉对方：下面 body 是 JSON |
| `Authorization: Bearer sk-····` | **API Key（接口密钥）**：证明「是付费/授权客户在调用」。Harness 从配置或环境变量读取，**绝不**写进给用户看的文档或截图。下文一律写 `Bearer sk-REDACTED` |
| `Accept: application/json` | 希望响应也是 JSON |

**API Key 只解决「谁有权调用模型 API」**，不替模型执行天气查询，也不代替 Harness 跑工具。

### 请求体 Request Body（JSON）里常有什么？

以「聊天 + 可选工具」类接口为例，Harness 组装的 JSON 常包含：

| 字段 | 含义 |
| --- | --- |
| `model` | 用哪一个 **Model（模型）** 权重版本，例如 `gpt-example-small`（示意名） |
| `messages` | **Messages（消息列表）**：system / user / assistant / tool 等角色的一串记录，模型读的是它们 |
| `tools` | **Tools（工具定义）**：告诉模型「你可以调哪些函数、参数长什么样」——只是**说明书**，不是执行结果 |
| `stream`（可选） | 是否 **Stream（流式）** 返回：为 `true` 时响应可能分多段到达（第 5 步会用到） |

模型**不会**因为你在 `tools` 里写了 `weather` 就自动去查天气；它最多在输出里生成一条 **Tool Call（工具调用）** 结构，等 Harness 去真的执行。

### 响应里是什么？

**HTTP Response Body（响应体）** 仍是 JSON，不是你在界面里看到的整段中文。典型内容：

- `choices[0].message`：可能是普通 **Assistant（助手）** 文字，或带 `tool_calls` 的调用指令
- `usage`：**Usage（用量）**：`prompt_tokens`、`completion_tokens` 等（与架构图里 Input / Output 对应，具体字段名因厂商而异）

Harness 的职责之一：读 JSON → 若是 Tool Call 就去跑工具 → 若是 Token 流就解码并显示。

---

## 用天气例子：请求 ① 与 ② 各发了什么？

数字与 [harness-llm-inference.md](harness-llm-inference.md) 一致：**① 输入 36 Token，输出 8；② 输入 48 Token（其中 36 可命中 Prompt Cache），输出 12。** 下面 JSON **大幅删减，仅作示意**，字段名接近常见 OpenAI 风格 API。

### 请求 ①：还没有「有雨」

**Harness 手里有什么：**

- 系统提示（8 Token）
- 历史：「我在杭州」（12 Token）
- 本轮用户问题：「明天要带伞吗？」（6 Token）
- 工具定义 `weather(city, date)`（10 Token）
- **没有** Tool Call，**没有** Tool Result，**没有**天气预报文本

**示意：HTTP POST + JSON body**

```json
{
  "model": "example-chat-model",
  "messages": [
    { "role": "system", "content": "用中文简短回答。" },
    { "role": "user", "content": "我在杭州" },
    { "role": "assistant", "content": "好的，已记住你在杭州。" },
    { "role": "user", "content": "明天要带伞吗？" }
  ],
  "tools": [
    {
      "type": "function",
      "function": {
        "name": "weather",
        "description": "查询指定城市、日期的天气",
        "parameters": {
          "type": "object",
          "properties": {
            "city": { "type": "string" },
            "date": { "type": "string" }
          },
          "required": ["city", "date"]
        }
      }
    }
  ]
}
```

**示意：模型 API 返回的 JSON（不是最终显示文字）**

```json
{
  "choices": [
    {
      "message": {
        "role": "assistant",
        "content": null,
        "tool_calls": [
          {
            "id": "call_abc123",
            "type": "function",
            "function": {
              "name": "weather",
              "arguments": "{\"city\":\"杭州\",\"date\":\"明天\"}"
            }
          }
        ]
      }
    }
  ],
  "usage": {
    "prompt_tokens": 36,
    "completion_tokens": 8
  }
}
```

Harness 解析到 `tool_calls` 后进入**第 3 步**；此时模型侧仍**没有**「有雨」这条事实，只有「我想查杭州明天天气」的意图。

---

### 请求 ②：为什么多了 Tool Call 和 Tool Result？

因为**第 3 步** Harness 已经执行工具，必须把「模型刚才要什么」和「工具实际返回什么」写回 `messages`，模型在第二次推理时才能像人一样「看过预报再回答」。

**Harness 手里新增：**

1. **Assistant 消息 + tool_calls**（占约 8 Token 的调用描述，与 ① 的输出一致）
2. **Tool 消息**（Tool Result，工具结果，本例「有雨」约 4 Token），并带上 `tool_call_id` 与上面的 `call_abc123` 对齐

**示意：第二次 JSON body（在 ① 基础上追加两条）**

```json
{
  "model": "example-chat-model",
  "messages": [
    { "role": "system", "content": "用中文简短回答。" },
    { "role": "user", "content": "我在杭州" },
    { "role": "assistant", "content": "好的，已记住你在杭州。" },
    { "role": "user", "content": "明天要带伞吗？" },
    {
      "role": "assistant",
      "content": null,
      "tool_calls": [
        {
          "id": "call_abc123",
          "type": "function",
          "function": {
            "name": "weather",
            "arguments": "{\"city\":\"杭州\",\"date\":\"明天\"}"
          }
        }
      ]
    },
    {
      "role": "tool",
      "tool_call_id": "call_abc123",
      "content": "有雨"
    }
  ],
  "tools": [ "... 同请求 ① ..." ]
}
```

**第二次多了什么、为什么：**

| 多出来的消息 | 谁产生 | 作用 |
| --- | --- | --- |
| 带 `tool_calls` 的 assistant | 模型在 ① 的输出 | 留档：「模型曾请求调用 weather」 |
| `role: tool` 的条目 | Harness 在跑完工具后写入 | 把**真实世界**的返回值交给模型 |

因此 ② 的输入 Token 是 `36 + 8 + 4 = 48`。那 8 个 Token 先是 ① 的**输出**，写回后又变成 ② 的**输入**。

**示意：第二次模型返回（流式或非流式本质相同，这里用非流式一段 JSON）**

```json
{
  "choices": [
    {
      "message": {
        "role": "assistant",
        "content": "杭州明天有雨，出门记得带伞。"
      }
    }
  ],
  "usage": {
    "prompt_tokens": 48,
    "completion_tokens": 12
  }
}
```

注意：`content` 里虽是完整句子，许多实现仍会在内部按 **Token** 生成；若 `stream: true`，Harness 会收到多段 **SSE**（Server-Sent Events，服务器推送事件）小块，每块里仍带 JSON 片段。

---

## MCP 是什么？和这次天气例子的关系

**MCP（Model Context Protocol）** 是 Harness **连接工具世界** 的一种开放协议：怎么列出有哪些工具、怎么传参数、怎么拿结果。它运行在 **Harness ↔ 工具服务（MCP Server）** 之间。

- **不是** 神经网络模型本身。
- **不是** 「发 HTTP 给模型 API」的同义词；模型 API 那条 HTTP 链路依然存在。
- **是** 当工具很多、来自不同进程或远程服务时，让 Harness 用**统一方式**发现与调用工具的约定。

### 没有 MCP 时，工具怎么接？

Harness 作者往往在代码里**写死**或**配置文件**里登记：

- 函数名 `weather`
- 参数校验规则
- 真正去调用的 URL（例如内部天气微服务的 HTTP）或本地库

第 3 步流程：**解析 JSON 里的 tool_call → 在本地映射表里找到 `weather` 的实现 → 发 HTTP（或其它 RPC）到天气服务 → 得到字符串「有雨」**。

**本次天气例子就是这种经典接法：没有 MCP。**

### 有 MCP 时，第 3 步多了什么？

多了一层 **MCP Client（Harness 内）↔ MCP Server（工具提供方）** 的标准对话，例如：

1. Harness 启动或连接时，向 MCP Server **list tools（列举工具）**，拿到与 `tools` 字段兼容的描述；
2. 执行时按 MCP 规定的 **call tool** 消息传入 `city`、`date`；
3. MCP Server 内部再去调真实天气 API，把文本结果返回给 Harness；
4. Harness 仍把结果写成 `role: tool` 消息，组进**请求 ②** 的 HTTP JSON。

模型 API 那一跳 **不变**：仍然是 Harness 发 HTTP + `messages` + `tools`。

### 若接上 MCP，第 1 步和第 3 步怎么变？（仍可与天气故事对照）

| 步骤 | 没有 MCP（本例） | 接上 MCP |
| --- | --- | --- |
| **第 1 步** | Harness 从自有配置生成 `tools` 数组，塞进 HTTP body | Harness 可先向 MCP Server **同步工具列表**，再转成 API 所需的 `tools` JSON；发模型 HTTP 的方式不变 |
| **第 3 步** | Harness 直接调内置/配置的 `weather` 实现 | Harness 通过 MCP **call** `weather`；由 MCP Server 访问天气 HTTP；Harness 只收 MCP 返回的「有雨」 |

无论哪条路线，**第 2 步**都是模型在响应 JSON 里产出 `tool_calls`，**第 4 步**都是 Harness 把 call + result 塞进 `messages` 再发 HTTP。

---

## 五步展开：谁在做、手里有什么

### 第 1 步 — Harness 发送请求 ①

| | |
| --- | --- |
| **谁在做** | Harness |
| **手里有什么** | 用户新问题；从 **History（历史）** 读出「杭州」；System 提示；工具说明书 `tools`；API Key；模型端点 URL |
| **对外动作** | 组 JSON → `POST` → 模型 API |
| **还没有什么** | 天气预报；Tool Result；模型最终回答 |

模型此时若被问「明天要带伞吗」，光靠这句看不出城市，所以 Harness 必须把历史一并放进 `messages`。

---

### 第 2 步 — 模型提出 Tool Call

| | |
| --- | --- |
| **谁在做** | 模型服务（推理集群里的 **Tokenizer + Transformer + 采样**） |
| **手里有什么** | 仅请求 ① 的 36 个输入 Token 对应的上下文；`tools` 里的 schema；**没有**工具执行权限 |
| **对外动作** | 返回 HTTP 响应 JSON：`tool_calls` + `weather` + 参数 JSON 字符串 |
| **还没有什么** | 天气 API 的调用；「有雨」进入上下文 |

这是 **Completion（补全）**：模型在「继续写下去」时，选择了符合工具格式的输出，而不是直接写散文回答。

---

### 第 3 步 — Harness 执行工具

| | |
| --- | --- |
| **谁在做** | Harness（**本例不走 MCP**，直接调已注册的天气实现） |
| **手里有什么** | 第 2 步解析出的 `name`、`arguments`；工具白名单；天气服务的地址或 SDK |
| **对外动作** | 校验参数 → 调用天气服务（通常是又一次 **HTTP** 或其它 RPC）→ 得到「有雨」 |
| **模型在干什么** | 无；模型不执行工具，也不接收天气 HTTP |

若工具报错，Harness 仍会把错误文本写进 `role: tool`，再发请求 ②，让模型向用户解释失败。

---

### 第 4 步 — Harness 发请求 ②

| | |
| --- | --- |
| **谁在做** | Harness |
| **手里有什么** | 请求 ① 的全部 `messages`；assistant 的 `tool_calls`；tool 的「有雨」；仍要带 `tools` 与 API Key |
| **对外动作** | 更长 JSON → 又一次 `POST` → 模型 API |
| **为什么发第二次** | 无状态 API：模型不会记得上一 HTTP 连接；必须把预报写进 `messages` 模型才能「看到」 |

---

### 第 5 步 — 模型生成回答，Harness 显示

| | |
| --- | --- |
| **模型侧** | 读 48 Token 输入；自回归生成 12 个输出 Token；响应 JSON（或流式多段 JSON） |
| **Harness 侧** | **Detokenize（反分词）**：Token →  UTF-8 文本片段；**Stream** 到界面；追加 **History**；累加 **Usage**（本例一轮合计 Input 84、Cache 36、Output 20，见架构图说明） |
| **你看到的** | 「杭州明天有雨，出门记得带伞。」—— 是 Harness 渲染结果，不是复制粘贴某一段原始 HTTP body |

---

## 小结对照表

| 问题 | 答案 |
| --- | --- |
| 「向模型 API 发 HTTP」是啥？ | Harness 用 POST 把 JSON（`model` + `messages` + `tools`）送到云端推理服务，并带 API Key |
| 模型返回的是最终文字吗？ | 通常是 JSON；文字在 `content` 或流式片段里，Harness 还要解码、拼接、显示 |
| ② 比 ① 多了啥？ | `messages` 里多 assistant 的 tool_calls + tool 的 result |
| MCP 是啥？ | Harness 连工具的标准协议；不是模型，不是模型 HTTP 的替代品 |
| 本例用了 MCP 吗？ | **没有**；天气是 Harness 直连（或内置）工具实现 |

---

## 自测

1. 如果把 API Key 写进 `messages` 发给模型，对不对？应该放在哪？
2. 请求 ① 的响应里出现 `tool_calls` 时，天气 HTTP 已经发了吗？
3. 接上 MCP 后，模型 API 的 URL 会改成 MCP 的地址吗？
4. `usage.prompt_tokens: 48` 里的 48，是否包含「有雨」那 4 个 Token？

延伸阅读：[harness-llm-inference.md](harness-llm-inference.md) · [Harness 与模型怎么分工](harness-and-model-flow.md)