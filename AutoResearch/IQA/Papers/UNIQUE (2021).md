---
type: paper
title: "Uncertainty-Aware Blind Image Quality Assessment in the Laboratory and Wild"
year: 2021
venue: "IEEE Transactions on Image Processing (TIP) 2021"
category: "深度 CNN 无参考评估 (Deep CNN NR-IQA)"
tags:
  - IQA
  - paper
  - NR-IQA
  - Deep-Learning
  - milestone
---

# UNIQUE (2021)

> **论文标题**：*Uncertainty-Aware Blind Image Quality Assessment in the Laboratory and Wild*  
> **作者**：Weixia Zhang, Kede Ma, Guangtao Zhai, Xiaokang Yang  
> **发表会议/期刊**：IEEE Transactions on Image Processing (TIP) 2021  
> **所属脉络阶段**：深度 CNN 无参考评估 (Deep CNN NR-IQA)

## 🔗 前置知识
- [[主观质量评估与MOS]] — 利用 Thurstone Case V 模型将各数据集带标准差的绝对 MOS 转化为数据集内部的相对成对概率
- [[IQA基准数据集体系]] — 首次从根本上解决不同 IQA 数据集评分量纲与主观尺度不兼容、无法直接混合回归训练的难题
- [[DBCNN (2020)]] — 从单库单独微调迈向多源合成与真实数据集（LIVE + CSIQ + KADID-10k + BID + CLIVE + KonIQ-10k）的大一统训练

## 📎 原论文与代码链接
- **原论文 PDF（本地）**：[2021_Zhang_UNIQUE.pdf](file:///E:/work/Papers/2021_Zhang_UNIQUE.pdf)
- **在线原文链接**：[Uncertainty-Aware Blind Image Quality Assessment in the Laboratory and Wild](https://arxiv.org/abs/2005.13983)
- **GitHub 代码仓库**：[https://github.com/zwx8981/UNIQUE](https://github.com/zwx8981/UNIQUE)

## 📖 论文核心内容简述
为什么不能把多个 IQA 数据集简单线性缩放到 $[0,1]$ 后混在一起回归训练？因为各库实验环境、图像质量分布跨度不同，A 库的 50 分和 B 库的 50 分根本不代表同一感知水平（**跨库尺度歧义**）！**UNIQUE** 给出了里程碑式的解决方案：**不在不同数据集之间强对齐绝对分数，而只利用同一数据集内部图像对 $(x,y)$ 的相对优劣概率**——利用各数据集提供的均值与方差 $(\mu, \sigma)$ 按 Thurstone 模型计算真实优胜概率 $p(x \succ y)$，再让单个深度网络同时预测质量均值与不确定性方差，通过 **保真度损失（Fidelity Loss）** 联合多库训练。这一跨库训练范式至今仍被 LIQE、DeQA-Score 与 VisualQuality-R1 直接继承！
