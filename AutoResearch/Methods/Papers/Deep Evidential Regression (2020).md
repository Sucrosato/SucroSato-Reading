---
type: paper
title: "Deep Evidential Regression"
year: 2020
venue: "NeurIPS 2020"
category: "认知与偶然不确定度分解 (Aleatoric & Epistemic)"
tags:
  - evidential-learning
  - regression
  - uncertainty
  - paper
---

# Deep Evidential Regression (2020)

> **论文标题**：*Deep Evidential Regression*  
> **作者**：Alexander Amini, Wilko Schwarting, Ava Soleimany, Daniela Rus  
> **发表会议/期刊**：NeurIPS 2020  
> **标识符**：arXiv:1910.02600  
> **所属模块**：M7（成对比较风险、选择性排序与校准）

## 🔗 关联笔记
- [[Heteroscedastic Uncertainty (2017)]] — 从需要多次采样的 MC-Dropout 进化到单次前向解析解耦双不确定度
- [[DEUP (2023)]] — 对证据回归在模型失配时的局限提供补充视角
- [[SingVL S1 (2026)]] — System-1 单前向约束下理想的回归不确定度替代方案候选

## 📎 原论文与代码链接
- **在线原文**：[Deep Evidential Regression](https://arxiv.org/abs/1910.02600)
- **代码/主页**：[https://github.com/aamini/evidential-deep-learning](https://github.com/aamini/evidential-deep-learning)

## 📖 核心方法与主要发现
- **单前向二阶分布建模**：在连续高斯似然 $(\mu, \sigma^2)$ 之上放置共轭的 **Normal-Inverse-Gamma (NIG)** 先验，让确定性网络单次前向直接输出 4 个参数 $(\gamma, \nu, \alpha, \beta)$。
- **解析解耦双不确定度**：偶然不确定度由 $\mathbb{E}[\sigma^2] = \frac{\beta}{\alpha-1}$ 给出，认知不确定度由 $\mathrm{Var}[\mu] = \frac{\beta}{\nu(\alpha-1)}$ 给出，无需 OOD 样本训练与推理期多次采样。
- **证据正则项防虚假高置信**：损失函数由 NIG 边际似然（Student-t 负对数似然）与惩罚高误差高证据项 $|y-\gamma|(2\nu+\alpha)$ 构成，抑制模型在未见域输出虚高证据。
- **校准误差优势**：在 NYU Depth v2 单目深度估计任务上，其不确定度校准误差达到 **0.033**，优于 Deep Ensembles（**0.048**）与 Spatial Dropout（**0.126**）。

## 🎯 对 Jev-IQA 的启示、可比口径与边界
- **可借鉴机制 / 证伪依据**：完全契合 Jev-IQA System-1 单次前向（`output_tokens = 0`）约束——可将 `SingVL_S1_4B` 的标量回归头替换为轻量 4 参数 NIG 证据头，从而在不增加推理采样的情况下同时得到偶然方差与认知证据数 $\nu$；在成对比较中，如果两张图的 $\nu$ 都很低（跨域未见失真），即使 $|\Delta|$ 不小也应判定高误排风险。
- **训练与评测口径**：需严格监控证据正则超参，防止网络通过推高 $\alpha, \beta$ 人为膨胀认知分母（后续文献曾指出 NIG 在梯度上的“证据坍缩”陷阱，需与基线实证对比）。
- **与 Jev-IQA（单图零生成）的差异与适配边界**：原生面向连续标量 $y\in\mathbb{R}$；在 Jev-IQA 中若采用 10 档离散软分布而非连续高斯，则对应 Dirichlet-Categorical 证据分类，与 NIG 证据回归可做对照消融。

## 📚 BibTeX
```bibtex
@inproceedings{amini2020deep,
  title     = {Deep Evidential Regression},
  author    = {Amini, Alexander and Schwarting, Wilko and Soleimany, Ava and Rus, Daniela},
  booktitle = {Advances in Neural Information Processing Systems (NeurIPS)},
  year      = {2020},
  note      = {arXiv:1910.02600}
}
```
