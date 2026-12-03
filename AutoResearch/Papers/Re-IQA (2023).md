---
type: paper
title: "Re-IQA: Unsupervised Learning for Image Quality Assessment in the Wild"
year: 2023
venue: "CVPR 2023"
category: "自监督与失真流形学习 (Self-Supervised NR-IQA)"
tags:
  - IQA
  - paper
  - NR-IQA
  - Self-Supervised
---

# Re-IQA (2023)

> **论文标题**：*Re-IQA: Unsupervised Learning for Image Quality Assessment in the Wild*  
> **作者**：Avinab Saha, Sandeep Mishra, Alan C. Bovik  
> **发表会议/期刊**：CVPR 2023  
> **所属脉络阶段**：自监督与失真流形学习 (Self-Supervised NR-IQA)

## 🔗 前置知识
- [[对比学习与自监督表征学习]] — 发现内容不变对比学习与失真敏感对比学习在单编码器内存在梯度冲突，提出双专家解耦架构
- [[CONTRIQUE (2022)]] — 改进单网络混合学习方式，用两个独立自监督 ResNet 分别专攻高层语义与低层画质
- [[DBCNN (2020)]] — 将‘语义+失真双分支协同’思想彻底推向完全无标签的自监督预训练阶段

## 📎 原论文与代码链接
- **原论文 PDF（本地）**：[2023_Saha_Re-IQA.pdf](file:///E:/work/Papers/2023_Saha_Re-IQA.pdf)
- **在线原文链接**：[Re-IQA: Unsupervised Learning for Image Quality Assessment in the Wild](https://arxiv.org/abs/2304.00451)
- **GitHub 代码仓库**：[https://github.com/avinabsaha/ReIQA](https://github.com/avinabsaha/ReIQA)

## 📖 论文核心内容简述
语义对比学习（MoCo-v2）要求把同一张图加模糊和色彩扰动后拉近（对退化不变），而画质对比学习要求把它们推远（对退化敏感），强塞进同一编码器会相互掣肘。**Re-IQA** 设计 **互补双编码器专家（Mixture of Experts）**：一个编码器采用标准图像级增强学习纯净的高层语义表征，另一个编码器采用跨尺度重叠裁剪块内的同退化/异退化精细对比方案学习纯粹的低层感知质量特征；两者冻结拼接后仅凭线性探针（Linear Probe）即超越众多全监督 SOTA。
