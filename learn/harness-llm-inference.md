# Harness 与模型：一轮从输入到输出

对着这张图学。图分成三块虚线面板：(a) 是 Harness，(b) 是模型，(c) 是无状态、两种 Cache 和 Usage。每块标了 Harness 或模型。示意数字只用来看结构。

![Harness 与模型：一轮从输入到输出](harness-llm-inference.png)

分工边界见 [Harness 与模型怎么分工](harness-and-model-flow.md)。模型内部更早的一版细图见 [LLM 推理：一轮怎么跑完](ai-beginner-execution-panorama.md)。

## 怎么看

1. 先看 (a)。Harness 收下 Prompt，拼 Context，发 HTTP Request。模型若提出 Tool Call，由 Harness 执行并写回。最后由 Harness 做 Stream、写 History、记 Usage。
2. 再看 (b)。模型做 Tokenizer、Embedding、Block × L、Logits 和 Next Token。Block 里有 Attention、Q / K / V、FFN 和 Residual。
3. 再看颜色。蓝是 Prompt，灰是 System / History，tan 是 Tools 和 Tool Call，粉是 Attention、KV Cache 和 Output，绿是 Response 和 Cache。
4. 最后看 (c)。模型无状态，History 每次由 Harness 重发。KV Cache 和 Harness Cache 不是同一种东西。Usage 是会话加总。

## 边界

**Harness** 负责收集输入、拼 Context、调接口、执行工具、写回历史、计费与重试。**模型**负责 Tokenizer → Embedding → Transformer → Logits → 采样出下一个 Token。

| 谁 | 做什么 | 不做什么 |
| --- | --- | --- |
| Harness | 收 Prompt、拼 Context、发 HTTP、跑工具、写回、流式渲染、写 History、记 Usage | 不算下一个 Token |
| 模型 | 切 Token、查 Embedding、做多层计算、采样、必要时吐出 Tool Call | 不存上一轮，不执行工具，不画界面 |

## (a) Harness

### Harness · Receive

用户发出 Prompt。先接到的是 Harness。图上的例句是「先看懂一轮」。

### Harness · Assemble Context

Harness 把 System、History、Prompt、Tools 拼成这一次的 Context。Context window 是组装时的长度预算。超长的历史由 Harness 取舍。模型不会自己决定带上哪一段旧对话。

### Harness · HTTP Request

Harness 把拼好的 Context 发给模型接口。失败和超时由 Harness 重试。

## (b) 模型

### 模型 · Tokenizer

文字切成 Token，并得到 Token ID。图上 5 个字「先看懂一轮」切成 4 个 Token：`先` `看` `懂` `一轮`。编号 `1182` `904` `331` `2760` 是示意。后面的长度按 Token 计。

### 模型 · Embedding

每个 Token ID 查出一列长度 `d` 的数字。形状从 `T` 变成 `T × d`。到这里，模型处理的是数字，不是汉字。

### 模型 · Transformer Block × L

同一套计算重复 L 层。图上只展开一层。

**Attention** 在红虚线框里。Q 是当前 Token 的问题，K 是已看见内容的索引，V 是这些内容带着的信息。`QKᵀ` 得到分数表，Softmax 把分数变成权重，再按权重取出 V。

然后 **FFN / MLP** 对每个 Token 再变换一次。**Residual** 把结果加回进入这一层之前的表示。

**KV Cache** 留下这一轮已经算过的 Key / Value。生成下一个 Token 时可以复用，不必把前缀从头再算。它不是聊天记录。

### 模型 · Logits → Softmax → Next Token

Logits 是各候选的分数。图上 `完` 的分数最高，只是示意。Softmax 之后变成概率，再采样出下一个 Token。选出后接回序列，再算下一个，直到 Stop。这就是逐 Token 生成。

如果需要工具，模型在这里吐出 **Tool Call**，例如工具名 `read` 和参数。模型只提出调用，自己不执行。

### Harness · Run Tool

Harness 真正执行 search / read。工具结果由 Harness 拿回来。

### Harness · Write Back + HTTP Request

Harness 把 Tool result 写回 Context，并再次带上 System、History、Prompt，然后重新请求模型。模型是无状态的，所以 History 必须重发。

### 模型 · Response Tokens

模型根据新的 Context 继续逐 Token 生成最终回答。Detokenize 把 Token 还原成文字片段。图上绿色的「完」是新生成的 Token。

### Harness · Stream + History + Usage

模型一边生成，Harness 一边接收并显示，所以字会往外冒。回答结束后，Harness 把这一轮写回 History，并记下 Usage：

| 账 | 看什么 |
| --- | --- |
| Input | 送入的 Token |
| Cache | 前缀复用 |
| Output | 新生成的 Token |

Usage 是 Harness 记的账，不是模型在画用量面板。

## (c) 边界

### Stateless · 模型无状态

第 1 次请求、工具之后的第 2 次请求、下一轮的第 3 次请求，都由 Harness 重新组装。模型每次只看见这一包 Context。History 存在 Harness 里。没重发，模型就看不见上一轮。

### 两种 Cache

| | KV Cache | Harness Cache |
| --- | --- | --- |
| 谁的 | 模型计算内部 | Harness 或服务商 |
| 留什么 | Key / Value | 提示词前缀能否复用 |
| 用在哪 | 同一轮生成下一个 Token | Usage 里的 Cache |
| 不是什么 | 不是 History | 不是 KV 格子本身 |

### Stream + Usage

右边的 36、84、12 是示意。Input 可拆成 System、History、Prompt、Tools。Cache 表示前缀复用。Output 是本轮新生成的 Token。Context window 管这一次装不装得下，Usage 管会话加总。不要把示意数字加起来对真实账单。

## 自测

1. Prompt 最先被谁接到？
2. Tokenizer、Embedding、Attention、Logits 是谁在做？
3. Tool Call 和 Run Tool 分别是谁？
4. 为什么第二次请求还要重发 History？
5. KV Cache 和 Usage 的 Cache 差在哪？
6. 字在屏幕上往外冒，是谁在渲染？
7. Context window 和 Usage 为什么是两本账？
