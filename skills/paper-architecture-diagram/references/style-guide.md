# 风格速查 · 对照参考图

## 参考文件

| 文件 | 版式 | 可偷师的点 |
| --- | --- | --- |
| `ccformer-architecture.jpg` | 左总览 + 右三放大 | token 色带、Block×L 底、红虚线 Attention、Conv kernel 动画感、子空间斜线格子 |
| `osq-vae-generative-rec.jpg` | 2×2 面板 | 紫 Encoder/Decoder、双通道 decode、竖条 TopK、双塔 Linear+L2、公式与 Loss 脚注 |

## 色板（近似，可微调但保持角色）

```text
target / item     #C6E6C3  浅绿
user / interact  #B7D4F0  浅蓝
sequence / neutral #D0D4DA 灰
encode / time-pos #F2C59B  浅橙
compress          #F0C0D0  浅粉
attention stroke  #E85D5D  红虚线
backbone enc/dec  #9B8FD9  紫
rerank / score    #F0A66A  橙
tower accent      #7CB89A  绿
background        #FFFFFF  白
ink               #2B2B2B  近黑文字
```

## 元件速记

1. **Token 条**：横向圆角条，内嵌小色块表示多 token。
2. **算子胶囊**：圆角矩形 + 居中英文名。
3. **Attention 盒**：浅底 + 红虚线边 + 内嵌 Q/K/V 方块。
4. **张量网格**：矩形网格，压缩用更矮/更窄的第二网格 + 箭头。
5. **候选列**：多个竖向小圆角矩形叠成 TopK。
6. **Loss 注**：小虚线框挂在面板底部。

## Prompt 片段（GenerateImage）

```text
Academic machine-learning paper architecture figure, white background,
pastel color-coded modules, rounded rectangles, clean sans-serif labels,
tensor as colored grids, Q K V small boxes inside attention with red dashed border,
overview plus zoomed inset panels, thin black arrows, high information density,
flat vector technical diagram, no 3D, no neon, no photo, no watermark
```

务必同时传入本目录两张 jpg 作为 `reference_image_paths`。
