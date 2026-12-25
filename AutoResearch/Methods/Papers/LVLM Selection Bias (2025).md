---
type: paper
title: "Benchmarking and Mitigating MCQA Selection Bias of Large Vision-Language Models"
year: 2025
venue: "EMNLP 2025"
category: "多模态选择题偏置基准与推理去偏 (LVLM Selection Bias & Debiasing)"
tags:
  - Selection-Bias
  - LVLM
  - Logit-Debiasing
  - M3
  - paper
---

# LVLM Selection Bias (2025)

> **论文标题**：*Benchmarking and Mitigating MCQA Selection Bias of Large Vision-Language Models*  
> **作者**：Md. Atabuzzaman, Ali Asgarov, Chris Thomas  
> **发表会议/期刊**：Proceedings of the 2025 Conference on Empirical Methods in Natural Language Processing (EMNLP 2025)  
> **标识符**：arXiv:2509.16805  
> **所属模块**：M3（多模态 System-1 决策与选项偏置去偏）

## 🔗 关联笔记
- [[PriDe Selection Bias (2024)]] — 在纯文本 LLM 中定位词元先验与 PriDe 去偏；本文将其扩展至 LVLM 并刻画难度-偏置耦合规律
- [[CircularEval MMBench (2024)]] — 揭示 MLLM 在置换选项下准确率大幅回落；本文进一步按干扰项语义相似度分层剖析
- [[Selection Bias in Jev (2026)]] — 共同构成多模态结构化选择头偏置诊断与推理端校准依据

## 📎 原论文与代码链接
- **在线原文**：[Benchmarking and Mitigating MCQA Selection Bias of Large Vision-Language Models (arXiv)](https://arxiv.org/abs/2509.16805) · [ACL Anthology (EMNLP 2025)](https://aclanthology.org/2025.emnlp-main.1703/)
- **代码/主页**：[Atabuzzaman/Selection-Bias-of-LVLMs](https://github.com/Atabuzzaman/Selection-Bias-of-LVLMs)

## 📖 核心方法与主要发现
- **难度分层的 LVLM 偏置诊断**：按干扰选项与真值答案的语义相似度构建 **Easy / Medium / Hard** 三级细粒度多模态选择题基准，评测多种主流 LVLM（含 LLaVA、Qwen2-VL 等）。
- **核心实证规律（偏置随难度激增）**：LVLM 的选项位置/词元偏置（如过度偏好首选项 `'A'`）**并非静态常数，而是随任务语义难度升高而急剧放大**——当视觉证据不足以轻松区分高度相似的相邻候选（Hard 难例）时，因果 LVLM 会退化为依赖选项词元先验的捷径猜测；同时 Qwen2-VL 相比早期 LLaVA-v1.5 表现出明显更强的抗干扰与排列稳定性。
- **免训练 Logit 级自适应去偏**：提出一种无需重训的推理期纠偏方法，结合通用提示与上下文提示构建集成偏置向量，并在 logit 层面施加**置信度自适应校正（Confidence-Adaptive Correction）**，在削减位置偏置的同时显著提升 Medium/Hard 难例下的真实视觉判别准确率。

## 🎯 对 Jev-IQA 的启示、可比口径与边界
- **可借鉴机制 / 证伪依据**：完美对应 IQA 的天然属性——**画质五档相邻等级（如 `Fair` vs `Good`、`Poor` vs `Fair`）或相近失真图的 2AFC 成对比较正是典型的“细粒度高相似度 Hard 难例”**！因果 VLM 在图像质量边界模糊时会迅速暴露强选项顺序偏置，从而严重拉低有序期望分精度与正反序一致性；而前缀双向注意力（结构治本）配合置信度自适应 logit 偏置扣除（推理纠偏）可在硬边界样本上形成双重防线。
- **训练与评测口径**：原文在离散单一正确答案 MCQA 上评测准确率提升；应用于 IQA 五档连续评分时，可重点检验中等画质区间（MOS 2.0–3.5 模糊带）的逆序偏置 `Mean |s_fwd - s_rev|` 与分布熵变化。
- **与 Jev-IQA（单图零生成）的差异与适配边界**：Jev-IQA 原生即读取单步 logits 并保留完整概率分布，比生成式 LVLM 更容易直接实施自信度自适应 logit 校正，无需额外的多轮生成开销。

## 📚 BibTeX
```bibtex
@inproceedings{atabuzzaman2025lvlm,
  title     = {Benchmarking and Mitigating MCQA Selection Bias of Large Vision-Language Models},
  author    = {Atabuzzaman, Md. and Asgarov, Ali and Thomas, Chris},
  booktitle = {Proceedings of the 2025 Conference on Empirical Methods in Natural Language Processing (EMNLP)},
  year      = {2025},
  url       = {https://aclanthology.org/2025.emnlp-main.1703/}
}
```
