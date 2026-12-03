---
type: paper
title: "PieAPP: Perceptual Image-Error Assessment through Pairwise Preference"
year: 2018
venue: "CVPR 2018"
category: "深度全参考与感知距离 (Deep FR-IQA)"
tags:
  - IQA
  - paper
  - FR-IQA
  - Deep-Learning
  - Dataset
---

# PieAPP (2018)

> **论文标题**：*PieAPP: Perceptual Image-Error Assessment through Pairwise Preference*  
> **作者**：Ekta Prashnani, Hong Cai, Yasamin Mostofi, Pradeep Sen  
> **发表会议/期刊**：CVPR 2018  
> **所属脉络阶段**：深度全参考与感知距离 (Deep FR-IQA)

## 🔗 前置知识
- [[全参考图像质量评估（FR-IQA）]] — 基于成对人类偏好概率直接训练全参考图像误差预测函数
- [[主观质量评估与MOS]] — 用 Bradley-Terry Sigmoid 成对偏好概率彻底取代主观噪声极大的绝对打分（MOS）
- [[卷积神经网络（CNN）与深度视觉表征]] — 设计双分支特征差分加权汇聚网络估计感知误差得分

## 📎 原论文与代码链接
- **原论文 PDF（本地）**：[2018_Prashnani_PieAPP.pdf](file:///E:/work/Papers/2018_Prashnani_PieAPP.pdf)
- **在线原文链接**：[PieAPP: Perceptual Image-Error Assessment through Pairwise Preference](https://arxiv.org/abs/1806.02067)
- **GitHub 代码仓库**：[https://github.com/prashnani/PerceptualImageError](https://github.com/prashnani/PerceptualImageError)

## 📖 论文核心内容简述
人类观察者很难给一张失真图打出精确一致的绝对分数（如 63 分还是 71 分），但面对同一参考图的两张失真图 $A$ 和 $B$ 时，能极其稳定地判断‘哪张更接近原图’。**PieAPP** 完全摒弃绝对 MOS 标注，在训练时输入三元组 $(R, A, B)$，利用深度共享网络分别预测单图感知误差 $f(R, A)$ 与 $f(R, B)$，并通过 Bradley-Terry 模型 $\sigma(f(R,B)-f(R,A))$ 拟合成对偏好概率；推理时仅需输入一对 $(R, A)$ 即可输出标量感知误差。这一‘成对训练、单对/单图推理’范式成为后续 PIPAL、ImageReward 与 Compare2Score 的直接先驱。
