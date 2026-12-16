---
name: ai-bottom-up
description: >-
  自底向上讲解大模型聊天推理（用户输入→回复）的数学与工程积木，并映射到推荐系统架构图中的同类算子。
  Use when the user asks for AI底层、从零学AI、Transformer原理、prompt到输出流程图、
  tokenization、attention、KV cache、采样、InfoNCE、CCFormer、OSQ-VAE 等初学者讲解或流程图。
---

# AI Bottom-Up · 自底向上学 AI

面向**绝对初学者**：先讲「数字与张量」等积木，再叠成「用户输入一句 prompt → 模型吐出一段文字」的完整推理链路。推荐系统图（CCFormer、OSQ-VAE）用作**同一套积木的进阶对照**，不是主线流程图的主体。

主线：**LLM chat inference**（自回归解码）。对照：推荐里的 embedding / attention / FFN / residual / InfoNCE。

## 如何使用本 Skill（给其他 Agent）

1. **先读本文件**，按「学习顺序」章节讲解；需要细节时再打开 `references/`。
2. **产出物默认**：中文为主、保留英文术语；初学者流程图用 Mermaid；数据形状写近似（如 `[B, T, D]`）。
3. **流程图必须覆盖**：tokenize → tokenize → embed(+pos) → N×(Attn+FFN+Norm+Res) → logits → sample → detokenize → 循环（+ KV cache）。
4. **对照图**（可选附录）：`references/ccformer-architecture.jpg`、`references/osq-vae-generative-rec.jpg` — 标出与 LLM 同名的积木，勿喧宾夺主。
5. **语气**：先白话一句，再给精确术语；避免一次抛出整套公式。
6. **不要**：把训练细节当成推理主线；损失（CE / InfoNCE）只作短对比。

### 推荐输出结构

```text
1. 一句话总览（用户字 → token → 向量 → 层叠变换 → 下一个字概率 → 采样 → 拼回去）
2. 总览 Mermaid（10–20 节点）
3. 放大子图：Tokenizer / Embedding、Transformer Block、Logits+Sampling、KV Cache 循环
4. 每步：做什么、数据形状、为什么存在
5. （可选）与 CCFormer / OSQ-VAE 的积木对照表
```

---

## 学习顺序（积木 → 整机）

按下列顺序教；后面步骤依赖前面。

### 0. 数字、向量、张量（tensor）

- **白话**：AI 不直接「懂中文」，只算数字。一个数是标量；一排数是**向量**；表格是**矩阵**；更高维叫**张量**。
- **形状记号**：`[B, T, D]` = batch × 序列长度 × 隐藏维度。单条聊天常取 `B=1`。
- **对照**：架构图里彩色格子条带 ≈ 张量；序列 token 网格 ≈ `[L, d]`。

### 1. 矩阵乘法（matmul）与线性层（Linear / Dense）

- **白话**：线性层 =「把向量乘一张权重表再加偏置」→ 换到另一个空间。
- **式子**：`y = x W + b`（`x`: `[..., in]`，`W`: `[in, out]`，`y`: `[..., out]`）。
- **为什么**：几乎所有「变换」都由 matmul 组成；Attention / FFN / 输出头都是。
- **对照**：OSQ-VAE HPR 的 Context/Path Tower 里的 Linear；CCFormer 的投影。

### 2. Embedding / Lookup（查表）

- **白话**：词表里每个 token id 对应一行可学习向量；查 id 就取出那一行。
- **形状**：ids `[B, T]` → embeds `[B, T, D]`。
- **为什么**：离散符号变成可算的连续向量。
- **对照**：HPR 的 **emb lookup**；OSQ-VAE 的 semantic ID → 向量；物品/用户 token 嵌入。

### 3. Tokenization（含 BPE）

- **白话**：把文字切成模型认识的小块（token），再映射成整数 id。
- **BPE**：常见子词算法——高频相邻字节/字符对不断合并；生词可拆成已知碎片。
- **特殊符号**：BOS/EOS、chat template（system/user/assistant 角色标记）。
- **形状**：字符串 → `token_ids: [T]`（再扩 batch → `[B, T]`）。
- **对照**：OSQ-VAE 把物品压成 **semantic ID 序列**，类似「物品版 tokenization」。

