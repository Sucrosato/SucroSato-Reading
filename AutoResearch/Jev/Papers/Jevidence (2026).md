---
type: paper
title: "Jevidence: Evidence for System One Model Decisions"
year: 2026
venue: "arXiv 2026"
category: "偏置、一致性与安全鲁棒性 (Bias, Coherence & Adversarial Robustness)"
tags:
  - Jev
  - paper
  - Jev-Robustness
  - Jev-Architecture
---

# Jevidence (2026)

> **论文标题**：*Jevidence: Evidence for System One Model Decisions*  
> **作者**：Andrew Cheng, Jonathan Geuter, David Alvarez-Melis, Adityanarayanan Radhakrishnan (Harvard / Kempner Institute / MSR / MIT)  
> **发表会议/期刊**：arXiv 2026 (2611.36493)  
> **所属脉络阶段**：偏置、一致性与安全鲁棒性 (Bias, Coherence & Adversarial Robustness)

## 🔗 前置知识
- [[Releasing the Inner Jev (2026)]] — 同团队延续开源 System One 路线，补齐单次前向决策缺乏可解释证据引用的关键短板
- [[决策偏置、一致性与对抗鲁棒性]] — 以极低延迟代价提供可验证的输入归因，避免快思考决策成为完全不可审计的黑盒
- [[Q-Ground (2024)]] — 在视觉 IQA 中可借鉴其注意力线性探针思想，以极低开销从单次前向中提取局部退化区域证据图

## 📎 原论文与代码链接
- **原论文 PDF（本地）**：[2026_Cheng_Jevidence.pdf](file:///E:/work/Papers/2026_Cheng_Jevidence.pdf)
- **在线原文链接**：[Jevidence: Evidence for System One Model Decisions](https://arxiv.org/abs/2611.36493)
- **官方项目主页 / 代码资源**：[https://arxiv.org/abs/2611.36493](https://arxiv.org/abs/2611.36493)

## 📖 论文核心内容简述
System One 决策模型因跳过自由文本生成而速度极快，但也因此失去了 CoT 式的可解释依据。**Jevidence** 提出一种极为轻量的单次前向证据归因方法：无需人工标注的证据真值，直接在模型内部注意力特征上训练**线性探针（Linear Probe）**，用以预测各输入片段的留一法（Leave-One-Out, LOO）归因分数。在 Gemma 系 System One 模型与 7 个数据集上，该方法仅增加 **2%～7%** 的推理延迟就取得了 SOTA 证据检索效果。迁移至 **Visual-Jev + IQA** 时，有望实现“毫秒级打分 + 同步热力图/视觉证据归因”。
