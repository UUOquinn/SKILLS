# 绘图细则：视觉层次、算子和张量

以下是可调整的默认值。先确定图中对象的关系，再选需要的元件。包内有两组可选的布局示例，每组的两个文件名指向相同内容：

| 别名 | 原名 | Layout |
| --- | --- | --- |
| `ref-ccformer-paper.jpg` | `ccformer-architecture.jpg` | A：左竖流水线 + 右 zoom |
| `ref-osq-vae-paper.jpg` | `osq-vae-generative-rec.jpg` | B：2×2；C：单块深挖可复用其 chrome |

---

## 色值与角色

先确定哪些对象会重复出现，再分配颜色。**同一对象跨面板保持同色**；不需要用完色表。

```text
# 主角色（CCFormer / 通用）
目标/物品 token     #C6E6C3   green
用户/交互 token     #B7D4F0   blue
序列/中性 token     #D0D4DA   grey
位置/时空/Block底   #F2C59B   tan / peach
压缩 / 粉红算子     #F0C0D0   red-pink
Attention 红虚线边  #E85D5D   attention stroke
子空间/中蓝块       #A8C4E8   mid-blue（Subspace Interaction）
QKV 小块            #E8EAED   light grey

# OSQ-VAE 扩展角色
Encoder/Decoder 面  #8EB4E0 → #9B8FD9  蓝到紫均可，同图内统一
MLP / Linear / 可学 #E8A0C0   pink-magenta
HPR / codebook / Loss脚注  #F0A66A → #E8C49A   orange-tan
双塔强调（path/ctx）#7CB89A   green
步骤编号文字        #4A7AB5   blue step headers

# 画布
背景                #FFFFFF
正文                #2B2B2B
面板描边            #B0B6BE   light grey
虚线框              #9AA0A8   dashed chrome
```

大面积的底色要比角色色更浅。举例：白色画布上的浅蓝 `#E2F0FD`、浅杏 `#FFF0E0`、薄荷 `#DFF3E8` 可用于窄标题带。深色留给文字和细描边，不给每段文字铺色。去掉颜色后，也应能通过形状、标签和位置分清角色。

### 分层

```text
面板框                    浅灰实线或虚线，只框住区域
角色色（模块）            绿 / 蓝 / 粉 / tan / 灰，粉彩底深字
强调                      红虚线或 kernel 色框，只用在放大区的关键处
注释                      #5C6B78 一类灰，字号小于正文
```

- 有独立图标题时，可从脚注的 3 倍起稿。论文已有图注或面板标题能说清主题时，不必再占一整行做大标题。数字是主角时，可用说明的 1.8 倍并独立对齐。
- 面板标题、模块名、短注、脚注分层。以宽约 1700 的 SVG 为例，可从 32 / 24 / 20 / 16 起稿，缩到实际阅读宽度再调。小字读不清时，先删冗词或重排，不要继续缩字。
- 模块名用深色，说明用次要色。用白底和留白区分对象，只给需要识别的算子或数据上色。避免“标题条 + 解释段 + 内嵌彩色卡”反复套层。
- 角色用色相区分，数量用条长、格数或数字。注意力热图若用明度编码权重，需说明深浅代表什么，掩码位置留白或另标。
- 有顺序的图：模块之间用箭头连接。不要加顶栏 `1 → 2 → 3`，也不要写 `第 n 步 → 第 n+1 步`。

---

## 圆角与描边

| 元件 | 圆角 | 描边 |
| --- | --- | --- |
| 算子块（Linear、MLP…） | 中圆角 ~6–10px（相对图宽） | 细深灰/黑 |
| Zoom / 2×2 面板外框 | 较大圆角 | 浅灰实线 **或** 灰虚线（CCFormer zoom 用虚线） |
| Attention 强调 | 中圆角 | **红色虚线**，比普通描边更醒目 |
| Loss / InfoNCE 脚注 | 小圆角 | 橙/tan 虚线 |
| Token 色带 / 格子单元 | 小圆角或直角格子 | 细黑格线 |

