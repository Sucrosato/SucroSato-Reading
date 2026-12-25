---
type: paper
title: "Selective Classification for Deep Neural Networks"
year: 2017
venue: "NeurIPS 2017"
category: "选择性预测与拒绝选项 (Selective Prediction)"
tags:
  - selective-prediction
  - uncertainty
  - paper
---

# Selective Classification (2017)

> **论文标题**：*Selective Classification for Deep Neural Networks*  
> **作者**：Yonatan Geifman, Ran El-Yaniv  
> **发表会议/期刊**：NeurIPS 2017  
> **标识符**：arXiv:1705.08500  
> **所属模块**：M7（成对比较风险、选择性排序与校准）

## 🔗 关联笔记
- [[SelectiveNet (2019)]] — 从后处理置信度阈值推进到端到端联合训练选择头
- [[Selective Evaluation Flaws (2024)]] — 指出其沿用的 RC 曲线与 AURC 指标存在评测缺陷并提出 AUGRC
- [[SCOPE (2026)]] — 将选择性预测风险控制扩展到成对 LLM 比较

## 📎 原论文与代码链接
- **在线原文**：[Selective Classification for Deep Neural Networks](https://arxiv.org/abs/1705.08500)
- **代码/主页**：[https://github.com/geifmany/selective_deep_learning](https://github.com/geifmany/selective_deep_learning)

## 📖 核心方法与主要发现
- **建立深度选择性预测框架**：定义选择性分类器 $(f, g)$，其中 $f$ 为预测器、$g$ 为二值选择函数，形式化 **Coverage（覆盖率）** 与 **Selective Risk（覆盖集上的平均错误率）** 的权衡关系及 Risk-Coverage（RC）曲线。
- **高概率风险保证（Selective Risk Guarantee）**：提出基于验证集标定的阈值选择算法，给定目标风险上限 $r^*$ 与置信水平 $1-\delta$，对已训练模型实现有限样本高概率风险保证。
- **Max Softmax Response（MSR）强基线**：在标准 CNN 上，直接对最大 softmax 概率设置阈值在多项视觉任务上优于当时复杂的 MC-Dropout 不确定度估计；在 ImageNet 上以 **99.9%** 置信度保证 **2%** Top-5 错误率时仍可保留约 **60%** 覆盖率。

## 🎯 对 Jev-IQA 的启示、可比口径与边界
- **可借鉴机制 / 证伪依据**：为 Jev-IQA 成对比较拒答提供经典范式——将“成对得分差 $|\Delta|$”视为等价于二分类置信边界的 Vanilla MSR 基线，任何新风险信号（如分布重合度、局部一致度、注意力熵）必须在**同覆盖率下的选择性误排率（Selective Risk）**上显著击败 $|\Delta|$。
- **训练与评测口径**：应报告固定覆盖率工作点（如 $c \in \{0.5, 0.7, 0.8, 0.9\}$）的误排率与全域积分指标（RC 曲线 / AURC / AUGRC）。
- **与 Jev-IQA（单图零生成）的差异与适配边界**：本文保证依赖源域与测试域同分布（i.i.d.），在跨域 IQA 中单用源域阈值无法守住 $r^*$，但作为选择性排序信号基准完全适配。

## 📚 BibTeX
```bibtex
@inproceedings{geifman2017selective,
  title     = {Selective Classification for Deep Neural Networks},
  author    = {Geifman, Yonatan and El-Yaniv, Ran},
  booktitle = {Advances in Neural Information Processing Systems (NeurIPS)},
  year      = {2017},
  note      = {arXiv:1705.08500}
}
```
