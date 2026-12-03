---
type: paper
title: "MUSIQ: Multi-scale Image Quality Transformer"
year: 2021
venue: "ICCV 2021"
category: "Transformer 与多维注意力 (ViT & Attention IQA)"
tags:
  - IQA
  - paper
  - NR-IQA
  - ViT-IQA
  - milestone
---

# MUSIQ (2021)

> **论文标题**：*MUSIQ: Multi-scale Image Quality Transformer*  
> **作者**：Junjie Ke, Qifei Wang, Yilin Wang, Peyman Milanfar, Feng Yang  
> **发表会议/期刊**：ICCV 2021  
> **所属脉络阶段**：Transformer 与多维注意力 (ViT & Attention IQA)

## 🔗 前置知识
- [[无参考图像质量评估（NR-IQA）]] — 解决真实场景不同长宽比与高分辨率图像无法无损送入固定尺寸网络的痛点
- [[Vision Transformer（ViT）与自注意力机制]] — 设计支持变长 Patch 序列、哈希二维空间位置编码与尺度编码的多尺度 Transformer
- [[PaQ-2-PiQ (2020)]] — 在百万级局部与整图真实失真基准上验证原生分辨率输入的关键增益

## 📎 原论文与代码链接
- **原论文 PDF（本地）**：[2021_Ke_MUSIQ.pdf](file:///E:/work/Papers/2021_Ke_MUSIQ.pdf)
- **在线原文链接**：[MUSIQ: Multi-scale Image Quality Transformer](https://arxiv.org/abs/2108.05997)
- **GitHub 代码仓库**：[https://github.com/google-research/google-research/tree/master/musiq](https://github.com/google-research/google-research/tree/master/musiq)

## 📖 论文核心内容简述
传统 CNN 和标准 ViT 都要求把输入图像强制裁剪或缩放成固定的 $224\times 224$ 正方形，但这会严重破坏构图长宽比并抹除原始像素尺度的高频噪声与锐度细节。Google Research 提出的 **MUSIQ** 摒弃固定尺寸缩放，同时输入 **原生全分辨率图像** 与 **保持长宽比（ARP）的多个下采样尺度图像**，切分为变长 Patch 序列，设计基于网格查找的 **Hash-based 2D 空间位置编码** 与 **尺度嵌入（Scale Embedding）** 送入共享 Transformer 编码器，成为首个原生支持任意分辨率与长宽比输入的代表性 Transformer NR-IQA 模型。
