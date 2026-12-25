---
type: paper
title: "Conflict-Averse Gradient Descent for Multi-Task Learning"
year: 2021
venue: "NeurIPS 2021"
category: "多任务优化与梯度冲突消解 (Multi-Task Optimization & Conflict-Averse Optimization)"
tags:
  - multi-task-learning
  - cagrad
  - negative-transfer
  - pareto-optimization
  - paper
---

# CAGrad (2021)

> **论文标题**：*Conflict-Averse Gradient Descent for Multi-Task Learning*  
> **作者**：Bo Liu, Xingchao Liu, Xiaojie Jin, Peter Stone, Qiang Liu  
> **发表会议/期刊**：Advances in Neural Information Processing Systems (NeurIPS), 2021  
> **标识符**：arXiv:2110.14048  
> **所属模块**：M6（多任务帕累托权衡、冲突规避优化与主任务保护）

## 🔗 关联笔记
- [[PCGrad (2020)]] — 启发式两两投影去冲突；CAGrad 给出严格局部收敛保证与帕累托平稳点分析
- [[StairIQA (2023)]] — 多库多任务联合优化的另一侧对比

## 📎 原论文与代码链接
- **在线原文**：[Conflict-Averse Gradient Descent for Multi-Task Learning](https://arxiv.org/abs/2110.14048)
- **代码/主页**：[https://github.com/Cranial-XIX/CAGrad](https://github.com/Cranial-XIX/CAGrad)

## 📖 核心方法与主要发现
- **平均损失与最坏任务改善的约束优化**：针对多任务梯度和直接更新可能牺牲某些弱势/主任务的问题，CAGrad 在平均梯度 $\mathbf{g}_0$ 的邻域半径 $c\|\mathbf{g}_0\|$ 内寻找更新方向 $\mathbf{d}$，以最大化**所有任务中最差的局部下降量**（$\max_{\mathbf{d}} \min_i \langle \mathbf{g}_i, \mathbf{d}\rangle$）。
- **统一连接 GD 与 MGDA**：通过单一超参数 $c \ge 0$ 连续插值——当 $c=0$ 时退化为普通平均梯度下降（GD），当 $c \to \infty$ 时收敛至多梯度下降算法（MGDA），并在理论上保证收敛至平均损失或帕累托平稳点（Pareto stationary point）。
- **实证优于纯启发式投影**：在 NYUv2、Cityscapes 视觉多任务与 Meta-World MT10 多任务强化学习基准上，CAGrad 不仅提升了平均多任务指标，也显着避免了关键任务被辅助任务拖垮的退化现象。

## 🎯 对 Jev-IQA 的启示、可比口径与边界
- **可借鉴机制 / 证伪依据**：在 Jev-IQA 12-24 方案第三步中，我们设定了严格的**主任务不退化红线**（如真实图 KonIQ / LIVE-WILD SRCC 下降 $\le 0.005$，同时跨操作准确率提升 $\ge 1\text{ pp}$）。CAGrad 的“最差任务不恶化”约束思想直接契合这一多目标平衡需求——若未来同时优化真实图质量（$Q_{\text{real}}$）、跨失真排序（$R_{\text{cross}}$）与细粒度诊断（$D$），CAGrad 或带主任务权重的冲突规避更新可用于防止辅助任务侵蚀真实图评分能力。
- **训练与评测口径**：与 PCGrad 相同，需要按任务分别计算共享层梯度（针对 $K$ 个任务，开销线性于 $K$），但对角求解维数仅为任务数 $K$（在 $K=2\sim 4$ 时求解二次规划耗时可忽略）。
- **与 Jev-IQA（单图零生成）的差异与适配边界**：仅影响训练阶段优化器步长组合，完全不改变推理前向路径；需优先完成第一步 `Q` vs `Q+R` vs `B4` 的因果消融，确认存在真梯度冲突后再决定是否引入 CAGrad。

## 📚 BibTeX
```bibtex
@inproceedings{liu2021cagrad,
  title={Conflict-Averse Gradient Descent for Multi-Task Learning},
  author={Liu, Bo and Liu, Xingchao and Jin, Xiaojie and Stone, Peter and Liu, Qiang},
  booktitle={Advances in Neural Information Processing Systems (NeurIPS)},
  year={2021},
  eprint={2110.14048},
  archivePrefix={arXiv}
}
```
