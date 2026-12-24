---
type: paper
title: "SCOPE: Selective Conformal Optimized Pairwise LLM Judging"
year: 2026
venue: "ICML 2026"
category: "成对比较不确定度与选择性排序 (Pairwise Risk & Selective Ranking)"
tags:
  - pairwise-comparison
  - conformal-prediction
  - selective-prediction
  - uncertainty
  - paper
---

# SCOPE (2026)

> **论文标题**：*SCOPE: Selective Conformal Optimized Pairwise LLM Judging*  
> **作者**：Sher Badshah, Ali Emami, Hassan Sajjad  
> **发表会议/期刊**：ICML 2026  
> **标识符**：arXiv:2602.13110  
> **所属模块**：M7（成对比较风险、选择性排序与校准）

## 🔗 关联笔记
- [[Selective Classification (2017)]] — 将选择性风险控制与保形校准引入成对比较裁判
- [[Conformal Poset Prediction (2026)]] — 均以有限样本风险保证形式对模糊成对比较实施弃权
- [[SingVL S1 (2026)]] — 对比前缀双向注意力与双向位置置换在抑制顺序偏置上的异同

## 📎 原论文与代码链接
- **在线原文**：[SCOPE: Selective Conformal Optimized Pairwise LLM Judging](https://arxiv.org/abs/2602.13110)
- **代码/主页**：待核实

## 📖 核心方法与主要发现
- **成对评估中的系统性偏置与过自信**：LLM 作为成对比较裁判时常受**位置偏置（Position Bias）**与概率过自信困扰，简单阈值的置信度排序会悄然污染基准测试并浪费大量有效覆盖率。
- **双向偏好熵（Bidirectional Preference Entropy, BPE）**：同时在 $(A, B)$ 与 $(B, A)$ 两种展示顺序下查询成对偏好概率并做顺序无关聚合，将剥离位置偏置后的聚合分布熵作为核心不确定度信号。
- **选择性保形风险控制（SCOPE）**：基于选择性保形预测标定接受阈值，在可交换性假设下保证**未弃权成对判断中的误判率严格低于目标风险 $\alpha$**。
- **高覆盖率下的显著实证收益**：在 MT-Bench、RewardBench 与 Chatbot Arena 上，设定目标风险 $\alpha=0.10$ 时，SCOPE 将实证误判率稳定控制在 **0.097–0.099**；在 RewardBench 上覆盖率达 **0.89（Qwen-14B）** 与 **0.98（Qwen-32B）**，在相同风险约束下接受的判断数量比普通基线高出最高 **2.4 倍**。

## 🎯 对 Jev-IQA 的启示、可比口径与边界
- **可借鉴机制 / 证伪依据**：这是 **击败单边分差 $|\Delta|$ 的顶级灵感源之一**！对两张独立打分的图像，只看 $|\hat{s}_1 - \hat{s}_2|$ 完全丢失了模型面对特定图像时的内部 logits 熵、跨维度一致性与双向比较一致性：
  1. 在单图独立打分设置下，可引入 **质量分布香农熵 / 软概率信息散度**（类似 BPE 的分布不确定度度量）与**子维度一致性冲突度**；
  2. 对单图初筛落在不确定区间的少数困难对，可触发轻量级 **双图对称比较（System-1 双向 $(I_1,I_2)/(I_2,I_1)$ 2AFC 前向）**，用“双向偏好熵 + 单图分差反转冲突”构成强级联风险信号，不仅无须生成任何 CoT token，还能精准捕捉独立打分误排对！
- **训练与评测口径**：直接对接保形风险控制（target FDR $\alpha \in \{0.05, 0.10\}$ 下的经验误排率与实得覆盖率 Coverage）。
- **与 Jev-IQA（单图零生成）的差异与适配边界**：SCOPE 原生针对输入两段文本的成对判别式裁判，若严格限制“两图完全独立单前向”，则无法直接计算双向序置换熵，只能先以分布间距离/表征不确定度初筛，或仅对高风险候选对升级调用双图对称前向。

## 📚 BibTeX
```bibtex
@inproceedings{badshah2026scope,
  title     = {{SCOPE}: Selective Conformal Optimized Pairwise {LLM} Judging},
  author    = {Badshah, Sher and Emami, Ali and Sajjad, Hassan},
  booktitle = {Proceedings of the 43rd International Conference on Machine Learning (ICML)},
  year      = {2026},
  note      = {arXiv:2602.13110}
}
```
