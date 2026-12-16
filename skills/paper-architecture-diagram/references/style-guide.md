# 风格速查

## 参考图

| 文件 | 版式 | 要点 |
| --- | --- | --- |
| `ccformer-architecture.jpg` | 左总览 + 右三放大 | token 色带、Block×L 底、红虚线 Attention、Conv 滑窗、子空间斜线格子 |
| `osq-vae-generative-rec.jpg` | 2×2 | 紫 Encoder/Decoder、双通道 decode、TopK 竖条、双塔 Linear+L2、公式与 Loss 脚注 |

## 色值（可微调，角色不变）

```text
目标/物品     #C6E6C3
用户/交互     #B7D4F0
序列/中性     #D0D4DA
编码/时空     #F2C59B
压缩          #F0C0D0
Attention边   #E85D5D
Encoder/Decoder #9B8FD9
打分/rerank   #F0A66A
双塔强调      #7CB89A
背景          #FFFFFF
文字          #2B2B2B
```

## 元件

1. Token 条：横向圆角条，内嵌色块表示多个 token  
2. 算子块：圆角矩形 + 居中英文名  
3. Attention：浅底 + 红虚线边 + 内嵌 Q/K/V  
4. 张量网格：压缩前后两格并用箭头连接  
5. 候选列：多个竖向小圆角矩形表示 TopK  
6. Loss 注：面板底部小虚线框  

## GenerateImage 提示词（可直接用）

```text
学术论文机器学习架构图，白底，粉彩模块，圆角矩形，无衬线标签，
张量用彩色格子表示，注意力框内有 Q K V 小方块和红色虚线边框，
总览加放大面板，细黑箭头，信息密度高，平面矢量技术图，
不要立体、不要霓虹、不要照片、不要水印
```

同时把本目录两张 jpg 放进 `reference_image_paths`。
