---
type: paper
title: "The Perception-Distortion Tradeoff"
year: 2018
venue: "CVPR 2018"
category: "基础理论与综述 (Theory & Surveys)"
tags:
  - IQA
  - paper
  - theory
  - FR-IQA
  - NR-IQA
  - milestone
---

# Perception-Distortion Tradeoff (2018)

> **论文标题**：*The Perception-Distortion Tradeoff*  
> **作者**：Yochai Blau, Tomer Michaeli  
> **发表会议/期刊**：CVPR 2018  
> **所属脉络阶段**：基础理论与综述 (Theory & Surveys)

## 🔗 前置知识
- [[全参考图像质量评估（FR-IQA）]] — 严格定义并分析了包括 MSE、SSIM、VGG 损失在内的各类全参考失真度量
- [[无参考图像质量评估（NR-IQA）]] — 用复原图像分布与自然图像真实分布之间的统计散度形式化定义‘感知自然度’
- [[人类视觉系统（HVS）与信号保真度]] — 从数学上揭示为何最小化逐点失真必然导致复原图像模糊失真

## 📎 原论文与代码链接
- **原论文 PDF（本地）**：[2018_Blau_Perception-Distortion-Tradeoff.pdf](file:///E:/work/Papers/2018_Blau_Perception-Distortion-Tradeoff.pdf)
- **在线原文链接**：[The Perception-Distortion Tradeoff](https://arxiv.org/abs/1711.06077)
- **官方项目主页 / 代码资源**：[https://yochai.github.io/pd_tradeoff/](https://yochai.github.io/pd_tradeoff/)

## 📖 论文核心内容简述
低层视觉与 IQA 领域必读的理论奠基论文！作者严格区分了两个长期被混为一谈的概念：**失真度（Distortion，由全参考指标 $\mathbb{E}[\Delta(X, \hat{X})]$ 度量，代表与原图的相似程度）** 与 **感知质量（Perceptual Quality，由生成分布 $p_{\hat{X}}$ 与真实自然分布 $p_X$ 的散度 $d(p_X, p_{\hat{X}})$ 度量，代表图像看起来有多像自然照片，对应无参考质量）**。论文从信息论率失真理论严格证明：对于任何病态逆问题（如超分、去噪），失真度与感知质量之间存在不可逾越的 **感知-失真权衡边界（PD Curve）**——追求最低 MSE/最高 PSNR 必然使输出退化为条件后验均值（视觉平滑模糊），而引入对抗训练（GAN）提升自然清晰度则必然牺牲约 3dB 的 PSNR。
