---
type: paper
title: "Blindly Assess Image Quality in the Wild Guided by a Self-Adaptive Hyper Network"
year: 2020
venue: "CVPR 2020"
category: "深度 CNN 无参考评估 (Deep CNN NR-IQA)"
tags:
  - IQA
  - paper
  - NR-IQA
  - Deep-Learning
  - milestone
---

# HyperIQA (2020)

> **论文标题**：*Blindly Assess Image Quality in the Wild Guided by a Self-Adaptive Hyper Network*  
> **作者**：Shaolin Su, Qingsen Yan, Yu Zhu, Cheng Zhang, Xin Ge, Jinqiu Sun, Yanning Zhang  
> **发表会议/期刊**：CVPR 2020  
> **所属脉络阶段**：深度 CNN 无参考评估 (Deep CNN NR-IQA)

## 🔗 前置知识
- [[无参考图像质量评估（NR-IQA）]] — 针对真实世界图像内容极度多样化导致固定权重回归器失效的痛点提出自顶向下认知架构
- [[卷积神经网络（CNN）与深度视觉表征]] — 引入超网络（HyperNetwork）根据高层语义特征动态生成质量预测网络全连接层的权重与偏置
- [[DBCNN (2020)]] — 从静态双线性特征融合升级为由语义动态定制质量评判规则的参数级自适应

## 📎 原论文与代码链接
- **原论文 PDF（本地）**：[2020_Su_HyperIQA.pdf](file:///E:/work/Papers/2020_Su_HyperIQA.pdf)
- **在线原文链接**：[Blindly Assess Image Quality in the Wild Guided by a Self-Adaptive Hyper Network](https://openaccess.thecvf.com/content_CVPR_2020/papers/Su_Blindly_Assess_Image_Quality_in_the_Wild_Guided_by_a_CVPR_2020_paper.pdf)
- **GitHub 代码仓库**：[https://github.com/SSL92/hyperIQA](https://github.com/SSL92/hyperIQA)

## 📖 论文核心内容简述
人类评价野生照片遵循 **‘先看懂拍的是什么（内容理解），再按对应标准评判好坏（规则自适应）’** 的认知顺序（例如对蓝天要求纯净无噪点，对树叶纹理则容忍高频变化）。**HyperIQA** 将整个流程拆解为三个模块：1）多尺度局部失真与高层语义特征提取骨干；2）**自适应超网络（HyperNet）**，接收高层语义特征并实时生成目标质量网络的全连接层参数 $\theta(I)$；3）目标质量预测网络利用动态参数 $\theta(I)$ 对多尺度局部特征打分。这一优雅设计使其成为真实场景 CNN 类 NR-IQA 最具代表性的高引经典基线。
