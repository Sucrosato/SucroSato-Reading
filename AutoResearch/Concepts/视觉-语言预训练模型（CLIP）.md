---
type: concept
title: "视觉-语言预训练模型（CLIP）"
tags:
  - IQA
  - concept
  - CLIP-IQA
---

# 视觉-语言预训练模型（CLIP）

## 🔗 前置知识
- [[对比学习与自监督表征学习]] — 通过大规模图像-文本对比学习建立跨模态共享表征空间
- [[Vision Transformer（ViT）与自注意力机制]] — 主流采用 ViT 作为大规模跨模态视觉编码器

## 💡 节点含义与核心定义
**CLIP（Contrastive Language-Image Pre-training）** 在数亿图文对上对齐了视觉与自然语言表征空间；研究发现其不仅编码高层物体语义，还隐式蕴含了丰富的视觉外观、画质优劣与美学感知先验。

### 在 IQA 与偏好评估中的两大用法
1. **反义提示对零样本/微调感知（Antonym Prompt Pairing）**：利用 *"Good photo."* 与 *"Bad photo."* 构成反义文本锚点计算 Softmax 相对相似度，消除单提示词的语义内容偏置（CLIP-IQA），或结合场景、失真类型与质量等级构建联合文本模板（LIQE）。
2. **文生图对齐与人类偏好基座**：天然具备同时编码文本 Prompt 与生成图像的能力，成为 PickScore、HPSv2 等 AIGC 偏好度量的首选微调骨干。
