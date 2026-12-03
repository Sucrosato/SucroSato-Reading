---
type: paper
title: "MetaIQA: Deep Meta-learning for No-Reference Image Quality Assessment"
year: 2020
venue: "CVPR 2020"
category: "深度 CNN 无参考评估 (Deep CNN NR-IQA)"
tags:
  - IQA
  - paper
  - NR-IQA
  - Deep-Learning
---

# MetaIQA (2020)

> **论文标题**：*MetaIQA: Deep Meta-learning for No-Reference Image Quality Assessment*  
> **作者**：Hancheng Zhu, Leida Li, Jinjian Wu, Weisheng Dong, Guangming Shi  
> **发表会议/期刊**：CVPR 2020  
> **所属脉络阶段**：深度 CNN 无参考评估 (Deep CNN NR-IQA)

## 🔗 前置知识
- [[无参考图像质量评估（NR-IQA）]] — 提升模型面对未知失真类型与小样本新场景时的快速泛化能力
- [[卷积神经网络（CNN）与深度视觉表征]] — 引入模型无关元学习（MAML）双层梯度优化学习跨失真共享先验初始化

## 📎 原论文与代码链接
- **原论文 PDF（本地）**：[2020_Zhu_MetaIQA.pdf](file:///E:/work/Papers/2020_Zhu_MetaIQA.pdf)
- **在线原文链接**：[MetaIQA: Deep Meta-learning for No-Reference Image Quality Assessment](https://arxiv.org/abs/2004.05508)
- **GitHub 代码仓库**：[https://github.com/zhuhancheng/MetaIQA](https://github.com/zhuhancheng/MetaIQA)

## 📖 论文核心内容简述
针对深度 NR-IQA 在未见失真类型上泛化骤降的问题，**MetaIQA** 将每种单一失真类型的质量评估视为一个独立的元任务（Meta-Task），利用基于双层优化的元学习算法（类似 MAML）在大量不同失真子任务间寻找一组 **共享先验网络初始化参数（Shared Prior Knowledge）**，使得模型只需在少量目标真实失真数据（如 CLIVE、CID2013）上执行几步梯度更新即可迅速适配人类主观质量感知。
