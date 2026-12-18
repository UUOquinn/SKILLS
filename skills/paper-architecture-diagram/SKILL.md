---
name: paper-architecture-diagram
description: >-
  Draws machine-learning / recommender / LLM paper-style architecture figures:
  overview + zoom panels, pastel block colors, tensor grids, QKV attention,
  codebook stacks, and LaTeX-like math labels. Use when the user asks for
  architecture diagrams, model figures, paper figures, zoom-in module panels,
  CCFormer / OSQ-VAE style drawings, or to reuse this skill’s reference look.
---

# 论文风架构图

把模型结构画成**论文图风格的架构图**。风格以本包参考图为准，以后同类需求一律延用本 skill。

输出是图（及可编辑源文件），不是原理讲解文。

## 参考图（风格标准）

画图前必须打开对照（两名等价，任取其一）：

| 文件 | Layout | 学什么 |
| --- | --- | --- |
| `references/ref-ccformer-paper.jpg`（=`ccformer-architecture.jpg`） | **A** | 左竖向总览 + 右放大；绿/蓝/灰/粉/tan 角色色；压缩斜线 hatch；QKV；红虚线 Attention；蓝阴影侧向注入箭头；kernel 叠色；子空间 split/revert |
| `references/ref-osq-vae-paper.jpg`（=`osq-vae-generative-rec.jpg`） | **B/C** | 2×2 圆角面板；编号步骤；虚线分区；codebook 竖叠；ICA/HPR zoom；双塔；InfoNCE 脚注；Trapezoid Encoder/Decoder |

色值、箭头、张量语法的完整 token 表 → [`references/style-guide.md`](references/style-guide.md)  
版式骨架与面板 chrome → [`references/layout-templates.md`](references/layout-templates.md)

## 使用步骤

1. 读本文件，并打开两张参考图。
2. 信息不全再问用户（已给出的不要重复问）：
   - 图标题 / 模型名
   - 主数据流：输入 → 模块 → 输出
   - 要放大的子模块（0～4 个）
   - 交付格式：`png` / `svg` / `html`
   - 标注语言：英文默认；用户要中文或双语时再加
3. 先用文字块或简版 Mermaid 确认数据流，用户点头后再精绘。
4. 选版式 A/B/C，严格按「视觉规范」+ style-guide 画；Mermaid 只能当草稿，不能当终稿。
5. 对照验收清单；交付终稿图 + 源文件。

```text
收集结构 → 选版式 → 定色 → 画总览 → 画放大 → 标公式/形状 → 导出 → 对照参考图自检
```

## 怎么画（工具）

| 优先级 | 方式 | 说明 |
| --- | --- | --- |
| 1 | HTML / CSS / SVG 排版后导出或截图 | 文字清晰、好改，优先用 |
| 2 | GenerateImage，并把本包两张参考图放进 `reference_image_paths` | 用户明确要生成位图时 |
| 3 | draw.io / Excalidraw / Figma | 用户指定工具时 |

GenerateImage 时 prompt 需写明：学术论文 ML 架构图、白底、粉彩模块、无衬线标签、张量格子、注意力内 QKV 与红虚线框、总览+放大面板、细黑实线箭头 + 必要时蓝阴影侧向箭头、平面矢量；不要 3D/霓虹/照片/水印/教学卡片插画。完整提示词见 style-guide。

## 版式（摘要）

### A · 左总览 + 右放大（CCFormer）

- 左 55%～65%：主流程**由下到上**；可用浅 tan 底标 `Block × L`
- 右 35%～45%：2～3 张**虚线圆角**放大卡；编号或点线对应总览即可
- 跨路注入用**宽蓝阴影箭头**，不要只画细线

### B · 2×2 面板（OSQ-VAE）

- 四块等权，**粗浅灰圆角**外框；块内可用虚线再分区
- 复杂流程用**蓝色编号步骤**（1. 2. 3.）
- 适合：预训练 + 主链路 + 两个 zoom（如 ICA / HPR）

### C · 单列深挖

- 一条主干 + 一块大放大区；适合只讲一个算子

细节骨架见 `layout-templates.md`。

## 视觉规范（核心 token）

完整色值与元件表见 `style-guide.md`。此处只钉住不可丢的规则：

### 颜色角色（粉彩；同义全程同色）

| 角色 | 色系 | 典型用途 |
| --- | --- | --- |
| 目标 / 物品 | **绿** | target item tokens、path/context 强调 |
| 用户 / 交互 / 主界面 | **蓝** | user tokens、Encoder 面、步骤号、主 Attention 面 |
| 压缩 / MLP / 可学层 | **红粉** | Conv compression、Linear/MLP、部分 Decoder |
| 位置 / 时空 / codebook / HPR | **tan/橙** | 位置编码、codebook 叠、HPR、Loss 脚注框 |
| 序列 / 中性 / 面板框 | **灰** | sequence tokens、QKV 小块、面板描边 |
| Attention 强调边 | **红虚线** | Dual / Cross Attention 外框 |

不要霓虹、厚重渐变、深色科技底。

### 视觉分层与色彩分层

同一张图里，读者要先看见结构，再看见数字，最后才读说明。层次靠字号、字重、颜色一起拉开，不能全图同一号、同一色。

| 层 | 放什么 | 怎么画 |
| --- | --- | --- |
| 1 结构 | 图标题、阶段名、面板标题 | 最大或次大字号，中等偏粗；深色底或角色色标题条 |
| 2 主角 | 关键数字、模块名、比例条上的数 | 明显大于说明文字；颜色跟随角色，不要和注释同色 |
| 3 说明 | 一句定义、步骤短注 | 常规字重，字号小于标题和数字 |
| 4 注释 | 脚注、单位、读图顺序 | 更小、更灰，不和主角抢 |

