---
type: paper
title: "Gradient Surgery for Multi-Task Learning"
year: 2020
venue: "NeurIPS 2020"
category: "多任务优化与梯度冲突消解 (Multi-Task Optimization & Gradient Surgery)"
tags:
  - multi-task-learning
  - pcgrad
  - negative-transfer
  - gradient-conflict
  - paper
---

# PCGrad (2020)

> **论文标题**：*Gradient Surgery for Multi-Task Learning*  
> **作者**：Tianhe Yu, Saurabh Kumar, Abhishek Gupta, Sergey Levine, Karol Hausman, Chelsea Finn  
> **发表会议/期刊**：Advances in Neural Information Processing Systems (NeurIPS), 2020  
> **标识符**：arXiv:2001.06782  
> **所属模块**：M6（多任务质量/失真负迁移诊断与梯度冲突消解）

## 🔗 关联笔记
- [[CAGrad (2021)]] — 进一步引入最坏任务局部改善约束的冲突规避梯度法
- [[LIQE (2023)]] — IQA 领域多任务联合学习（场景/失真/质量），面临潜在任务间梯度博弈
- [[StairIQA (2023)]] — 从架构和分库头层面隔离冲突

## 📎 原论文与代码链接
- **在线原文**：[Gradient Surgery for Multi-Task Learning](https://arxiv.org/abs/2001.06782)
- **代码/主页**：[https://github.com/tianheyu927/PCGrad](https://github.com/tianheyu927/PCGrad)

## 📖 核心方法与主要发现
- **负迁移（Negative Transfer）的三元诱因（Tragic Triad）**：论文理论剖析指出，当共享参数同时面对**梯度方向冲突**（余弦相似度 $< 0$）、**梯度幅值悬殊**与**高优化曲率**时，直接相加任务梯度会导致某一任务的更新破坏另一任务的已有进展。
- **梯度投影手术（PCGrad）**：若任务 $i$ 的梯度 $\mathbf{g}_i$ 与任务 $j$ 的梯度 $\mathbf{g}_j$ 存在冲突（$\mathbf{g}_i \cdot \mathbf{g}_j < 0$），则将 $\mathbf{g}_i$ 投影到 $\mathbf{g}_j$ 的法平面上：$\mathbf{g}_i \leftarrow \mathbf{g}_i - \frac{\mathbf{g}_i \cdot \mathbf{g}_j}{\|\mathbf{g}_j\|^2}\mathbf{g}_j$，消除互相抵消的破坏性分量，同时保留协同分量。
- **跨领域通用增益**：模型无关且可直接嵌入常规优化器。在 NYUv2、Cityscapes 密集预测以及 Meta-World（MT10/MT50）多任务强化学习中，均稳定缓解多任务负迁移并优于标准联合训练。

## 🎯 对 Jev-IQA 的启示、可比口径与边界
- **可借鉴机制 / 证伪依据**：直接对应 Jev-IQA D5 中观察到的核心负迁移现象——辅助失真分类监督 `A2` 使同失真物理强度排序提升（`+1.6–1.9pp`），却令**跨失真主观 MOS 排序退步（`-1.1–2.9pp`）**，且 `B4` 相比 `A0` 在真实图库 KonIQ（`-0.0098`）与 LIVE-WILD（`-0.0131`）上发生退步。这种“辅助任务（失真类型/物理强度）与主任务（主观跨失真质量）”之间的拉扯，正是典型的任务梯度方向与幅值失衡表现。
- **训练与评测口径**：12-24 实验第一步（`Q` vs `Q+R` vs `B4`）已明确要求记录各损失项梯度范数（gradient norms）与裁剪比例——这正是应用 PCGrad 之前必须先完成的可测冲突诊断（先测 $\cos(\mathbf{g}_Q, \mathbf{g}_D)$ 与 $\|\mathbf{g}\|$ 比值，再决定是否做梯度投影或主任务解耦）。
- **与 Jev-IQA（单图零生成）的差异与适配边界**：PCGrad 会增加每个训练步对各任务分支分别反传梯度的计算开销（在 Qwen3.5-4B LoRA 共享参数上约线性增加 $K$ 倍反传时间）；若诊断表明保留“纯粹质量评分分支 + 冻结特征外挂诊断头”已足够，则零冲突成本更低，不必强行上全模型 PCGrad。

## 📚 BibTeX
```bibtex
@inproceedings{yu2020pcgrad,
  title={Gradient Surgery for Multi-Task Learning},
  author={Yu, Tianhe and Kumar, Saurabh and Gupta, Abhishek and Levine, Sergey and Hausman, Karol and Finn, Chelsea},
  booktitle={Advances in Neural Information Processing Systems (NeurIPS)},
  year={2020},
  eprint={2001.06782},
  archivePrefix={arXiv}
}
```
