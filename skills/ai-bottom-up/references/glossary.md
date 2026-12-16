# 术语速查 · AI Bottom-Up

| 中文 | English | 一句话 |
| --- | --- | --- |
| 张量 | tensor | 多维数字数组 |
| 矩阵乘法 | matmul | 线性变换的核心运算 |
| 嵌入 / 查表 | embedding / lookup | id → 向量 |
| 分词 | tokenization | 文本 → token ids（常含 BPE） |
| 字节对编码 | BPE | 高频合并的子词算法 |
| 位置编码 | positional encoding | 注入顺序 / 时间信息 |
| 旋转位置编码 | RoPE | 在 Q/K 上旋转注入相对位置 |
| 线性层 | Linear / Dense | `y = xW + b` |
| 激活 | activation | GELU / SwiGLU / sigmoid 等非线性 |
| Softmax | softmax | 分数 → 概率分布 |
| 自注意力 | self-attention | 同序列内 QKV |
| 交叉注意力 | cross-attention | Q 与 K/V 来自不同源 |
| 前馈网络 | FFN / MLP | 逐位置非线性变换 |
| 残差连接 | residual | `out = F(x) + x` |
| 层归一化 | LayerNorm | 按特征维标准化 |
| 均方根归一化 | RMSNorm | 用 RMS 的轻量归一化 |
| 对数几率 | logits | softmax 前的原始分数 |
| 贪心 / Top-k / Top-p | greedy / top-k / top-p | 采样策略 |
| 温度 | temperature | 控制分布尖锐程度 |
| 键值缓存 | KV cache | 推理时复用历史 K/V |
| 交叉熵 | cross-entropy (CE) | 下一 token 分类损失 |
| 对比损失 | InfoNCE | 拉近正样本、推远负样本 |
| 语义 ID | semantic ID | 物品离散码序列（生成式推荐） |
| 预填充 / 解码 | prefill / decode | 先吃 prompt，再逐步生成 |
