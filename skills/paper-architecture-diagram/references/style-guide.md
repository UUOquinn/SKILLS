# 风格速查（从两张参考图提取的 token）

对照文件（内容相同，双名）：

| 别名 | 原名 | Layout |
| --- | --- | --- |
| `ref-ccformer-paper.jpg` | `ccformer-architecture.jpg` | A：左竖流水线 + 右 zoom |
| `ref-osq-vae-paper.jpg` | `osq-vae-generative-rec.jpg` | B：2×2；C：单块深挖可复用其 chrome |

---

## 色值与角色

可微调色相，**角色不可串**：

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

规则：同一语义全程同色；不要霓虹、不要深色底、不要厚重渐变填充。

### 分层

```text
面板框                    浅灰实线或虚线，只框住区域
角色色（模块）            绿 / 蓝 / 粉 / tan / 灰，粉彩底深字
强调                      红虚线或 kernel 色框，只用在放大区的关键处
注释                      #5C6B78 一类灰，字号小于正文
```

- 图标题至少是脚注的 3 倍。关键数字至少是说明的 1.8 倍，并单独成行或单独一列。
- 面板标题和模块名明显大于说明。相邻两层字号差至少 4px，标题和模块名相对说明差至少 8px。
- 模块名用深色，说明用灰。不要靠深色标题条或编号栏分层。
- 模块本身用粉彩角色色填充，细深灰描边。不要改成白卡片加左侧色条。
- 颜色表示角色，不表示数量。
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
5. **注意力内部**：浅底盒 + 红虚线边 + 并排 **Q / K / V** 小方块（可灰底）。
6. **候选**：竖向小圆角条 = TopK / TopB / Beam。
7. **双塔**：两列 Linear（或 MLP）→ L2 / cosine → 分数；塔可用绿强调。

---

## 面板 chrome（OSQ 味）

- 大面板：浅灰描边、明显圆角、白底。
- 块内：虚线横切/纵切分区（如预训练主链 vs Item semantic ID）。
- 步骤标题：`1. Cross-Attention Pooling` 这类，**蓝色小号无衬线**。
- 脚注：底部虚线框写 `Training: InfoNCE Loss (L_HPR^l) with In-batch Negatives`。

---

## 字体与数学

- **正文字体**：干净无衬线。英文可用 Helvetica / Arial；中文优先 `Yuanti SC`、`Hiragino Sans GB` 这类圆体或人文无衬线。不要手写、不要装饰衬线标题墙，也不要整图使用又粗又方的界面黑体。
- **用户指定字体**：用户明确要求楷体时，用 `Kaiti SC`、`楷体-简` 或 `STKaiti`。楷体同样要分层，不能全图一个字号。
- **字重**：标题和关键数字重于说明；注释最轻。不要标签、数字、注释全部加粗。
- **数学**：斜体变量 + 上下标，LaTeX 感：`W_1^{pos}`、`W_1^{time}`、`S^{t,p}`、`X_{orth}`、`W_{orth}^T`、`Φ_l^{ctx}`、`σ(·)`、`TopK_B`、`L_{HPR}^l`。
- **中文**：用户要求中文时，模块名仍用专业词，下面加一行中文短注。不要只用口语替换 `Prompt`、`Context`、`Tokenizer`、`Attention`。数学符号仍保持国际写法。
- 密度：信息密、标签短；禁止大段段落说明。面板要铺满，下半截空白需要补格子、比例条或短注。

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

把本目录两张 jpg（`ref-ccformer-paper.jpg`、`ref-osq-vae-paper.jpg`）放进 `reference_image_paths`。

---

## 反模式（再强调）

| 不要 | 要 |
| --- | --- |
| 教学卡片、叶子/灯泡图标、课件大圆角絮叨 | 论文技术图密度 |
| 紫霓虹 / 玻璃拟态 / 重阴影 | 粉彩平面块 |
| 放大区只是同名大方块 | 画出 QKV、格子、MatMul、kernel |
| 主旁路都用同一种细黑线 | 侧向注入用阴影宽箭头 |
| 无故斜线装饰 | hatch 只表示 compressed/mixed |
| 面板大块留白、全图粗黑体 | 内容铺满；中文圆体或人文无衬线，字重分层 |
| 标题、数字、说明同号同色 | 四层字号；数字用角色深色，注释用灰 |
| 整图一种浅蓝，角色靠猜 | 粉彩角色色分开；模块用角色色填充 |
| 顶栏步骤条、深色编号栏、第 n 步箭头说明 | 模块之间用细箭头；放大区用虚线框 |
