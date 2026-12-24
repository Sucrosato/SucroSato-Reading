---
type: paper
title: "A Law of Comparative Judgment"
year: 1927
venue: "Psychological Review 1927"
category: "心理物理学与成对比较统计模型 (Psychophysics & Paired Comparison)"
tags:
  - psychophysics
  - thurstone
  - paired-comparison
  - scaling
  - paper
---

# Thurstone Case V (1927)

> **论文标题**：*A Law of Comparative Judgment*  
> **作者**：L. L. Thurstone  
> **发表会议/期刊**：Psychological Review, Vol. 34, No. 4, pp. 273–286, 1927  
> **标识符**：DOI: 10.1037/h0070288  
> **所属模块**：M5（比较判断定律、潜变量高斯表征与随机效用误差建模）

## 🔗 关联笔记
- [[Bradley-Terry (1952)]] — 用 Logistic 分布替代正态差分布，构成现代成对排序交叉熵损失等价形式
- [[UNIQUE (2021)]] — 将 Thurstone Case V 保真度概率引入跨 IQA 数据集统一成对训练
- [[DeQA-Score (2025)]] — 结合预测分布均值与方差计算 Thurstone 比较概率
- [[KonJND-1k (2022)]] — 感知阈值与辨别不确定性（discriminal dispersion）在图像压缩 JND 中的实证体现

## 📎 原论文与代码链接
- **在线原文**：[A Law of Comparative Judgment](https://doi.org/10.1037/h0070288)
- **代码/主页**：无（经典理论文献）

## 📖 核心方法与主要发现
- **判别过程与潜变量映射**：假设每个刺激 $i$ 在心理连续统上诱发一个高斯随机判别过程 $S_i \sim \mathcal{N}(\mu_i, \sigma_i^2)$，则比较两刺激 $(i, j)$ 时胜出概率由潜变量差值分布决定：$P(i \succ j) = \Phi\!\left(\frac{\mu_i - \mu_j}{\sqrt{\sigma_i^2 + \sigma_j^2 - 2 r_{ij}\sigma_i\sigma_j}}\right)$。
- **Case V 简化假设**：假设不同刺激判别相互独立（$r_{ij}=0$）且方差相等（$\sigma_i = \sigma_j = \sigma$），从而得到经典的 **Thurstone Case V** 公式：$P(i \succ j) = \Phi\!\left(\frac{\mu_i - \mu_j}{\sqrt{2}\sigma}\right)$，使得仅凭人类成对偏好频率即可反演出全局区间量表（Interval Scale）。
- **异方差与系统偏移的理论边界**：若两类失真具有不同的判别方差 $\sigma_A \neq \sigma_B$ 或不同的心理尺度零点偏移，强行按恒等方差 Case V 拟合或同操作内相减都会破坏跨操作可比性。

## 🎯 对 Jev-IQA 的启示、可比口径与边界
- **可借鉴机制 / 证伪依据**：为 Jev-IQA 12-24 诊断提供了严密的数学诊断视角——（1）若五档质量分布输出均值 $\mu_i$ 与方差 $V_i = \sigma_i^2$，则跨细类对比按 $\Delta / \sqrt{V_1 + V_2}$ 正是 Case V 不等方差推广形式；D6 实证显示在全量未分层筛选中方差归一化相对纯分差 $\Delta$ 变化仅 $\le 0.15\text{ pp}$，说明当前五档分布方差尚未有效捕捉跨失真真实判别难度；（2）若不同失真类型存在常数均值偏置 $b_d$，同操作比较 $\mu_{d,1} - \mu_{d,2}$ 会彻底消去 $b_d$，只有跨操作比较（`M2`）才能约束 $b_A - b_B$。
- **训练与评测口径**：适用于成对偏好监督（`M1–M3`）及软目标交叉熵/保真度损失（Fidelity Loss），与单图独立推理完全兼容（训练配对、推理单图取 $\mu, \sigma^2$）。
- **与 Jev-IQA（单图零生成）的差异与适配边界**：Case V 假定任意两张图都能通过统一一维潜标度 $\mu$ 比较；当不同失真引发多维感知冲突（如模糊 vs 伪噪声纹理）时，需通过显式跨失真配对样本把多维差异校准到人类 MOS 一维序上。

## 📚 BibTeX
```bibtex
@article{thurstone1927law,
  title={A Law of Comparative Judgment},
  author={Thurstone, Louis Leon},
  journal={Psychological Review},
  volume={34},
  number={4},
  pages={273--286},
  year={1927},
  doi={10.1037/h0070288}
}
```
