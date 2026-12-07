---
type: paper
title: "Convolutional Neural Networks for No-Reference Image Quality Assessment"
year: 2014
venue: "CVPR 2014"
category: "深度 CNN 无参考评估 (Deep CNN NR-IQA)"
tags:
  - IQA
  - paper
  - NR-IQA
  - Deep-Learning
---

# CNNIQA (2014)

> **论文标题**：*Convolutional Neural Networks for No-Reference Image Quality Assessment*  
> **作者**：Le Kang, Peng Ye, Yi Li, David Doermann  
> **发表会议/期刊**：CVPR 2014  
> **所属脉络阶段**：深度 CNN 无参考评估 (Deep CNN NR-IQA)

## 🔗 前置知识
- [[无参考图像质量评估（NR-IQA）]] — 首个端到端深度学习无参考图像质量评估模型
- [[卷积神经网络（CNN）与深度视觉表征]] — 设计轻量级卷积+最大最小池化网络直接从局部图像块回归质量
- [[自然场景统计（NSS）]] — 在输入端保留局部对比度归一化预处理以加速小样本收敛

## 📎 原论文与代码链接
- **原论文 PDF（本地）**：[2014_Kang_CNNIQA.pdf](file:///E:/work/Papers/2014_Kang_CNNIQA.pdf)
- **在线原文链接**：[Convolutional Neural Networks for No-Reference Image Quality Assessment](https://openaccess.thecvf.com/content_cvpr_2014/papers/Kang_Convolutional_Neural_Networks_2014_CVPR_paper.pdf)
- **GitHub 代码仓库**：[https://github.com/lidq92/CNNIQA](https://github.com/lidq92/CNNIQA)

## 📖 论文核心内容简述
**CNNIQA** 开启了深度学习 IQA 时代。针对当时合成 IQA 数据集（如 LIVE 仅几百张图）样本极少、无法从零训练大型 CNN 的难题，作者将局部对比度归一化后的图像切分为大量不重叠的 $32\times 32$ 局部图像块，赋予每个块整图的 MOS 标签，设计包含单层卷积、Max+Min 双池化与两层全连接的紧凑 CNN 进行端到端特征学习与回归，测试时取所有块预测均值。它首次证明端到端自动学习的卷积滤波器在单一及跨数据集测试上均可超越手工 NSS 特征（如 BRISQUE）。