---

## 箭头样式

| 样式 | 外观 | 何时用 |
| --- | --- | --- |
| 主流程 | 细黑实线 + 实心三角箭头 | 主干数据流（下→上或左→右） |
| 侧向注入 | **宽、半透明蓝灰阴影箭头** | 旁路特征灌入 Attention（CCFormer 右→左） |
| 旁路 / rerank / Loss | 细虚线或点线箭头 | 训练损失、重排、非主前向 |
| 生成或迭代 | 外侧虚线回箭头 | 标明回到的输入和停止条件，如新 Token 接回 Embedding |
| 放大 | 两条浅点线，不加箭头 | 指出展开对象的范围，不表示数据流 |
| 多任务出边 | 细黑曲线箭头 | 顶到梯形任务头 |
| 放大区内态变 | 短黑实线或短虚线 | 格子 A → 格子 B |

禁止：发光箭头、3D 箭头、过粗纯色条当「装饰」。

---

## Hatch 含义

| 填充 | 含义 |
| --- | --- |
| **45° 斜线 hatch** | 压缩后序列 / 子空间混合后的表示（compressed / mixed） |
| 纯色无 hatch | 原始或未混合张量 |
| 多色竖条并排 | 分组后的 feature groups / 多 token 类型 |
| tan 色块竖叠 | codebook 条目 `c^1 … c^L` |

Hatch 不是装饰：有压缩或 mixing 步骤时才用，并与前后「未 hatch」格子对比。

---

## 张量网格语言

1. **形状标注**：在格子旁或括号标 `L_s × d`、`ℓ × d`（`ℓ < L_s`）、`m × b`。
2. **Kernel 叠层**（卷积 zoom）：在输入格子上画彩色矩形框表示 kernel size / stride（参考图用红/绿框）。
3. **子空间**：
   - Split → 多色小格组
   - Subspace Mixing → hatch 或色变
   - Subspace Revert → 拼回
4. **运算标签**（写在箭头旁或节点上）：`MatMul`、`Matrix Multiplication`、`Concat`、`Split`、`+`。
5. **注意力内部**：浅底、红虚线边和 **Q / K / V** 小方块。让 Q、K 对应权重矩阵，V 对应加权求和。先确认是否因果注意力，不能给双向注意力默认加三角掩码。
6. **候选**：竖向小圆角条 = TopK / TopB / Beam。
7. **双塔**：两列 Linear（或 MLP）→ L2 / cosine → 分数；塔可用绿强调。

---

## 面板与局部说明

- 大面板通常白底、细线圆角。并列阶段可加局部虚线分区；若形状与路径已能分组，不再加框。
- 同一面板内先找一个视觉中心，例如输入汇合处、内部计算或一条样本路径。读者不应靠逐个阅读等宽卡片来推断它们的关系。
- 复杂局部运算需要顺序提示时，可标小号 `1. Cross-Attention Pooling`。只有实际涉及训练目标时才附 Loss 公式。
- 允许自绘与样本有直接关系的对象，例如消息、文件、索引、工具返回值。前后复用轮廓，只改变发生变化的部分；不加无关的吉祥物或装饰图标。

---

## 字体与数学

- **正文字体**：英文可用 Helvetica / Arial；中文优先 `Yuanti SC`、`Hiragino Sans GB` 这类圆体或人文无衬线。中英文可分别选字形相近的字体，预留字体回退后的宽度。不要整图使用又粗又方的界面黑体。
- **用户指定字体**：用户明确要求楷体时，用 `Kaiti SC`、`楷体-简` 或 `STKaiti`。楷体同样要分层，不能全图一个字号。
- **字重**：标题和关键数字重于说明；注释最轻。不要标签、数字、注释全部加粗。
- **数学**：斜体变量 + 上下标，LaTeX 感：`W_1^{pos}`、`W_1^{time}`、`S^{t,p}`、`X_{orth}`、`W_{orth}^T`、`Φ_l^{ctx}`、`σ(·)`、`TopK_B`、`L_{HPR}^l`。
- **中文**：用户要求中文时，模块名仍用专业词，下面加一行中文短注。不要只用口语替换 `Prompt`、`Context`、`Tokenizer`、`Attention`。数学符号仍保持国际写法。
- **密度**：保留线头、脚标、回路和相邻对象之间的空隙。大片空白优先调整面板比例；不要靠拉高盒子、重复数字或补无关文字填空。

