---
type: paper
title: "NumericJev: Jev-like LLM Numerical Decoding with Multiway Decision Trees"
year: 2026
venue: "arXiv 2026"
category: "开源复现与原生架构 (Open-Weight Recipes & Native Architectures)"
tags:
  - Jev
  - paper
  - Jev-Architecture
  - Jev-QA
---

# NumericJev (2026)

> **论文标题**：*NumericJev: Jev-like LLM Numerical Decoding with Multiway Decision Trees*  
> **作者**：Weiwei Ye, Hangchen Liu, Renhe Jiang (The University of Tokyo)  
> **发表会议/期刊**：arXiv 2026 (2609.28587)  
> **所属脉络阶段**：开源复现与原生架构 (Open-Weight Recipes & Native Architectures)

## 🔗 前置知识
- [[System One 决策模型与类型化原语]] — 将离散多选概率读出接口扩展至高精度连续数值预测任务
- [[Q-Align (2024)]] — 针对五档离散等级打分存在量化分辨率瓶颈的问题，提供无需额外回归头的细粒度连续解码思路
- [[DeQA-Score (2025)]] — 与高斯软分布回归形成对照：前者改训练标签分布，NumericJev 改推理端多叉区间解码

## 📎 原论文与代码链接
- **原论文 PDF（本地）**：[2026_Ye_NumericJev.pdf](file:///E:/work/Papers/2026_Ye_NumericJev.pdf)
- **在线原文链接**：[NumericJev: Jev-like LLM Numerical Decoding with Multiway Decision Trees](https://arxiv.org/abs/2609.28587)
- **GitHub 代码仓库**：[https://github.com/Bring-AI/jev-numeric](https://github.com/Bring-AI/jev-numeric)

## 📖 论文核心内容简述
标准类 Jev 模型擅长离散分类却难以直接输出高精度连续实数，而外接刚性回归头（如 Beta 或样条头）往往跨任务泛化不佳。**NumericJev** 提出一种**免训练的多叉决策树数值解码算法**：在推理期将连续数值范围逐层划分为多个子区间，每一层直接调用 Jev 风格离散概率读出定位高概率子区间并递归细化，既保留了通用模型的零样本泛化能力，又能任意控制数值分辨率。这一思路对于破解 IQA 连续 MOS 分数回归中的“粗粒度分档量化误差”问题极具参考价值。
