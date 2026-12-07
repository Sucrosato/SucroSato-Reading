---
type: paper
title: "VGIQA: Fine-Grained Image Quality Assessment with Visual Grounding Rewards"
year: 2026
venue: "arXiv 2026"
category: "视觉强化学习与智能体前沿 (Visual RL & Agentic IQA)"
tags:
  - IQA
  - paper
  - MLLM-IQA
  - RL-Agentic-IQA
  - Spatial-IQA
---

# VGIQA (2026)

> **论文标题**：*VGIQA: Fine-Grained Image Quality Assessment with Visual Grounding Rewards*  
> **作者**：Weichang Wang, Liyu Chen, Shuyue Guan, Jie Hu, Fei Gao, Wei Li, Nannan Wang  
> **发表会议/期刊**：arXiv 2026 (2610.37186)  
> **所属脉络阶段**：视觉强化学习与智能体前沿 (Visual RL & Agentic IQA)

## 🔗 前置知识
- [[视觉强化学习与推理（RLVR与GRPO）]] — 将视觉定位（Visual Grounding）奖励引入强化学习框架，克服 MLLM 仅能给出整图粗略分数的局限
- [[Q-Ground (2024)]] — 从监督式局部退化掩码预测迈向强化学习驱动的细粒度局部质量定位与推理
- [[Q-Insight (2025)]] — 延续视觉强化学习路线，配套构建面向细粒度局部质量评估的基准数据集 VGSR-2K

## 📎 原论文与代码链接
- **原论文 PDF（本地）**：[2026_Wang_VGIQA.pdf](file:///E:/work/Papers/2026_Wang_VGIQA.pdf)
- **在线原文链接**：[VGIQA: Fine-Grained Image Quality Assessment with Visual Grounding Rewards](https://arxiv.org/abs/2610.37186)
- **官方项目主页 / 代码资源**：[https://arxiv.org/abs/2610.37186](https://arxiv.org/abs/2610.37186)

## 📖 论文核心内容简述
现有多数 MLLM-IQA 模型局限于整图级别的全局打分，难以精准定位“画面哪个局部出了什么质量问题”。**VGIQA** 提出基于**视觉定位奖励（Visual Grounding Rewards）**的两阶段训练范式，将局部区域质量评估奖励直接嵌入强化学习优化过程，并配套提出专门评测细粒度局部画质定位的数据集 **VGSR-2K**，使模型能够同时完成精准的空间缺陷定位与细粒度质量推理。该工作既可作为慢思考细粒度 IQA 对照基线，也为评估多维局部-全局一致性提供重要参考。