## 导出检查

1. 用同一个 `viewBox` 布置图形、文字和连线。将每块放进命名的 `<g>`，重复图形用 `<defs>` 与 `<use>`。箭头终点留出箭头尖所占的长度。
2. 渲染前等字体就绪。按画布宽高比导出 PNG，例如 `1716 × 902` 的图按 2 倍导出 `3432 × 1804`。不要用裁剪掩盖越界；边缘文字、箭头、虚线和图注必须完整。
3. 把成图缩到文档实际宽度，或与本次构图样例等宽对照。先比较轮廓、阅读路径、空白分布，再检查色彩和字重。只有边框与标题带相似时，应重画内部关系。
4. 原尺寸检查各面板，尤其是公式、上标、图例、密集小字。核对同一对象的标签和示例值，例如某次输入 48、其中缓存 36，不能把这次输入写作 84。改源后重新生成成图。

---

## 元件速查

1. Token 条：横向圆角条，内嵌多色块  
2. 算子块：圆角矩形 + 居中英文名  
3. Attention：浅底 + 红虚线边 + Q/K/V  
4. 张量网格：压缩前后并排；后侧可 hatch  
5. Codebook 叠：竖向 tan 方块列  
6. 梯形：Encoder / Decoder / 多任务头  
7. 小圆：`+`、Gate  
8. 候选列：TopK 竖条  
9. Loss 注：面板底虚线框  

---

## GenerateImage 提示词

```text
Academic ML paper architecture figure, white background, muted pastel modules
(green/blue/red-pink/tan/grey roles), rounded rectangles, soft humanist sans-serif labels, clear type hierarchy and role-color hierarchy, dense panels with little empty space,
LaTeX-like math (L_s×d, W^{pos}, σ(·)), tensor grids with optional 45-degree hatch
for compressed/mixed states, attention box with Q K V and red dashed border,
overview plus zoom panels with dashed or grey rounded chrome, thin black solid
arrows, wide shaded blue-grey side-injection arrows when needed, flat vector
technical diagram, high information density,
no 3D, no neon, no photo, no watermark, no teaching-card icons, no leaf/bulb clipart
```

仅在用户需要图像生成时使用，按实际版式和算子替换描述，删掉无关模块。不要默认附加固定样图。中文标签、公式和数字优先用可编辑矢量文字排版并校对。

---

## 反模式（再强调）

| 不要 | 要 |
| --- | --- |
| 教学卡片、叶子/灯泡图标、课件大圆角絮叨 | 论文技术图密度 |
| 紫霓虹 / 玻璃拟态 / 重阴影 | 粉彩平面块 |
| 放大区只是同名大方块 | 画出 QKV、格子、MatMul、kernel |
| 分支、回路和放大线无法区分 | 主干用实线，回流用虚线箭头，放大用无箭头点线 |
| 无故斜线装饰 | hatch 只表示 compressed/mixed |
| 面板大块闲置、全图粗黑体 | 重新分配画面；中文圆体或人文无衬线，字重分层 |
| 标题、数字、说明同号同色 | 四层字号；数字用角色深色，注释用灰 |
| 整图一种浅蓝，角色靠猜 | 粉彩角色色分开；模块用角色色填充 |
| 顶栏步骤条、深色编号栏、第 n 步箭头说明 | 模块之间用细箭头；放大区用虚线框 |
