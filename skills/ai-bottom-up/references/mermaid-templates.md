# Mermaid 模板 · Prompt → 输出

Agent 可直接改编下列模板；节点名保持中英双语以便对照术语。

## A. 总览

```mermaid
flowchart TD
  A[用户 Prompt / Chat Messages] --> B[Chat Template 拼接]
  B --> C[Tokenizer BPE → token ids]
  C --> D[Embedding Lookup]
  D --> E[位置编码 RoPE/Pos]
  E --> F[N × Transformer Block]
  F --> G[输出层 → Logits]
  G --> H[Softmax + Temperature]
  H --> I[采样 Greedy/Top-k/Top-p]
  I --> J[Detokenize 追加文本]
  J --> K{EOS 或达到长度?}
  K -->|否| L[更新 KV Cache]
  L --> F
  K -->|是| M[最终回复文本]
```

## B. 单个 Transformer Block

```mermaid
flowchart TD
  X[输入隐状态 x · BxTxD] --> N1[RMSNorm/LayerNorm]
  N1 --> QKV[线性投影 → Q K V]
  QKV --> ATT[Scaled Dot-Product Attention + Mask]
  ATT --> O1[输出投影]
  O1 --> R1[Residual: + x]
  R1 --> N2[RMSNorm/LayerNorm]
  N2 --> FFN[FFN / SwiGLU]
  FFN --> R2[Residual]
  R2 --> Y[输出隐状态 · BxTxD]
```

## C. 采样放大

```mermaid
flowchart LR
  L[Logits · V 维] --> T[除以 Temperature]
  T --> F[可选 Top-k / Top-p 截断]
  F --> S[Softmax → 概率]
  S --> P[多项式采样或 Argmax]
  P --> ID[下一个 token id]
```

## D. Prefill vs Decode + KV Cache

```mermaid
flowchart TD
  P[Prompt tokens] --> PF[Prefill: 一次前向整段]
  PF --> KV[写入全部位置的 K V 到 Cache]
  KV --> D1[Decode 步: 只输入新 token]
  D1 --> ATT[Q_new × Cache_K / Cache_V]
  ATT --> S[采样新 token]
  S --> AP[追加 token 并扩展 Cache]
  AP --> D1
```
