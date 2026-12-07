---
type: paper
title: "Exploring CLIP for Assessing the Look and Feel of Images"
year: 2023
venue: "AAAI 2023"
category: "CLIP 视觉-语言对齐 (Vision-Language Alignment IQA)"
tags:
  - IQA
  - paper
  - NR-IQA
  - CLIP-IQA
  - IAA
  - milestone
---

# CLIP-IQA (2023)

> **论文标题**：*Exploring CLIP for Assessing the Look and Feel of Images*  
> **作者**：Jianyi Wang, Kelvin C.K. Chan, Chen Change Loy  
> **发表会议/期刊**：AAAI 2023  
> **所属脉络阶段**：CLIP 视觉-语言对齐 (Vision-Language Alignment IQA)

## 🔗 前置知识
- [[视觉-语言预训练模型（CLIP）]] — 首次系统验证冻结 CLIP 视觉-语言空间无需任何微调即蕴含丰富的画质与美学感知先验
- [[无参考图像质量评估（NR-IQA）]] — 引入反义词成对提示（Antonym Prompt Pairing）消除图文匹配中的物体语义干扰
- [[图像美学质量评估（IAA）]] — 支持通过替换反义形容词对评估亮度、色彩、锐度及抽象艺术情绪等多维属性

## 📎 原论文与代码链接
- **原论文 PDF（本地）**：[2023_Wang_CLIP-IQA.pdf](file:///E:/work/Papers/2023_Wang_CLIP-IQA.pdf)
- **在线原文链接**：[Exploring CLIP for Assessing the Look and Feel of Images](https://arxiv.org/abs/2207.12396)
- **GitHub 代码仓库**：[https://github.com/IceClear/CLIP-IQA](https://github.com/IceClear/CLIP-IQA)

## 📖 论文核心内容简述
如果只拿图像和单句 `'Good photo.'` 计算 CLIP 余弦相似度，高分往往由语义显著性而非画质决定。**CLIP-IQA** 提出极简而深刻的 **反义提示对策略（Antonym Prompt Pairing）**（如 `['Good photo.', 'Bad photo.']`、`['Sharp photo.', 'Blurry photo.']`），同时移除 ViT 最后一层空间位置编码以适应任意分辨率，将正负文本提示特征与图像特征的余弦相似度做 Softmax 归一化直接作为零样本质量分数；进一步结合 CoOp 可学习软提示微调（**CLIP-IQA+**）更大幅刷新记录，正式拉开视觉-语言大模型进入 IQA 领域的序幕。
