# 一轮请求：Harness 与模型怎么分工

先记住边界，再按时间走一轮。模型内部怎么切 Token、怎么做 Attention，见 [LLM 推理：一轮怎么跑完](ai-beginner-execution-panorama.md)。这篇只回答：每一步是谁在做。

要把 Harness 步骤和模型内部推理放在同一张详图里看，打开 [Harness 与模型：一轮从输入到输出](harness-llm-inference.md)。

![一轮请求：Harness 与模型怎么分工](harness-and-model-flow.png)

## 一句话边界

**Harness**（智能体外壳 / 运行时）负责收集输入、拼 Context、调接口、执行工具、写回历史、计费与重试。**模型**负责 Tokenizer → Embedding → Transformer → Logits → 采样出下一个 Token。

| 谁 | 负责什么 | 不负责什么 |
| --- | --- | --- |
| Harness | 收消息、拼 System / History / Tools、发请求、跑工具、把结果塞回去、流式显示、写 History、记 Usage、失败重试 | 不算下一个 Token |
| 模型 | 把这一次收到的 Context 变成下一个 Token，或吐出 Tool Call | 不保存上一轮，不执行工具，不画聊天界面 |

模型看见的只有这一次请求里的 Context。聊天窗口里那些历史，是 Harness 存着、每次再发过去的。

## 先认这些词

| 术语 | 一句中文 |
| --- | --- |
| Harness | 智能体外壳。包在模型外面，负责把一轮请求跑完 |
| Model | 模型。只根据这一次输入计算输出 |
| Prompt | 你这一次新输入的话 |
| System | 系统说明，规定助手怎么回答 |
| History | 历史对话 |
| Tools | 工具定义，告诉模型有哪些工具 |
| Context | 这一次模型能看见的全部材料 |
| Context window | 这一次 Context 最多能装多长 |
| Tool Call | 模型提出「我要调用某个工具」 |
| Tool result | 工具真正跑完后的结果 |
| Stream | 流式输出。生成一点，就先显示一点 |
| Usage | 用量。Input、Cache、Output 分开记 |
| Stateless | 无状态。模型自己不保留上一轮 |
| KV Cache | 模型计算时留下的 Key / Value，供同一轮后续 Token 复用 |
| Harness Cache | 外壳或服务商对提示词前缀的复用，常记在 Usage 的 Cache 里 |

颜色和上一张图一致：蓝是 Harness 和 Prompt，灰是 System / History，tan 是 Tools 和 Tool Call，粉是模型计算，绿是回答和 Cache。

## 按时间走一轮

下面按发生顺序。每一步前面的标记表示是谁在做。图上是从下往上看，顺序和这里相同。

### 1. [Harness] 收下用户消息

你发出 Prompt。先接到这句话的是 Harness，不是模型。此时模型还没开始算。

### 2. [Harness] 拼好 Context

Harness 把这一次要给模型看的材料拼在一起：

- System
- History
- Prompt
- Tools

拼的时候要遵守 **Context window**。这是 Harness 组装 Context 时的长度预算。历史太长，Harness 要截断、摘要，或丢掉较早的部分。模型不会自己决定「上一轮还要不要带上」。

### 3. [Harness] 发出 HTTP Request

Harness 把拼好的 Context 发给模型接口。请求失败、超时、被限流时，由 Harness 决定要不要重试。模型不负责产品层的重试。

### 4. [模型] Tokenizer → Embedding

模型收到的仍是文字材料。它先做 Tokenizer，把文字切成 Token，再做 Embedding，把每个 Token 变成一列数字。形状从 `T` 变成 `T × d`。

Harness 也可能先数一遍 Token，只是为了检查有没有超出窗口。真正拿去计算的切分，发生在模型这一侧。

### 5. [模型] Transformer 计算

Token 进入 Transformer Block。同一套计算重复 L 层。每层里，Attention 用 Q、K、V 对照已经看见的内容，再经过 FFN / MLP。细节见上一篇的总览图。

这一步里会出现 **KV Cache**：模型把已经算过的 Key / Value 留下来，后面生成下一个 Token 时可以复用。它服务的是这一轮计算，不是聊天记录。

### 6. [模型] Logits → 采样出下一个 Token

最后得到 Logits，也就是各候选的分数。再采样出下一个 Token。选出后接回序列，继续算下一个，直到 Stop。

如果模型判断需要工具，它在这里吐出的是 **Tool Call**，不是最终回答。Tool Call 只是一张「请调用哪个工具、参数是什么」的说明。

### 7. [Harness] 执行工具

真正去跑 search、read 或其他工具的，是 Harness。模型不会自己打开文件，也不会自己发搜索请求。

