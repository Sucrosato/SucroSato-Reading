---
type: paper
title: "Image Quality Assessment: Unifying Structure and Texture Similarity"
year: 2020
venue: "IEEE Transactions on Pattern Analysis and Machine Intelligence (TPAMI) 2022 (arXiv 2020)"
category: "深度全参考与感知距离 (Deep FR-IQA)"
tags:
  - IQA
  - paper
  - FR-IQA
  - Deep-Learning
  - milestone
---

# DISTS (2020)

> **论文标题**：*Image Quality Assessment: Unifying Structure and Texture Similarity*  
> **作者**：Keyan Ding, Kede Ma, Shiqi Wang, Eero P. Simoncelli  
> **发表会议/期刊**：IEEE Transactions on Pattern Analysis and Machine Intelligence (TPAMI) 2022 (arXiv 2020)  
> **所属脉络阶段**：深度全参考与感知距离 (Deep FR-IQA)

## 🔗 前置知识
- [[全参考图像质量评估（FR-IQA）]] — 兼顾纹理重采样容忍度与结构敏感性的新一代可微全参考度量
- [[SSIM (2004)]] — 将经典的 SSIM 均值与空间协方差结构相似性公式推广到多尺度深度特征图上
- [[LPIPS (2018)]] — 解决 LPIPS 逐像素对齐相减对同质纹理轻微重采样（如草地、水面微移）过度惩罚且用作损失易生棋盘伪影的问题

## 📎 原论文与代码链接
- **原论文 PDF（本地）**：[2020_Ding_DISTS.pdf](file:///E:/work/Papers/2020_Ding_DISTS.pdf)
- **在线原文链接**：[Image Quality Assessment: Unifying Structure and Texture Similarity](https://arxiv.org/abs/2004.07728)
- **GitHub 代码仓库**：[https://github.com/dingkeyan93/DISTS](https://github.com/dingkeyan93/DISTS)

## 📖 论文核心内容简述
人眼观看两片随机排布不同但统计质感完全一致的草地或砖墙时认为它们视觉等价（**纹理重采样不变性**），但 SSIM 和 LPIPS 因强制逐像素/逐位置特征对齐而给出极大误差。**DISTS** 首先用 $\ell_2$ 池化替代 VGG 最大池化以消除混叠并保证单射性，随后在每层特征通道上：1）用全局空间均值相似性度量 **纹理质感相似性**（对空间局部重排完全不变）；2）用全局空间方差与协方差度量 **结构相似性**，学习正定组合权重。DISTS 不仅在传统与纹理合成基准上大幅领先，更是作为图像复原与压缩感知损失函数最稳健安全的指标之一。
