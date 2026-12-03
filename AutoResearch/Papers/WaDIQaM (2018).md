---
type: paper
title: "Deep Neural Networks for No-Reference and Full-Reference Image Quality Assessment"
year: 2018
venue: "IEEE Transactions on Image Processing (TIP) 2018"
category: "深度全参考与感知距离 (Deep FR-IQA)"
tags:
  - IQA
  - paper
  - FR-IQA
  - NR-IQA
  - Deep-Learning
---

# WaDIQaM (2018)

> **论文标题**：*Deep Neural Networks for No-Reference and Full-Reference Image Quality Assessment*  
> **作者**：Sebastian Bosse, Dominique Maniry, Klaus-Robert Müller, Thomas Wiegand, Wojciech Samek  
> **发表会议/期刊**：IEEE Transactions on Image Processing (TIP) 2018  
> **所属脉络阶段**：深度全参考与感知距离 (Deep FR-IQA)

## 🔗 前置知识
- [[全参考图像质量评估（FR-IQA）]] — 构建端到端深层孪生特征融合的全参考分支 WaDIQaM-FR
- [[无参考图像质量评估（NR-IQA）]] — 在同一架构下无缝切换为单分支无参考评估 WaDIQaM-NR
- [[CNNIQA (2014)]] — 克服 CNNIQA 对所有局部图像块赋予相同整图 MOS 标签及等权平均池化的缺陷

## 📎 原论文与代码链接
- **原论文 PDF（本地）**：[2018_Bosse_WaDIQaM.pdf](file:///E:/work/Papers/2018_Bosse_WaDIQaM.pdf)
- **在线原文链接**：[Deep Neural Networks for No-Reference and Full-Reference Image Quality Assessment](https://arxiv.org/abs/1612.01697)
- **GitHub 代码仓库**：[https://github.com/lidq92/WaDIQaM](https://github.com/lidq92/WaDIQaM)

## 📖 论文核心内容简述
早期 CNNIQA 假定整张图的每个 $32\times 32$ 图像块都具有与整图完全相同的质量分数，这显然违背了人眼视觉显著性（平坦背景块与核心主体块的权重截然不同）。**WaDIQaM** 构建了 10 层类 VGG 深度架构，同时训练 **局部块质量预测分支 $q_i$** 与 **局部块视觉显著性权重分支 $w_i$**，通过端到端加权平均 $\hat{Q} = \frac{\sum w_i q_i}{\sum w_i}$ 直接拟合整图 MOS，无需局部块真值即可自适应聚焦关键失真区域，并统一了 FR 与 NR 两种任务。
