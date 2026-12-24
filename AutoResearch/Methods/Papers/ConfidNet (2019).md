---
type: paper
title: "Addressing Failure Prediction by Learning Model Confidence"
year: 2019
venue: "NeurIPS 2019"
category: "认知不确定度与误差预测 (Epistemic & Error Prediction)"
tags:
  - failure-prediction
  - confidence
  - paper
---

# ConfidNet (2019)

> **论文标题**：*Addressing Failure Prediction by Learning Model Confidence*  
> **作者**：Charles Corbière, Nicolas Thome, Avner Bar-Hen, Matthieu Cord, Patrick Pérez  
> **发表会议/期刊**：NeurIPS 2019  
> **标识符**：arXiv:1910.04851  
> **所属模块**：M7（成对比较风险、选择性排序与校准）

## 🔗 关联笔记
- [[SelectiveNet (2019)]] — 均使用辅助置信度头，ConfidNet 无需从头重训主网络
- [[DEUP (2023)]] — 更广义的泛化误差预测框架，与 ConfidNet 均直接对准“模型是否犯错”
- [[Selective Evaluation Flaws (2024)]] — 批评仅依赖 AUPR-Error 等单边指标的评估方式

## 📎 原论文与代码链接
- **在线原文**：[Addressing Failure Prediction by Learning Model Confidence](https://arxiv.org/abs/1910.04851)
- **代码/主页**：[https://github.com/valeoai/ConfidNet](https://github.com/valeoai/ConfidNet)

## 📖 核心方法与主要发现
- **指出 MCP 的结构性盲区**：Maximum Class Probability（最大 softmax 概率）对错误样本往往给出极高置信度，无法作为失败预测的理想准则。
- **提出真实类别概率（TCP）目标**：理论证明模型赋予真实标签 $y^*$ 的概率 $\mathrm{TCP}(x, y^*) = P(\hat{Y}=y^* \mid x)$ 在错分样本上自然显著低于正确样本，是失败预测的最优代理目标。
- **辅助置信度网络 ConfidNet**：在已训练冻结的主干中间特征层上外接轻量级置信度回归头，训练其直接预测 TCP；可随后微调共享编码器层以进一步增强误差可分性。
- **失败检测定量提升**：在 CIFAR-10（VGG-16）上将 AUPR-Error 从 MCP 基线的 **45.36%** 提升至 **49.94%**，FPR@95%TPR 从 **47.50%** 降至 **44.94%**，AUROC 从 **91.53%** 升至 **92.12%**；在 CamVid（SegNet）语义分割上取得 **50.51%** AUPR-Error 与 **85.02%** AUROC。

## 🎯 对 Jev-IQA 的启示、可比口径与边界
- **可借鉴机制 / 证伪依据**：可直接启发 Jev-IQA 的“冻结主干 + 成对置信头”方案：主模型 `SingVL_S1_4B` 在分数预测上已冻结且精度高，无需破坏主任务得分，仅从其末层视觉/决策隐状态成对抽取 $(h_1, h_2)$ 训练轻量级 ConfidNet 预测成对正确率 $\hat{P}(\text{rank correct})$，以发现 $|\Delta|$ 虽大但因表征冲突/语义欺骗导致的潜在误排对。
- **训练与评测口径**：应同时汇报 AUPR-Error、FPR@95%TPR、AUROC 与 AURC/AUGRC，不可仅看单一 AUROC。
- **与 Jev-IQA（单图零生成）的差异与适配边界**：原文 TCP 目标依赖离散分类标签；迁移到连续 MOS 排序需把监督目标替换为成对指示 $\mathbb{I}[(\hat{s}_1-\hat{s}_2)(y_1-y_2) > 0]$（或 Thurstone 一致概率），且若直接用训练集特征拟合易高估训练域置信度，需用留出折特征训练。

## 📚 BibTeX
```bibtex
@inproceedings{corbiere2019addressing,
  title     = {Addressing Failure Prediction by Learning Model Confidence},
  author    = {Corbi{\`e}re, Charles and Thome, Nicolas and Bar-Hen, Avner and Cord, Matthieu and P{\'e}rez, Patrick},
  booktitle = {Advances in Neural Information Processing Systems (NeurIPS)},
  year      = {2019},
  note      = {arXiv:1910.04851}
}
```
