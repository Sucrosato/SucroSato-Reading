---
type: paper
title: "Releasing the Inner Jev: A Simple Recipe for Open Decision Models"
year: 2026
venue: "arXiv 2026"
category: "开源复现与原生架构 (Open-Weight Recipes & Native Architectures)"
tags:
  - Jev
  - paper
  - Jev-Architecture
  - milestone
---

# Releasing the Inner Jev (2026)

> **论文标题**：*Releasing the Inner Jev: A Simple Recipe for Open Decision Models*  
> **作者**：Jonathan Geuter, Andrew Cheng, David Alvarez-Melis (Harvard University / Kempner Institute)  
> **发表会议/期刊**：arXiv 2026 (2610.17205)  
> **所属脉络阶段**：开源复现与原生架构 (Open-Weight Recipes & Native Architectures)

## 🔗 前置知识
- [[System One 决策模型与类型化原语]] — 开源复现商业 Jev 并构建开源决策模型家族 Jeff、数据集 DecisionBank 与评测平台 OpenDecisions
- [[LLM-as-Jev (2026)]] — 同样证明指令微调开源骨干（Gemma、Qwen）天然蕴含强 System One 决策能力

## 📎 原论文与代码链接
- **原论文 PDF（本地）**：[2026_Geuter_Releasing-the-Inner-Jev.pdf](file:///E:/work/Papers/2026_Geuter_Releasing-the-Inner-Jev.pdf)
- **在线原文链接**：[Releasing the Inner Jev: A Simple Recipe for Open Decision Models](https://arxiv.org/abs/2610.17205)
- **GitHub 代码仓库**：[https://github.com/j-geuter/Jeff](https://github.com/j-geuter/Jeff)

## 📖 论文核心内容简述
**Releasing the Inner Jev**（开源模型家族 **Jeff**）用极其简洁的实验破除了“System One 决策模型需要神秘专有架构”的迷思：对现成的开源指令微调模型（如 Gemma 4、Qwen 系列），仅在输入末位直接读取选项字母（A/B/C 等）的词元 logits，或者在公开决策数据集 **DecisionBank** 上做轻量级 LoRA 监督微调，就能在准确率和概率校准度（ECE/NLL）上追平甚至反超闭源 Jev；配套开源的 **OpenDecisions** 评测体系与服务框架为在 IQA 等视觉垂域快速复现开源 Jev 基线提供了开箱即用的工具链。
