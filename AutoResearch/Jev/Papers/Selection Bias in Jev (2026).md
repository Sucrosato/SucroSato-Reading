---
type: paper
title: "Understanding Jev-Style System One Models: Does Structure Reduce Selection Bias?"
year: 2026
venue: "arXiv 2026"
category: "偏置、一致性与安全鲁棒性 (Bias, Coherence & Adversarial Robustness)"
tags:
  - Jev
  - paper
  - Jev-Robustness
---

# Selection Bias in Jev (2026)

> **论文标题**：*Understanding Jev-Style System One Models: Does Structure Reduce Selection Bias?*  
> **作者**：Mingyang Song, Mao Zheng, Zhiyuan Ma, Xinpeng Zhou (Tencent)  
> **发表会议/期刊**：arXiv 2026 (2610.35826)  
> **所属脉络阶段**：偏置、一致性与安全鲁棒性 (Bias, Coherence & Adversarial Robustness)

## 🔗 前置知识
- [[决策偏置、一致性与对抗鲁棒性]] — 系统检验结构化类型输出是否真正缓解了传统 LLM 的选项顺序/位置选择偏差
- [[Type-Safe Is Not Error-Free (2026)]] — 共同揭示约束决策模型在提示词呈现形式变化下的隐性系统偏置
- [[Jeva (2026)]] — 对比实证发现的位置偏差现象与原生排列不变性架构的治本方案

## 📎 原论文与代码链接
- **原论文 PDF（本地）**：[2026_Song_Selection-Bias-in-Jev.pdf](file:///E:/work/Papers/2026_Song_Selection-Bias-in-Jev.pdf)
- **在线原文链接**：[Understanding Jev-Style System One Models: Does Structure Reduce Selection Bias?](https://arxiv.org/abs/2610.35826)
- **官方项目主页 / 代码资源**：[https://arxiv.org/abs/2610.35826](https://arxiv.org/abs/2610.35826)

## 📖 论文核心内容简述
生成式大模型在多选题与成对比较中普遍存在显著的**选项位置偏差（Selection / Position Bias）**，那么改用 Jev 风格的结构化概率输出是否就能自动消除这一顽疾？**Understanding Jev-Style System One Models** 在打乱候选项呈现顺序的受控实验下，对多版本 Jev 与开源复现模型进行了系统评测，揭示了结构化决策头仍会残余特定顺序与标签偏好。在 **IQA 成对比较（Pairwise IQA）** 与有序分档打分任务中，该文的顺序置换评测协议可直接用作标准鲁棒性检查项。
