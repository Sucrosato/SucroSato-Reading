---
type: paper
title: "Comparison of Full-Reference Image Quality Models for Optimization of Image Processing Systems"
year: 2021
venue: "International Journal of Computer Vision (IJCV) 2021"
category: "基础理论与综述 (Theory & Surveys)"
tags:
  - IQA
  - paper
  - FR-IQA
  - theory
  - optimization
---

# FR-IQA Optimization (2021)

> **论文标题**：*Comparison of Full-Reference Image Quality Models for Optimization of Image Processing Systems*  
> **作者**：Keyan Ding, Kede Ma, Shiqi Wang, Eero P. Simoncelli  
> **发表会议/期刊**：International Journal of Computer Vision (IJCV) 2021  
> **所属脉络阶段**：基础理论与综述 (Theory & Surveys)

## 🔗 前置知识
- [[全参考图像质量评估（FR-IQA）]] — 系统评测 11 种主流全参考 IQA 模型作为可微损失函数时的数学性质与视觉效果
- [[SSIM (2004)]] — 测试传统结构与特征相似性指标在梯度下降恢复测试中的极值行为
- [[LPIPS (2018)]] — 揭示非单射深度特征指标在白噪声直接优化测试中会产生严重高频对抗伪影
- [[DISTS (2020)]] — 验证兼具单射性与纹理-结构解耦特性的指标在端到端去噪、去模糊、超分与压缩中的优越性

## 📎 原论文与代码链接
- **原论文 PDF（本地）**：[2021_Ding_FR-IQA-Optimization.pdf](file:///E:/work/Papers/2021_Ding_FR-IQA-Optimization.pdf)
- **在线原文链接**：[Comparison of Full-Reference Image Quality Models for Optimization of Image Processing Systems](https://arxiv.org/abs/2005.01338)
- **GitHub 代码仓库**：[https://github.com/dingkeyan93/IQA-optimization](https://github.com/dingkeyan93/IQA-optimization)

## 📖 论文核心内容简述
在固定数据集上跑出高 SRCC 分数的 IQA 指标，直接拿来做深度学习的 Loss 函数一定好使吗？本文给出了震撼的否定答案！作者设计了严苛的 **‘参考图像梯度恢复测试’**（从随机白噪声出发，以最小化指标距离 $\min_Y D(X, Y)$ 进行梯度下降看能否无伪影还原 $X$）以及四大低层视觉优化任务（去噪、去模糊、超分、图像压缩），系统对比了 11 种经典与深度 FR-IQA 模型，深刻阐明了 **数学度量性、单射性（Injectivity）与无混叠下采样** 对于防止优化坍缩（Reward Hacking / 对抗网格伪影）的决定性作用。
