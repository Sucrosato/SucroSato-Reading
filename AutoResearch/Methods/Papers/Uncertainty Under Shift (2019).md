---
type: paper
title: "Can You Trust Your Model's Uncertainty? Evaluating Predictive Uncertainty Under Dataset Shift"
year: 2019
venue: "NeurIPS 2019"
category: "置信度校准与分布外退化 (Calibration & Shift)"
tags:
  - calibration
  - ood
  - uncertainty
  - paper
---

# Uncertainty Under Shift (2019)

> **论文标题**：*Can You Trust Your Model's Uncertainty? Evaluating Predictive Uncertainty Under Dataset Shift*  
> **作者**：Yaniv Ovadia, Emily Fertig, Jie Ren, Zachary Nado, D. Sculley, Sebastian Nowozin, Joshua V. Dillon, Balaji Lakshminarayanan, Jasper Snoek  
> **发表会议/期刊**：NeurIPS 2019  
> **标识符**：arXiv:1906.02530  
> **所属模块**：M7（成对比较风险、选择性排序与校准）

## 🔗 关联笔记
- [[Temperature Scaling (2017)]] — 证明源域验证集拟合的温度缩放在 Covariate Shift 下迅速退化
- [[DEUP (2023)]] — 进一步从超额风险角度建模分布外认知不确定度
- [[Conformal NR-IQA (2026)]] — 在 IQA 领域通过似然比加权应对分布偏移

## 📎 原论文与代码链接
- **在线原文**：[Can You Trust Your Model's Uncertainty? Evaluating Predictive Uncertainty Under Dataset Shift](https://arxiv.org/abs/1906.02530)
- **代码/主页**：[https://github.com/google-research/uncertainty-baselines](https://github.com/google-research/uncertainty-baselines)

## 📖 核心方法与主要发现
- **首个大规模分布偏移不确定度基准**：在 CIFAR-10-C、ImageNet-C 等逐级加噪损坏（Covariate Shift）与 OOD 数据集上，系统评测 Vanilla Softmax、Temperature Scaling、MC-Dropout、SVI 与 Deep Ensembles。
- **后处理校准在偏移下全面失效**：Temperature Scaling 虽在同分布下 ECE 优异，但随着偏移强度增加，其校准迅速崩塌（CIFAR-10-C 中位数 ECE 达 **0.113**、75 分位达 **0.149**，反超 Vanilla 的 0.097 / 0.135），说明源域后处理校准不能保证跨域可靠性。
- **Deep Ensembles 鲁棒性领先**：在 CIFAR-10-C 上 Deep Ensembles 的 Brier Score（25/50/75 分位 **0.165 / 0.299 / 0.572**）全面优于 Vanilla（0.243 / 0.425 / 0.747）、Temperature Scaling（0.227 / 0.392 / 0.670）与 Dropout（0.215 / 0.349 / 0.633）。
- **准确率与校准同步检验的必要性**：在偏移下模型倾向于对错误预测保持高置信度，仅看同域验证集指标会产生严重误导。

## 🎯 对 Jev-IQA 的启示、可比口径与边界
- **可借鉴机制 / 证伪依据**：完美解释 D6 现象（KonIQ 源域错误率 2.1%、源域校准器在 external-5 仍预测 2.16%，而真实错误率达 42.3%）。同时证明：跨库环境下必须用相对风险排序（如 `AUROC` / `AURC` / `AUGRC`）或目标域无监督偏移感知特征（而非静态源域概率校准器）。
- **训练与评测口径**：跨库评估强制按域偏移强度/外库子集分层报告，不能把 KonIQ 校准器直接带入 external-5 当作绝对概率真值。
- **与 Jev-IQA（单图零生成）的差异与适配边界**：Jev-IQA 受单前向预算限制无法部署多模型 Deep Ensembles；可探索单模型内部的异质特征/表征距（如局部质量向量余弦相似度、OOD 隐空间距离、双向位置熵等）替代多模型集成。

## 📚 BibTeX
```bibtex
@inproceedings{ovadia2019trust,
  title     = {Can You Trust Your Model's Uncertainty? Evaluating Predictive Uncertainty Under Dataset Shift},
  author    = {Ovadia, Yaniv and Fertig, Emily and Ren, Jie and Nado, Zachary and Sculley, D. and Nowozin, Sebastian and Dillon, Joshua V. and Lakshminarayanan, Balaji and Snoek, Jasper},
  booktitle = {Advances in Neural Information Processing Systems (NeurIPS)},
  year      = {2019},
  note      = {arXiv:1906.02530}
}
```
