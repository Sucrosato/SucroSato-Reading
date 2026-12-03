---
type: paper
title: "Blind Image Quality Assessment Using A Deep Bilinear Convolutional Neural Network"
year: 2020
venue: "IEEE Transactions on Circuits and Systems for Video Technology (TCSVT) 2020"
category: "深度 CNN 无参考评估 (Deep CNN NR-IQA)"
tags:
  - IQA
  - paper
  - NR-IQA
  - Deep-Learning
---

# DBCNN (2020)

> **论文标题**：*Blind Image Quality Assessment Using A Deep Bilinear Convolutional Neural Network*  
> **作者**：Weixia Zhang, Kede Ma, Jia Yan, Dexiang Deng, Zhou Wang  
> **发表会议/期刊**：IEEE Transactions on Circuits and Systems for Video Technology (TCSVT) 2020  
> **所属脉络阶段**：深度 CNN 无参考评估 (Deep CNN NR-IQA)

## 🔗 前置知识
- [[无参考图像质量评估（NR-IQA）]] — 首个同时在合成失真与真实失真两大场景取得卓越表现的双流 CNN 模型
- [[卷积神经网络（CNN）与深度视觉表征]] — 利用双线性池化（Bilinear Pooling）计算失真流与语义流特征的二阶外积交互
- [[RankIQA (2017)]] — 构建大规模合成失真分类+等级预训练数据集（Waterloo Exploration + PASCAL VOC）训练专用失真感知 CNN（S-CNN）

## 📎 原论文与代码链接
- **原论文 PDF（本地）**：[2020_Zhang_DBCNN.pdf](file:///E:/work/Papers/2020_Zhang_DBCNN.pdf)
- **在线原文链接**：[Blind Image Quality Assessment Using A Deep Bilinear Convolutional Neural Network](https://arxiv.org/abs/1907.02665)
- **GitHub 代码仓库**：[https://github.com/zwx8981/DBCNN-PyTorch](https://github.com/zwx8981/DBCNN-PyTorch)

## 📖 论文核心内容简述
合成失真依赖底层纹理退化识别，而真实世界失真依赖高层物体语义理解，单一预训练分支往往顾此失彼。**DBCNN** 设计了优雅的双流架构：一路是在大规模合成失真图像（失真类型×退化等级共 39 类）上预训练的 **S-CNN**（专司捕捉合成伪影与底层退化），另一路是在 ImageNet 上预训练的 **VGG-16**（专司提取真实场景语义概念）；两路空间特征图通过外积 **双线性池化（Bilinear Pooling）** 进行全局二阶乘性融合并端到端微调，开创了‘语义表征 + 失真表征双流协同’的经典范式。
