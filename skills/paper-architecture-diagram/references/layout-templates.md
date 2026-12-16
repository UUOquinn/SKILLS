# 版式骨架（画前进填）

## A · 左总览 + 右放大

```text
┌─────────────────────────┬──────────────────────┐
│  outputs / task heads   │  Zoom 1: module name │
│  ──── output bar ────   │  (grids / steps)     │
│  Output / Pooling       ├──────────────────────┤
│  Res & Norm             │  Zoom 2: …           │
│  [Attn] [Attn]          ├──────────────────────┤
│  FFN / encoders         │  Zoom 3: …           │
│  inputs (colored)       │                      │
└─────────────────────────┴──────────────────────┘
```

## B · 2×2

```text
┌──────────────────┬──────────────────┐
│ Panel 1 title    │ Panel 2 title    │
│ (pretrained /    │ (encode+decode)  │
│  side module)    │                  │
├──────────────────┼──────────────────┤
│ Panel 3 zoom     │ Panel 4 zoom     │
│ (attn / ICA)     │ (score / HPR)    │
└──────────────────┴──────────────────┘
```

## 开工前填空

```text
版式: A / B / C
模型名:
输入:
主干(有序):
放大模块:
输出:
色义映射:
交付: png | svg | html
```
