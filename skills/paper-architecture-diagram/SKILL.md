---
name: paper-architecture-diagram
description: >-
  按学术论文风格绘制机器学习/推荐/大模型架构图（总览+模块放大、配色分流、张量格子、QKV、公式标注）。
  Use when the user asks to 画架构图、做模型图、paper figure、architecture diagram、
  模块放大图、对照 CCFormer/OSQ-VAE 风格出图，或要复用本仓参考图风格做新图。
---

# Paper Architecture Diagram · 论文风架构图

可复用的**做图 Skill**：按参考图（CCFormer / OSQ-VAE）同一套视觉语言，把模型结构画成可发表级架构图。  
**不是**讲课/从零学 AI 的 skill；输出是图（及制图源文件），不是教学文。

参考样例（风格真理来源，复制到交付物旁对照）：

- `references/ccformer-architecture.jpg` — 左总览 + 右三块放大；token 色带；注意力红虚线框；Conv/子空间格子
- `references/osq-vae-generative-rec.jpg` — 2×2 面板；Encoder/Decoder 紫块；双塔橙绿；公式下标；候选列表

---

## 如何使用本 Skill（给 Agent · 以后每次延用）

1. **先读本文件 + 打开两张参考图**，锁定版式与配色，再动手。
2. **向用户收集**（缺什么问什么，不问已给的）：
   - 图标题 / 模型名
   - 主数据流（输入 → 关键模块 → 输出）
   - 需要「放大」的子模块（0–4 个）
   - 交付格式：`png` / `svg` / `html`（可截图）/ 多面板拼图
   - 是否必须中英双语标注
3. **先出结构草图**（文字块或简版 Mermaid）给用户确认流向，再精绘。
4. **按下方「版式配方」排版**，严格套「视觉语言」；禁止改成扁平营销插画或纯 Mermaid 顶替终稿（Mermaid 仅可作草稿）。
5. **终稿检查清单**全部勾完再交付；源文件与导出图一并留下。

### 推荐工作流

```text
收集结构 → 选版式(A/B/C) → 色板分流 → 画总览 → 画放大面板 →
标注公式/形状 → 导出高清图 → 对照参考图做差异自检
```

### 推荐制图手段（按环境选）

| 优先级 | 手段 | 适用 |
| --- | --- | --- |
| 1 | **HTML/CSS/SVG** 单页矢量排版后截图/打印 PDF | 文字清晰、可改、对齐准（首选） |
| 2 | **GenerateImage** + `reference_image_paths` 指向本 skill 参考图 | 用户明确要「生成图片」、需要光栅质感时 |
| 3 | draw.io / Excalidraw / Figma 导出 | 用户指定工具时 |
| — | 纯 Mermaid | **仅草稿**，不作终稿 |

用 GenerateImage 时：把两张参考图路径传入 `reference_image_paths`，prompt 写清「academic ML paper architecture figure, same visual language as references, clean sans-serif labels, pastel blocks, tensor grids, no photorealism, no 3D glossy UI」。

---

## 版式配方（三选一，可组合）

### A. 左总览 + 右放大（CCFormer 型）

- **左 55–65%**：自下而上或自下经 Block 到顶的主流程；可用浅色大底标注 `Block × L`。
- **右 35–45%**：2–3 个独立圆角卡片，每卡一个子模块内部机制。
- 主流程与放大卡之间用短标签或编号（①②③）对应，不必强行画满连线。

### B. 2×2 面板（OSQ-VAE 型）

- 四块等权面板，每块有自己的小标题（如 `ICA Block`、`HPR Block`）。
- 面板内再分「步骤 1/2/3」或虚线分区。
- 适合：预训练模块 + 推理链路 + 两个关键子结构。

### C. 单列深挖

- 仅一条主干 + 1 个超大放大区；适合讲解单个算子。

---

## 视觉语言（必须遵守）

### 配色分流（柔和粉彩，忌霓虹/厚重渐变）

| 角色 | 建议色感 | 例子 |
| --- | --- | --- |
| 目标/物品 token | 浅绿 | target item tokens |
| 用户 token / 交互 | 浅蓝 | user tokens、cross path |
| 序列 / 中性张量 | 灰或浅灰条纹 | sequence tokens |
| 编码 / 位置时间 | 浅橙 | position/time encoding |
| 压缩 / 特殊变换 | 浅粉 | Conv compression |
| Attention 强调 | **红虚线边框** | Dual/Cross Attention |
| Encoder/Decoder 骨干 | 紫/蓝紫圆角块 | OSQ Encoder/Decoder |
| 打分 / rerank | 橙 | HPR scoring |
| 双塔之一 | 绿 | Path/Context tower |

同一语义全程同色；不要每层随机换色。

### 形状与元件

- **圆角矩形**：算子名（SwiGLUFFN、Linear、MLP、Encoder…）
- **张量格子**：`L×d` 网格；压缩前后并排；可用斜线填充区分「变换后」
- **Q / K / V 小方块**：注意力内部必画，勿只写文字 “attention”
- **梯形 / 宽条**：多任务头或最终输出条（如 Click / Like / Share）
- **竖条列表**：TopK / Beam candidates
- **粗箭头**：主数据流；**跨路粗浅色箭头**：序列→用户/物品的信息注入
- **虚线框**：逻辑子边界（Gate、Loss 注释、rerank 回路）

### 文字与公式

- 无衬线字体；模块名可读英文（与论文一致），必要时中文小注
- 保留关键符号：`W^{pos}`、`σ(·)`、`L2 Norm`、`InfoNCE`、形状 `L_s×d → l×d`
- 小字注释可放面板底（如 “with In-batch Negatives”）
- **禁止**：大段段落、表情、营销 slogan、水印广告（除非用户要求）

### 密度

- 信息密度高、白底、细线、对齐到隐形网格
- 放大面板要看得见「内部运算」，不能只是换皮的同名方块

---

## 内容结构检查（画之前填空）

对用户模型先写清再画：

```text
[标题]
输入: …
主干模块（按数据流）:
  1. …
  2. …
输出: …
需放大的子模块:
  - 名称: 内部步骤 …
颜色语义: …
```

---

## 终稿检查清单

- [ ] 版式是 A/B/C 之一（或明确的组合），不是随意散落的框
- [ ] 主数据流箭头不断、方向一致
- [ ] 同类对象同色；Attention 有红虚线或等价强调
- [ ] 至少一处张量/格子或候选列表（若模型涉及序列/矩阵）
- [ ] 放大面板展示内部机制，而非重复总览方块名
- [ ] 公式/形状标注与模块对应，无错拼
- [ ] 导出分辨率足够（长边建议 ≥ 2000px 或矢量 SVG）
- [ ] 与 `references/*.jpg` 并排对比：一眼能看出「同一家族」

---

## 输出约定

交付时给出：

1. **最终图**路径（png/svg）
2. **可编辑源**（html/svg）若用 HTML 方案
3. 一两句说明：用了版式 A/B/C、放大了哪些模块

用户说「再画一张 XX 模型、还是这个风格」→ **直接本 Skill 全流程**，继续引用同目录参考图，不要另起一套视觉语言。

---

## 反例（不要做）

- 做成 PPT 剪贴画风、立体拟物按钮、紫霓虹科技风
- 只有 Mermaid flowchart 当最终架构图
- 总览与放大风格割裂（放大区变成另一套 UI）
- 忽略参考图自行「美化」配色
