---
type: paper
title: "A Feature-Enriched Completely Blind Image Quality Evaluator"
year: 2015
venue: "IEEE Transactions on Image Processing (TIP) 2015"
category: "传统无参考与完全盲评估 (Classical NR-IQA)"
tags:
  - IQA
  - paper
  - NR-IQA
  - NSS
  - opinion-unaware
---

# ILNIQE (2015)

> **论文标题**：*A Feature-Enriched Completely Blind Image Quality Evaluator*  
> **作者**：Lin Zhang, Lei Zhang, Alan C. Bovik  
> **发表会议/期刊**：IEEE Transactions on Image Processing (TIP) 2015  
> **所属脉络阶段**：传统无参考与完全盲评估 (Classical NR-IQA)

## 🔗 前置知识
- [[NIQE (2013)]] — 针对 NIQE 仅使用灰度亮度 MSCN 特征且全局单一高斯拟合粗糙的不足进行全面升级
- [[自然场景统计（NSS）]] — 融合色彩对立空间、梯度统计、Log-Gabor 多尺度多方向滤波与韦伯对比度统计

## 📎 原论文与代码链接
- **原论文 PDF（本地）**：[2015_Zhang_ILNIQE.pdf](file:///E:/work/Papers/2015_Zhang_ILNIQE.pdf)
- **在线原文链接**：[A Feature-Enriched Completely Blind Image Quality Evaluator](https://live.ece.utexas.edu/publications/2015/zhang2015feature.pdf)
- **GitHub 代码仓库**：[https://github.com/chaofengc/IQA-PyTorch](https://github.com/chaofengc/IQA-PyTorch)

## 📖 论文核心内容简述
原版 NIQE 仅提取亮度通道空域 MSCN 特征，对色偏、振铃和复杂纹理失真不够敏感，且整图共用一个高斯统计容易混合异质区域。**ILNIQE（Integrated Local NIQE）** 在保留‘零人类 MOS 标签’完全盲优势的前提下：1）引入色彩统计、梯度幅值/方向、多尺度多方向 Log-Gabor 滤波器响应等百维富集 NSS 特征并通过 PCA 降维；2）改全局距离为 **逐个局部图像块（Patch-wise）** 与干净自然 MVG 先验计算马氏距离后再平均池化，大幅刷新了无监督完全盲 IQA 的性能上限。
