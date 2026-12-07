---
type: paper
title: "Do System One Decisions Add Up? A Study of Probabilistic Coherence"
year: 2026
venue: "arXiv 2026"
category: "偏置、一致性与安全鲁棒性 (Bias, Coherence & Adversarial Robustness)"
tags:
  - Jev
  - paper
  - Jev-Robustness
---

# Probabilistic Coherence in System One (2026)

> **论文标题**：*Do System One Decisions Add Up? A Study of Probabilistic Coherence*  
> **作者**：Saman Sarker Joy  
> **发表会议/期刊**：arXiv 2026 (2609.33971)  
> **所属脉络阶段**：偏置、一致性与安全鲁棒性 (Bias, Coherence & Adversarial Robustness)

## 🔗 前置知识
- [[决策偏置、一致性与对抗鲁棒性]] — 检验复杂判断被拆解为若干独立 System One 子决策时是否满足概率一致性
- [[概率校准与置信度路由（Calibration与Escalation）]] — 指出单题边际校准良好并不自动等价于多题联合逻辑与概率加总一致
- [[共享视觉前缀与并行决策分支]] — 对多维并行 IQA 至关重要：并行预测的“局部失真属性”与“总体画质 MOS”是否自洽

## 📎 原论文与代码链接
- **原论文 PDF（本地）**：[2026_Joy_Probabilistic-Coherence-System-One.pdf](file:///E:/work/Papers/2026_Joy_Probabilistic-Coherence-System-One.pdf)
- **在线原文链接**：[Do System One Decisions Add Up? A Study of Probabilistic Coherence](https://arxiv.org/abs/2609.33971)
- **官方项目主页 / 代码资源**：[https://arxiv.org/abs/2609.33971](https://arxiv.org/abs/2609.33971)

## 📖 论文核心内容简述
由于 System One 决策模型通常将复杂评估拆分成多个相互独立的单次前向查询，一个核心理论问题浮现：**这些分开预测的概率“加起来对得上吗”？** **Do System One Decisions Add Up?** 系统评测了 Jev 及其相关检查点在复合逻辑与分解决策上的**概率连贯性（Probabilistic Coherence）**，发现模型在子问题间容易出现概率违背公理的矛盾。在 Jev + IQA 多维度并行评估中，可借鉴该文指标定量检验“清晰度/噪点/伪影等局部子判断”与“总体画质评分”之间的内在自洽性。