### 4. 位置编码（positional encoding）

- **白话**：自注意力本身不感知顺序；必须注入「第几个位置 / 何时发生」。
- **常见形式**：绝对位置（sin/cos 或 learned）、相对位置、RoPE（旋转位置编码，现代 LLM 常见）。
- **形状**：与 `[B, T, D]` 相加，或在 Q/K 上旋转（RoPE）。
- **对照**：CCFormer **Subspace Relative Time and Position Encoding**（位置 + 时间）。

### 5. 激活函数（activation）

- **白话**：给线性变换加「弯曲」，否则叠再多层仍等价于一层线性。
- **常见**：
  - **GELU / ReLU**：FFN 中间非线性。
  - **sigmoid σ**：门控，输出约 0–1（「放多少过去」）。
  - **SwiGLU**：`Swish(xW) ⊙ (xV)` 一类门控 FFN，现代 LLM / CCFormer **SwiGLUFFN** 常用。
- **对照**：CCFormer SwiGLUFFN；OSQ-VAE ICA 的 **sigmoid gate**。

### 6. Softmax

- **白话**：把一组分数变成总和为 1 的概率（突出最大、压制很小）。
- **用处**：注意力权重；最后词表上的下一个 token 分布。
- **数值**：常与温度（temperature）一起用：`softmax(z / τ)`。

### 7. Attention（注意力）：Q、K、V

- **白话**：每个位置发「问题」Q，对照全序列的「标签」K，按相似度取「内容」V 的加权和。
- **核心**：`Attention(Q,K,V) = softmax(Q Kᵀ / √d_k) V`。
- **变体**：
  - **Self-attention**：Q/K/V 来自同一序列（标准 Transformer 解码器因果自注意）。
  - **Cross-attention**：Q 来自 A，K/V 来自 B（「A 去看 B」）。
  - **Dual / multi-stream**：多路互看（CCFormer Dual Cross Attention）。
- **多头（MHA）**：切成多组 QKV 并行，再拼回。
- **因果掩码（causal mask）**：聊天生成时，位置 t 不能看未来 token。
- **对照**：CCFormer Dual/Cross Attn；OSQ-VAE ICA 的 learnable Q × codes 的 cross-attn pooling。

### 8. FFN（前馈网络）

- **白话**：注意力混合「位置之间」信息后，FFN 在**每个位置各自**做非线性加工（通常两层线性 + 激活，或 SwiGLU）。
- **形状**：`[B, T, D] → [B, T, D]`（中间常扩到 `4D` 或 SwiGLU 的更大中间维）。
- **对照**：CCFormer SwiGLUFFN；Subspace Interaction 里的 per-channel FFN。

### 9. Residual + RMSNorm / LayerNorm

- **白话**：
  - **Residual（残差）**：输出 = 变换(x) + x，深层更好训、更好传梯度。
  - **LayerNorm / RMSNorm**：稳定各层数值尺度；RMSNorm 用均方根，少算均值，现代 LLM 常见。
- **常见块顺序（Pre-Norm）**：`x = x + Attn(Norm(x))`；`x = x + FFN(Norm(x))`。
- **对照**：CCFormer **Res & RMSNorm**；OSQ-VAE **Gate Residual Fusion**（门控版残差）。

### 10. 堆叠 Block → 整网

- **白话**：同一「Attn + FFN + Norm + Res」重复 N 次（如 32/80 层），表示能力随深度组合。
- **数据**：全程大致保持 `[B, T, D]`，最后一层隐藏态进输出头。

### 11. Logits → 词表分数

- **白话**：最后用线性层（常与 embedding 权重绑定）把每个位置的向量映到 **vocab_size** 维分数。
- **形状**：`[B, T, D] → [B, T, V]`；生成下一步通常只取**最后一个位置** `[B, V]`。

### 12. Sampling（采样）

把 logits 变成下一个 token id：

| 策略 | 含义 |
| --- | --- |
| **Greedy** | 永远选概率最大 |
| **Temperature** | 除以 τ 再 softmax；τ↑ 更随机，τ↓ 更贪心 |
| **Top-k** | 只保留分数最高的 k 个再采样 |
| **Top-p (nucleus)** | 保留累积概率达到 p 的最小集合再采样 |

