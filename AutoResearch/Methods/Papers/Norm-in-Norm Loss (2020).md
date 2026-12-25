---
type: paper
title: "Norm-in-Norm Loss with Faster Convergence and Better Performance for Image Quality Assessment"
year: 2020
venue: "ACM MM 2020"
category: "IQA 跨尺度对齐与线性相关性损失 (Scale Alignment & Linearity Loss)"
tags:
  - Norm-in-Norm
  - PLCC-Loss
  - IQA-Loss
  - M4
  - paper
---

# Norm-in-Norm Loss (2020)

> **论文标题**：*Norm-in-Norm Loss with Faster Convergence and Better Performance for Image Quality Assessment*  
> **作者**：Dingquan Li, Tingting Jiang, Ming Jiang  
> **发表会议/期刊**：Proceedings of the 28th ACM International Conference on Multimedia (ACM MM), 2020  
> **标识符**：DOI: 10.1145/3394171.3413804 · arXiv:2008.03889  
> **所属模块**：M4（跨数据集尺度对齐与 IQA 优化目标）

## 🔗 关联笔记
- [[DeQA-Score (2025)]] — 以软分布 KL + Thurstone 跨库保真度损失对齐评分分布，与 Norm-in-Norm 的批量尺度归一化线性对齐形成互补
- [[UNIQUE (2021)]] — 通过概率配对保真度解决不同 IQA 数据库 MOS 量纲与非线性尺度差异
- [[FR-IQA Optimization (2021)]] — 同样在 IQA 损失几何与梯度景观层面推进稳定优化

## 📎 原论文与代码链接
- **在线原文**：[Norm-in-Norm Loss (arXiv)](https://arxiv.org/abs/2008.03889) · [ACM DL](https://doi.org/10.1145/3394171.3413804)
- **代码/主页**：[lidq92/LinearityIQA](https://github.com/lidq92/LinearityIQA)

## 📖 核心方法与主要发现
- **MAE/MSE 在 IQA 中的收敛瓶颈**：传统回归 IQA 损失（$L_1 / L_2$）强制匹配未经归一化的绝对 MOS 尺度，导致梯度幅值受尺度波动影响大、经验收敛极慢。
- **Norm-in-Norm（NinN）归一化嵌入损失**：先对批内预测分 $\hat{\mathbf{y}}$ 与主观真值 $\mathbf{y}$ 做去均值及 $l_p / l_q$ 范数归一化，再计算其差的 $l_r$ 范数：
  $$\tilde{\mathbf{y}} = \frac{\hat{\mathbf{y}} - \mu_{\hat{y}}}{\|\hat{\mathbf{y}} - \mu_{\hat{y}}\|_p}, \quad \tilde{\mathbf{t}} = \frac{\mathbf{y} - \mu_y}{\|\mathbf{y} - \mu_y\|_q}, \quad \mathcal{L}_{\text{NinN}} = \|\tilde{\mathbf{y}} - \tilde{\mathbf{t}}\|_r$$
- **与 PLCC 的等价性**：当 $p=q=r=2$ 时，$\|\tilde{\mathbf{y}} - \tilde{\mathbf{t}}\|_2^2 = 2(1 - \rho)$，直接等价于最大化皮尔逊线性相关系数（PLCC $\rho$），且避免了直接求相关系数时的梯度消失/爆炸。
- **显著收敛加速与精度提升**：在梯度理论分析支撑下，NinN 将深度 IQA 模型训练收敛速度提升约 **10×**；结合 ResNet 骨干在 **KonIQ-10k** 上取得 **SRCC 0.937**，在 CLIVE 上亦达同步领先水平。

## 🎯 对 Jev-IQA 的启示、可比口径与边界
- **可借鉴机制 / 证伪依据**：在 Jev-IQA 的期望分 $\hat{s} = \sum_{k=0}^4 k \cdot p_k$ 之上叠加 batch-level Norm-in-Norm 损失，可在不硬性锁死单库绝对均值/方差偏移的前提下，直接驱动多库联合训练或单库精调时的**线性度（PLCC）与排序一致性（SRCC）**，天然免疫不同数据集 MOS 量纲（0–5、0–100、DMOS 倒向）的绝对偏移差异。
- **训练与评测口径**：Norm-in-Norm 对批内归一化统计量敏感，需要足够大的有效批大小（如 `batch_size >= 16~36`）以避免小 batch 方差估计噪声；同时它对仿射变换不变，若单独使用会导致绝对锚点漂移，必须与 KL 软分布锚定或线性校准头配合。
- **与 Jev-IQA（单图零生成）的差异与适配边界**：Jev-IQA 依托离散五档概率分布保留了预测不确定度（熵与方差），而纯 Norm-in-Norm 仅作用于点估计期望 $\hat{s}$；因此在 Jev-IQA 中应作为 **KL + 排序/线性度辅助损失**（而非替代分布损失），以免破坏概率校准度与 Error-AUROC。

## 📚 BibTeX
```bibtex
@inproceedings{li2020norminnorm,
  title     = {Norm-in-Norm Loss with Faster Convergence and Better Performance for Image Quality Assessment},
  author    = {Li, Dingquan and Jiang, Tingting and Jiang, Ming},
  booktitle = {Proceedings of the 28th ACM International Conference on Multimedia (ACM MM)},
  year      = {2020},
  doi       = {10.1145/3394171.3413804}
}
```
