---
type: paper
title: "MANIQA: Multi-dimension Attention Network for No-Reference Image Quality Assessment"
year: 2022
venue: "CVPRW (NTIRE 2022 Perceptual IQA Challenge Track 2 Winner)"
category: "Transformer 与多维注意力 (ViT & Attention IQA)"
tags:
  - IQA
  - paper
  - NR-IQA
  - ViT-IQA
---

# MANIQA (2022)

> **论文标题**：*MANIQA: Multi-dimension Attention Network for No-Reference Image Quality Assessment*  
> **作者**：Sidi Yang, Tianhe Wu, Shuwei Shi, Shanshan Lao, Yuan Gong, Mingdeng Cao, Jiahao Wang, Yujiu Yang  
> **发表会议/期刊**：CVPRW (NTIRE 2022 Perceptual IQA Challenge Track 2 Winner)  
> **所属脉络阶段**：Transformer 与多维注意力 (ViT & Attention IQA)

## 🔗 前置知识
- [[无参考图像质量评估（NR-IQA）]] — 专门攻克 GAN 超分与感知图像复原伪影无参考评估难题（NTIRE 2022 冠军方案）
- [[Vision Transformer（ViT）与自注意力机制]] — 提取 ViT 多层特征后串联转置通道注意力（TAB）与移位窗口空间注意力（SSTB）
- [[PIPAL (2020)]] — 针对 PIPAL 数据集中 GAN 生成局部虚假纹理对通道与空间交互高度敏感的特性定制
- [[WaDIQaM (2018)]] — 输出端延续局部评分分支与权重注意力分支的双分支加权汇聚机制

## 📎 原论文与代码链接
- **原论文 PDF（本地）**：[2022_Yang_MANIQA.pdf](file:///E:/work/Papers/2022_Yang_MANIQA.pdf)
- **在线原文链接**：[MANIQA: Multi-dimension Attention Network for No-Reference Image Quality Assessment](https://arxiv.org/abs/2204.08958)
- **GitHub 代码仓库**：[https://github.com/IIGROUP/MANIQA](https://github.com/IIGROUP/MANIQA)

## 📖 论文核心内容简述
GAN 复原图像常在局部区域产生微妙而违和的伪纹理，传统单维空间注意力难以捕获通道间的特征失调。**MANIQA** 在 ViT 骨干提取多阶段特征后，设计了 **转置注意力模块（Transposed Attention Block, TAB，沿通道维度执行自注意力）** 与 **尺度 Swin Transformer 模块（SSTB，沿空间维度建模局部-全局上下文）** 交替增强的双维交互架构，配合双分支加权打分，夺得 CVPR NTIRE 2022 NR-IQA 赛道冠军并成为常用强基线。