色彩分层：

- **结构色**只用于标题条、左侧阶段栏、外框，例如深蓝。结构色不拿来给每张内容卡上色。
- **角色色**只表示语义：绿、蓝、粉、tan、灰。同一语义全程同色，并在图上给一行色例，写清每种颜色代表什么。
- **强调色**只用于合计、公式、读图结论，例如浅琥珀条。一张图里强调色不超过一种。
- 内容卡用浅底 + 左侧色条或标题色，正文保持深灰。不要把整块内容涂成饱和色。
- 颜色不表示大小。大小仍用条长、格子数量或数字本身。
- 相邻角色的色相和明度都要能分开。整图洗成同一种浅蓝，算分层失败。

### 箭头

- **细黑实线 + 实心三角头**：主数据流
- **宽蓝灰阴影箭头**：侧向/跨路注入（CCFormer 右侧编码 → 左侧 Attention）
- **虚线箭头/虚线路径**：rerank、旁路、Loss、回流
- 顶层多任务：可曲黑箭头 → 梯形头（Click / Like / Share）

### Hatch 与张量

- **45° 斜线填充** = 已压缩 / 子空间混合后的序列（compressed / mixed）
- 张量格子标形状：`L_s × d`、`ℓ < L_s`、`m × b`
- 卷积放大：在格子上叠 **kernel / stride 色框**
- 显式标运算名：`MatMul`、`Concat`、`Split`、`Subspace Mixing` / `Revert`
- codebook：竖向色块叠（`c^1 … c^L`）

### 面板 chrome

- 放大区 / 2×2 外框：**圆角 + 虚线或浅灰实线**
- 块内分区：水平/垂直**虚线分隔**
- 步骤：小号蓝色 `1. …` `2. …`
- Loss / InfoNCE：底部**虚线脚注框**（常 tan/橙边）

### 文字

- 干净无衬线（非装饰衬线、非手写）。中文优先圆体或人文无衬线，如 `Yuanti SC`、`Hiragino Sans GB`；不要整图用又粗又方的界面黑体
- 用户明确要求楷体或其他书写字体时，按用户指定，例如 `Kaiti SC`、`楷体-简`。即使用楷体，也要按「视觉分层」拉开字号和字重
- 标题用中等字重，数字和模块名重于说明，正文用常规字重；不要所有字都加粗
- 模块名优先论文英文；**用户要求中文标签时可用中文或中英双语**
- 用户看不懂的面板名词，用一句短注说明它是什么，例如系统提示词、工具定义
- 数学用 LaTeX 风格：`W^{pos}`、`σ(·)`、`X_{orth}`、`TopK_B`、`L_{HPR}^l`
- 不要大段说明、表情、营销口号；非用户要求不要水印

### 留白

- 面板里的模块、格子、脚注要铺满可用高度；一块面板下半截空白算未完成
- 行距和块间距收紧，但标签不能互相压住
- 放大区用格子、短注和比例条填满，不要只放标题加一句说明

### 形状

- 圆角矩形：算子（Linear、MLP、HPR…）
- Attention 盒内必须有 **Q / K / V** 小方块
- 梯形：Encoder / Decoder 出入端、多任务头
- 小圆：`+`、Gate `σ(·)`、简单聚合
- 竖条列：TopK / Beam 候选

## 画前填空

```text
标题:
输入:
主干（按数据流）:
放大模块及内部步骤:
输出:
颜色含义:
版式: A / B / C
交付格式:
标注语言: en | zh | bilingual
```

## 验收清单

- [ ] 版式是 A/B/C（或明确组合）
- [ ] 主数据流箭头完整；侧向注入用了阴影箭头（若结构需要）
- [ ] 同类同色；Attention 有红虚线（或同等强调）+ QKV
- [ ] 视觉分层清楚：标题、数字、说明、注释的字号和字重能分开
- [ ] 色彩分层清楚：结构色、角色色、强调色各管一层；图上有色例；相邻角色不只靠深浅区分
- [ ] 涉及序列/矩阵时，至少有一处格子、codebook 叠或候选列
- [ ] 压缩/混合态用了 hatch（若适用）
- [ ] 放大区能看出内部运算（MatMul/Concat/kernel…），不是换皮同名方块
- [ ] 公式/形状与模块对应；中文字体不板正，标题与正文有字重差别
- [ ] 各面板内容铺满，没有大块空区
- [ ] 导出够清（长边建议 ≥ 2000px，或 SVG）
- [ ] 与参考图并排看，风格同一路——**不是教学卡片风**

## 交付

1. 终稿图路径（png / svg）
2. 可编辑源（若用了 html / svg）
3. 一句说明：版式、放大了哪些模块

用户再说「还是这个风格，画某某模型」→ 直接走本 skill，继续用同目录参考图，不要换视觉体系。

## 不要做（反模式）

- PPT 剪贴画、立体按钮、紫霓虹科技风、厚重阴影
- 用纯 Mermaid 当终稿架构图
- 总览和放大两套完全不同的画风；无视参考图另起配色
- **教学卡片粉彩絮叨**：叶子/灯泡图标、过度圆润「课件」美学、大段白话讲解框——除非用户明确要求教学/lesson 图
- 省略 QKV、省略张量形状、用纯色大方块假装「放大」
- 面板下半截留白，或整图使用又粗又方的黑体
- 标题、数字、说明同一字号同一颜色；整图洗成同一种浅蓝，角色分不出来
