---
type: paper
title: "Tool-IQA: Augmenting Image Quality Assessment with Simple Tools"
year: 2026
venue: "NeurIPS 2026"
category: "视觉强化学习与智能体前沿 (Visual RL & Agentic IQA)"
tags:
  - IQA
  - paper
  - MLLM-IQA
  - RL-Agentic-IQA
  - milestone
---

# Tool-IQA (2026)

> **论文标题**：*Tool-IQA: Augmenting Image Quality Assessment with Simple Tools*  
> **作者**：Guanyi Qin, Junjie Zhang, Chunming He, Yibing Fu, Jie Liang, Tianhe Wu, Lei Zhang  
> **发表会议/期刊**：NeurIPS 2026  
> **所属脉络阶段**：视觉强化学习与智能体前沿 (Visual RL & Agentic IQA)

## 🔗 前置知识
- [[视觉强化学习与推理（RLVR与GRPO）]] — 采用批次感知奖励训练策略，将 VLM 的被动单次打分升级为动态交互式工具检视流程
- [[AgenticIQA (2026)]] — 聚焦轻量、直观的视觉视图操作工具（放大镜与 Gamma 校正器）暴露肉眼/全局视角难察觉的局部与暗部伪影
- [[IQA-T1 (2026)]] — 同属 2026 年工具增强型慢思考（System Two）IQA 标杆，可与高速 [[Visual Jev (2026)]] 构成快慢双系统级联

## 📎 原论文与代码链接
- **原论文 PDF（本地）**：[2026_Qin_Tool-IQA.pdf](file:///E:/work/Papers/2026_Qin_Tool-IQA.pdf)
- **在线原文链接**：[Tool-IQA: Augmenting Image Quality Assessment with Simple Tools](https://arxiv.org/abs/2606.16082)
- **GitHub 代码仓库**：[https://github.com/narthchin/Tool-IQA](https://github.com/narthchin/Tool-IQA)

## 📖 论文核心内容简述
传统 VLM-IQA 依赖对整张压缩图像的静态“一眼打分”，容易漏掉高频局部伪影或暗部噪声。**Tool-IQA** 模拟人类画质评审员的真实操作习惯，将 IQA 重构为**动态工具检视工作流**：为视觉语言模型配备简洁高效的视图操作工具——**放大镜（Magnifier）**用于局部细节特写、**Gamma 校正器（Gamma Corrector）**用于拉亮暗部以暴露隐藏失真与压缩块效应，并设计批次感知奖励训练策略优化工具调用与打分协同。在 **Jev + IQA** 研究中，它是极佳的 System-2 慢思考协作/对比对象。
