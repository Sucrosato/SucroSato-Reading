---
type: paper
title: "Q-Insight: Understanding Image Quality via Visual Reinforcement Learning"
year: 2025
venue: "NeurIPS 2025 (Spotlight)"
category: "视觉强化学习与智能体前沿 (Visual RL & Agentic IQA)"
tags:
  - IQA
  - paper
  - MLLM-IQA
  - RL-Agentic-IQA
  - milestone
---

# Q-Insight (2025)

> **论文标题**：*Q-Insight: Understanding Image Quality via Visual Reinforcement Learning*  
> **作者**：Weiqi Li, Xuanyu Zhang, Shijie Zhao, Yabin Zhang, Junlin Li, Li Zhang, Jian Zhang  
> **发表会议/期刊**：NeurIPS 2025 (Spotlight)  
> **所属脉络阶段**：视觉强化学习与智能体前沿 (Visual RL & Agentic IQA)

## 🔗 前置知识
- [[视觉强化学习与推理（RLVR与GRPO）]] — 首次将基于组相对策略优化（GRPO）的可验证奖励强化学习成功引入图像质量理解
- [[Q-Align (2024)]] — 摆脱对海量人工标注描述文本做监督微调（SFT）的路径依赖，仅靠极少量分数与退化标签激发深度推理
- [[DepictQA (2024)]] — 无需预设长文本描述真值，让大模型自主涌现先分析退化成因再给出评分的思维链（CoT）

## 📎 原论文与代码链接
- **原论文 PDF（本地）**：[2025_Li_Q-Insight.pdf](file:///E:/work/Papers/2025_Li_Q-Insight.pdf)
- **在线原文链接**：[Q-Insight: Understanding Image Quality via Visual Reinforcement Learning](https://arxiv.org/abs/2503.22679)
- **GitHub 代码仓库**：[https://github.com/bytedance/Q-Insight](https://github.com/bytedance/Q-Insight)

## 📖 论文核心内容简述
收集数十万条高质量人工退化描述做 SFT 既昂贵又容易导致模型死记硬背套话。受 DeepSeek-R1 启发，**Q-Insight** 完全跳过描述文本 SFT，直接采用 **GRPO 视觉强化学习**，设计由格式奖励、连续分数误差阈值奖励（$|\hat{s}-s| < \epsilon$）与失真类型/等级识别奖励组成的多任务可验证奖励函数，迫使模型在 `<think>...</think>` 中自主探索对打分真正有帮助的底层视觉推理路径，在小样本与零样本跨库对比推理上展现出惊人泛化力。