工具失败时，要不要重试、把错误写成什么样，也是 Harness 的事。

### 8. [Harness] 把工具结果写回 Context，再请求一次

Harness 把 Tool result 放进 Context。因为模型是无状态的，这一次新请求仍要带上 System、History、Prompt、Tools，以及刚刚得到的工具结果。

然后 Harness 再发一次 HTTP Request。模型根据新的 Context 继续算。

### 9. [模型] 给出最终回答

工具结果已经在 Context 里之后，模型继续逐 Token 生成，直到给出最终回答。它交出的是 Token 或文字片段，不是屏幕上的聊天界面。

### 10. [Harness] 流式渲染、写回历史、记账

模型一边生成，Harness 一边接收。收到一段就显示一段，所以你看见字在往外冒。这叫 Stream。渲染是 Harness 在做。

回答结束后，Harness 把这一轮的用户话和模型回答写进 History，留给下一轮再发。同时记下 Usage：

| 账 | 看什么 |
| --- | --- |
| Input | 送入的 Token |
| Cache | 前缀复用 |
| Output | 新生成的 Token |

如果这一轮没有调用工具，第 6 步之后就直接进入第 9、第 10 步。工具可以调用零次，也可以连续多次。每次都是：模型吐出 Tool Call，Harness 执行，Harness 写回，再请求模型。

## 四个容易混的点

### 模型是无状态的

模型记不住上一轮。一次请求结束，它不保留「你刚才问过什么」。

你觉得它记得，是因为 Harness 保存了 History，并在下一次请求时把 History 重新放进 Context。Harness 如果没把上一轮发过去，模型就看不见。

所以「带上历史」是 Harness 的工作。模型每次都只处理当前这一包 Context。

### KV Cache 和 Harness 缓存不是一回事

| | KV Cache | Harness Cache |
| --- | --- | --- |
| 在哪 | 模型计算过程中 | Harness 或服务商的用量与复用 |
| 存什么 | 已算过的 Key / Value | 提示词前缀是否可以复用 |
| 干什么 | 同一轮里生成下一个 Token 时，不必把前缀从头再算 | 重复的 System / History 可以少付或少算一部分 |
| 你在哪看见 | 通常看不见，属于推理内部 | Usage 里的 Cache |

两者都和「复用以前的计算」有关，所以容易混。KV Cache 不是聊天记录。Usage 里的 Cache 也不是把 KV 格子直接显示给你看。

### Context window 是组装时的预算

Context window 限制的是**这一次**能装多长。Harness 拼 Context 时就要按这个预算取舍。

它不是 Usage。Usage 是会话加总，会把多次请求的 Input、Cache、Output 记在一起。窗口管这一次装不装得下，用量管这一段会话记了多少。

模型只能看见 Harness 实际放进这次请求的内容。没放进去的历史，等于这一次不存在。

### 流式输出是 Harness 边收边渲染

模型是逐 Token 生成的。Harness 不必等整段回答全部完成，收到一段就可以先显示一段。

所以屏幕上的「正在输出」，是 Harness 在渲染。模型并不知道聊天窗口长什么样，也不负责把字画到屏幕上。

## 用一个回合对上号

假设你问：「先看懂一轮」，而且模型需要先读一份说明。

1. [Harness] 收到这句 Prompt。
2. [Harness] 拼上 System、History、Tools，确认没超出 Context window。
3. [Harness] 发给模型。
4. [模型] 切 Token、计算，吐出 Tool Call：去读那份说明。
5. [Harness] 执行读取，把结果写回 Context，连同 History 再发一次。
6. [模型] 根据说明生成回答 Token。
7. [Harness] 边收边显示，把问答写入 History，记下 Usage。

下一轮你再提问时，模型仍然是空白的。还是 Harness 把更新后的 History 重新发给它。

## 自测

1. 用户按下发送后，第一个接到 Prompt 的是谁？
2. System、History、Tools 是谁拼进 Context 的？
3. 模型吐出 Tool Call 之后，谁去真正执行工具？
4. 为什么第二次请求还要再带上 History？
5. KV Cache 和 Usage 里的 Cache 差在哪？
6. Context window 和 Usage 为什么不能当成同一本账？
7. 字在屏幕上一个个出现，是模型在画界面，还是 Harness 在渲染？

七题都能讲清，这一轮的分工就算过了。模型内部每一步怎么算，回到 [LLM 推理：一轮怎么跑完](ai-beginner-execution-panorama.md)。合并详图见 [Harness 与模型：一轮从输入到输出](harness-llm-inference.md)。
