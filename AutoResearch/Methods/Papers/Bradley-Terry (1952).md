---
type: paper
title: "Rank Analysis of Incomplete Block Designs: I. The Method of Paired Comparisons"
year: 1952
venue: "Biometrika 1952"
category: "成对比较与排序概率模型 (Paired Comparison & Ranking Models)"
tags:
  - bradley-terry
  - paired-comparison
  - learning-to-rank
  - elo
  - paper
---

# Bradley-Terry (1952)

> **论文标题**：*Rank Analysis of Incomplete Block Designs: I. The Method of Paired Comparisons*  
> **作者**：Ralph Allan Bradley, Milton E. Terry  
> **发表会议/期刊**：Biometrika, Vol. 39, No. 3–4, pp. 324–345, 1952  
> **标识符**：DOI: 10.1093/biomet/39.3-4.324（JSTOR: 10.2307/2334029）  
> **所属模块**：M5（不完全区组配对比较、潜分数估计与配对交叉熵损失）

## 🔗 关联笔记
- [[Thurstone Case V (1927)]] — 理论孪生模型（正态 Probit 链接 vs Logistic Logit 链接）
- [[PIPAL (2020)]] — 基于 Bradley-Terry / Elo 思想汇总百万级图像复原成对比较
- [[RankIQA (2017)]] — 深度 IQA 中的成对排序学习先驱

## 📎 原论文与代码链接
- **在线原文**：[Rank Analysis of Incomplete Block Designs: I. The Method of Paired Comparisons](https://doi.org/10.1093/biomet/39.3-4.324)
- **代码/主页**：无（经典统计文献）

## 📖 核心方法与主要发现
- **乘积能力模型与 Logit 胜率形式**：为每个对象 $i$ 赋予正值质量参数 $\pi_i > 0$（令潜分数 $s_i = \log \pi_i$），定义 $i$ 胜过 $j$ 的概率为 $P(i \succ j) = \frac{\pi_i}{\pi_i + \pi_j} = \sigma(s_i - s_j)$，其中 $\sigma(\cdot)$ 为 Logistic Sigmoid 函数。
- **不完全区组下的全局可辨识性**：即使无法对所有 $\binom{N}{2}$ 图像对穷举比较（Incomplete Block Design），只要成对比较图在样本间是连通的（strongly connected），最大似然估计（MLE）即可唯一（在平移不变性下）恢复所有样本的潜质量分数 $s_i$。
- **可加性与现代排序损失的等价性**：在神经网络中最小化二元交叉熵（BCE）$\mathcal{L}_{\text{BT}} = -y_{ij}\log\sigma(s_i - s_j) - (1-y_{ij})\log(1-\sigma(s_i - s_j))$（支持平局软目标 $y_{ij}=0.5$）正是 Bradley-Terry 模型对数似然的直接优化。

## 🎯 对 Jev-IQA 的启示、可比口径与边界
- **可借鉴机制 / 证伪依据**：精准解释了 Jev-IQA 12-24 实验中 `M1` 与 `M2` 的本质区别——在“图连通性”意义上，若只做同操作内比较 `M1`（$A_1$ vs $A_2$，$B_1$ vs $B_2$），则操作 $A$ 与操作 $B$ 各自形成**互不连通的子图（disconnected components）**！根据 Bradley-Terry 可辨识性定理，互不连通子图之间存在不可消除的任意加性平移常数 $c_A - c_B$（即我们在 CSIQ 上观察到的 JPEG 低排 3.97 百分位、JPEG2000 高排 9.54 百分位的系统性偏置）。只有引入跨操作边 `M2`（$A_1$ vs $B_1$，$A_2$ vs $B_2$），才能把分立子图连通成同一校准尺度。
- **训练与评测口径**：`M1–M3` 共用完全相同的四图集与等量配对边数，仅改变配对图的边拓扑结构（簇内 vs 簇间连通），可通过 Bradley-Terry 损失或平滑边际排序损失直接验证连通性假说。
- **与 Jev-IQA（单图零生成）的差异与适配边界**：BT 损失仅作用于训练时两张独立前向预测出的期望质量分之差 $s_i - s_j$，推理阶段仍保持严格单图零生成前向；对于近乎平局的比较对，使用软目标 $y_{ij} \in (0,1)$ 符合 BT 拓展模型。

## 📚 BibTeX
```bibtex
@article{bradley1952rank,
  title={Rank Analysis of Incomplete Block Designs: I. The Method of Paired Comparisons},
  author={Bradley, Ralph Allan and Terry, Milton E.},
  journal={Biometrika},
  volume={39},
  number={3-4},
  pages={324--345},
  year={1952},
  doi={10.1093/biomet/39.3-4.324}
}
```
