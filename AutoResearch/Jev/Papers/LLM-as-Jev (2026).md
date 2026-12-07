---
type: paper
title: "LLM-as-Jev: LLMs Are Already Jev-Style Decision Models — When and How to Fine-Tune Them"
year: 2026
venue: "arXiv 2026"
category: "开源复现与原生架构 (Open-Weight Recipes & Native Architectures)"
tags:
  - Jev
  - paper
  - Jev-Architecture
  - milestone
---

# LLM-as-Jev (2026)

> **论文标题**：*LLM-as-Jev: LLMs Are Already Jev-Style Decision Models — When and How to Fine-Tune Them*  
> **作者**：Yinheng Li, Justin Wagle (Microsoft)  
> **发表会议/期刊**：arXiv 2026 (2610.02076)  
> **所属脉络阶段**：开源复现与原生架构 (Open-Weight Recipes & Native Architectures)

## 🔗 前置知识
- [[System One 决策模型与类型化原语]] — 论证通用开源自回归 LLM 无需重训专用闭源权重即可原生作为 Jev 风格决策模型使用
- [[概率校准与置信度路由（Calibration与Escalation）]] — 提出树分解列表级损失与 KL 散度锚定微调，兼顾高决策校准度与通用语言能力保持
- [[Q-Align (2024)]] — 与 MLLM-IQA 读取离散等级词 logits 类似，进一步给出何时该零样本推理、何时该带锚定微调的系统准则

## 📎 原论文与代码链接
- **原论文 PDF（本地）**：[2026_Li_LLM-as-Jev.pdf](file:///E:/work/Papers/2026_Li_LLM-as-Jev.pdf)
- **在线原文链接**：[LLM-as-Jev: LLMs Are Already Jev-Style Decision Models — When and How to Fine-Tune Them](https://arxiv.org/abs/2610.02076)
- **GitHub 代码仓库**：[https://github.com/Athe-kunal/decision-models](https://github.com/Athe-kunal/decision-models)

## 📖 论文核心内容简述
面对闭源 Jev 的黑盒壁垒，**LLM-as-Jev**（提出 **LLM2Jev** 框架）系统回答了“开源通用 LLM 何时以及如何转化为 Jev 决策模型”：在架构保持（architecture-preserving）设定下，直接从 next-token 概率读出括号标识符上的分布即可在多数任务上实现无需训练的决策推理，并可兼容多模态输入与测试时短推理（Thinking Jev）；当需要领域微调时，论文提出树分解列表级损失配合 **KL 散度锚定正则（KL anchor）**，在大幅提升决策精度与校准度的同时避免灾难性遗忘与对话能力退化，非常适合迁移到保留通用视觉理解的 IQA 微调流程中。
