---
type: paper
title: "Conformal Poset Prediction for Label Ranking"
year: 2026
venue: "COPA 2026 (PMLR Vol. 329)"
category: "成对比较不确定度与选择性排序 (Pairwise Risk & Selective Ranking)"
tags:
  - conformal-prediction
  - label-ranking
  - partial-order
  - paper
---

# Conformal Poset Prediction (2026)

> **论文标题**：*Conformal Poset Prediction for Label Ranking*  
> **作者**：Yusuf Sale, Eyke Hüllermeier  
> **发表会议/期刊**：COPA 2026 (PMLR Vol. 329, pp. 1093–1095)  
> **标识符**：PMLR v329 / COPA 2026  
> **所属模块**：M7（成对比较风险、选择性排序与校准）

## 🔗 关联笔记
- [[SCOPE (2026)]] — 成对 LLM 裁判保形弃权；本文将其形式化为严格偏序（Poset）集合预测
- [[Conformal NR-IQA (2026)]] — 将保形预测引入无参考图像质量评估区间构造
- [[Selective Evaluation Flaws (2024)]] — 与部分排序中的覆盖率-精确度权衡密切相通

## 📎 原论文与代码链接
- **在线原文**：[Proceedings of Machine Learning Research Vol. 329 (COPA 2026)](https://proceedings.mlr.press/v329/)
- **代码/主页**：待核实

## 📖 核心方法与主要发现
- **全序点预测的不确定度遮蔽**：传统排序模型被迫输出唯一全排列（Total Order），把“高把握的前后名次”与“极度模糊的相邻项”一视同仁，掩盖局部排序不确定度。
- **保形偏序预测（Conformal Poset Prediction）**：不再强迫给出全序，而是输出一个**严格偏序集（Strict Partial Order / Poset）**——仅断言置信度足够高的成对偏序关系 $(y_i \succ y_j)$，而将模糊不清的相邻对显式留作“不可比较（Incomparable / Abstain）”。
- **有限样本无分布保证**：利用保形预测校准偏序断言阈值，在有限样本下提供无分布假定的覆盖保障，使预测偏序中的所有被断言成对关系以用户指定概率 $1-\alpha$ 同时成立。

## 🎯 对 Jev-IQA 的启示、可比口径与边界
- **可借鉴机制 / 证伪依据**：为 Jev-IQA 的**成对比较拒答**提供优雅的集合输出语义——当比较同一场景的多版本重建/增强图像时，系统不必强行排出“谁一定更好”，而是输出带统计覆盖保证的质量**偏序图（Poset / Hasse 图）**：分差/风险安全跨越保形阈值的输出有向边 $I_a \succ I_b$，落在不明确风险带内的同级竞品保留为“等价/待复核（不可比较）”，必要时仅把不可比较边路由给 System-2（如 `Tool-IQA` / `IQA-T1`）。
- **训练与评测口径**：采用偏序精确率（Precision of asserted pairs）、弃权率 / 完整性（Completeness / Coverage of pairs）与保形覆盖有效率（Empirical Coverage $\ge 1-\alpha$）。
- **与 Jev-IQA（单图零生成）的差异与适配边界**：偏序构造只依赖成对风险评分与校准集分位数，对单图零生成 `SingVL_S1_4B` 零侵入；需注意跨库偏移下可交换性假定破坏，应借鉴 [[Conformal NR-IQA (2026)]] 的分组校准或密度比加权。

## 📚 BibTeX
```bibtex
@inproceedings{sale2026conformal,
  title     = {Conformal Poset Prediction for Label Ranking},
  author    = {Sale, Yusuf and H{\"u}llermeier, Eyke},
  booktitle = {Proceedings of the Fifteenth Symposium on Conformal and Probabilistic Prediction with Applications (COPA), PMLR},
  volume    = {329},
  pages     = {1093--1095},
  year      = {2026}
}
```