**对照**：推荐里的 TopK candidates / beam；HPR 按分数留 TopB（目标是物品路径而非自然语言）。

### 13. 解码循环与 KV Cache

- **自回归**：每步生成 1 个 token，拼回输入，再跑模型，直到 EOS 或长度上限。
- **KV Cache**：过去位置的 K、V 可缓存，新步只算新 token 的 Q 与对新 K/V 的注意，避免每步全序列重算。
- **Prefill vs decode**：先一次性吃完整 prompt（prefill），再逐步 decode。

### 14. 训练 vs 推理（极短）

| | 训练 | 推理（本 Skill 主线） |
| --- | --- | --- |
| 目标 | 调权重，使下一词预测准 | 固定权重，生成文本 |
| 典型损失 | **交叉熵 CE**（下一 token） | 无损失，只 forward + sample |
| 对比学习 | **InfoNCE**（正样本靠近、负样本推远） | 一般不用 |

- **CE**：对正确 token id 的负对数似然。
- **InfoNCE**：OSQ-VAE HPR 训练用；双塔经 Linear + L2 后算 cosine，拉近正路径、推远 in-batch 负样本。
- **推理不回传梯度**；可用 KV cache、量化等加速。

---

## 主线流程图：Prompt → 文本（节点清单）

Agent 画图时至少包含这些节点（名称可中英双语）：

1. 用户文本 / Chat messages  
2. Chat template 拼接  
3. Tokenizer（BPE 等）→ token ids  
4. Embedding lookup  
5. 位置编码（RoPE/绝对/相对）  
6. 重复 N 次 Transformer block：  
   - RMSNorm/LayerNorm  
   - QKV 投影  
   - Self-Attn（+ mask）／可选 Cross-Attn  
   - Residual  
   - RMSNorm  
   - FFN / SwiGLU  
   - Residual  
7. 输出层 → logits `[..., V]`  
8. Softmax（含 temperature）  
9. 采样（greedy / top-k / top-p）  
10. 新 token → detokenize 追加到回复  
11. 若未结束：写入 KV cache，回到 block 前（decode 步）  
12. EOS / 停词 → 最终字符串  

---

## 与参考架构的积木对照

详细图见 `references/ccformer-architecture.jpg`、`references/osq-vae-generative-rec.jpg`。

| 积木 | LLM Chat | CCFormer | OSQ-VAE / HPR / ICA |
| --- | --- | --- | --- |
| Embedding / ID | token embedding | user/item/seq tokens | semantic IDs、emb lookup |
| 位置/时间 | RoPE / pos enc | Subspace relative time+pos | 序列位置隐含在 history |
| Attention | causal self-attn | Dual/Cross Attn（QKV） | ICA cross-attn pooling |
| FFN / 激活 | SwiGLU/GELU FFN | SwiGLUFFN、subspace FFN | MLP；sigmoid gate |
| Norm + Res | RMSNorm + residual | Res & RMSNorm | gate residual fusion；L2 |
| 压缩/编码 | （可选） | Conv1D compression | OSQ codebooks → IDs |
| 输出 | logits → sample token | multi-task heads | TopK / OR-Fusion |
| 训练信号 | CE next-token | 多任务监督 | InfoNCE（HPR） |

讲解时强调：**同一套线性代数与注意力积木**，换了输入对象（字 vs 行为序列/语义 ID）与输出目标（下一个字 vs 点击/推荐列表）。

---

## 参考文件

| 文件 | 用途 |
| --- | --- |
| `references/ccformer-architecture.jpg` | 推荐 Transformer：SwiGLU、dual/cross attn、subspace、conv、RMSNorm |
| `references/osq-vae-generative-rec.jpg` | 语义 ID、ICA、dual-decode、HPR、InfoNCE |
| `references/glossary.md` | 中英术语速查 |
| `references/mermaid-templates.md` | 可复用 Mermaid 模板 |

---

## 注意事项

- 主线始终是 **LLM 推理**；推荐图只做对照。
- 形状用教学近似即可（真实实现还有 GQA、并行、量化等，初学可一句带过）。
- 公式服从役于直觉：先「做什么」，再「符号」。
- 产出流程图时优先 **中文说明 + 英文术语保留**。
