---
type: paper
title: "ARNIQA: Learning Distortion Manifold for Image Quality Assessment"
year: 2024
venue: "WACV 2024 (Oral)"
category: "自监督与失真流形学习 (Self-Supervised NR-IQA)"
tags:
  - IQA
  - paper
  - NR-IQA
  - Self-Supervised
---

# ARNIQA (2024)

> **论文标题**：*ARNIQA: Learning Distortion Manifold for Image Quality Assessment*  
> **作者**：Lorenzo Agnolucci, Leonardo Galteri, Marco Bertini, Alberto Del Bimbo  
> **发表会议/期刊**：WACV 2024 (Oral)  
> **所属脉络阶段**：自监督与失真流形学习 (Self-Supervised NR-IQA)

## 🔗 前置知识
- [[对比学习与自监督表征学习]] — 通过跨图像随机组合退化序列对齐，显式建模与语义内容无关的连续‘图像失真流形’
- [[CONTRIQUE (2022)]] — 摒弃将失真离散化为有限个孤立伪类别的做法，改用连续参数化复合退化管线
- [[Re-IQA (2023)]] — 仅凭单个编码器（结合全图与半尺度双特征拼接）即大幅超越双编码器 Re-IQA

## 📎 原论文与代码链接
- **原论文 PDF（本地）**：[2024_Agnolucci_ARNIQA.pdf](file:///E:/work/Papers/2024_Agnolucci_ARNIQA.pdf)
- **在线原文链接**：[ARNIQA: Learning Distortion Manifold for Image Quality Assessment](https://arxiv.org/abs/2310.14918)
- **GitHub 代码仓库**：[https://github.com/miccunifi/ARNIQA](https://github.com/miccunifi/ARNIQA)

## 📖 论文核心内容简述
CONTRIQUE 将失真硬切成有限离散类别，忽略了失真强度连续过渡及多种失真叠加的真实情况。**ARNIQA** 提出直接学习连续的 **图像失真流形（Image Distortion Manifold）**：每次随机抽取两张 **内容完全不同** 的高清图像，对它们施加 **完全相同参数序列的随机复合退化** 构造正样本对，采用 SimCLR 目标迫使编码器彻底剥离物体语义、仅保留退化流形坐标；配合原尺寸与半尺寸特征拼接及线性探针，成为 TorchMetrics 与 PyIQA 官方内置的旗舰自监督指标。
