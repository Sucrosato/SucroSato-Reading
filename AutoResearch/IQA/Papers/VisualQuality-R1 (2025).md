---
type: paper
title: "VisualQuality-R1: Reasoning-Induced Image Quality Assessment via Reinforcement Learning to Rank"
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

# VisualQuality-R1 (2025)

> **论文标题**：*VisualQuality-R1: Reasoning-Induced Image Quality Assessment via Reinforcement Learning to Rank*  
> **作者**：Tianhe Wu, Jian Zou, Jie Liang, Lei Zhang, Kede Ma  
> **发表会议/期刊**：NeurIPS 2025 (Spotlight)  
> **所属脉络阶段**：视觉强化学习与智能体前沿 (Visual RL & Agentic IQA)

## 🔗 前置知识
- [[视觉强化学习与推理（RLVR与GRPO）]] — 将强化学习推理生成（GRPO）与经典心理物理学成对排序模型深度融合
- [[主观质量评估与MOS]] — 指出人类视觉质量本质是相对概念而非绝对数值，采用 Thurstone 模型构造连续成对排序奖励
- [[UNIQUE (2021)]] — 将跨库无歧义 Thurstone 保真度思想升级为多轨迹强化学习相对排序奖励（RL2R）
- [[Q-Insight (2025)]] — 克服绝对误差硬阈值奖励忽略质量相对性与跨数据集尺度差异的局限

## 📎 原论文与代码链接
- **原论文 PDF（本地）**：[2025_Wu_VisualQuality-R1.pdf](file:///E:/work/Papers/2025_Wu_VisualQuality-R1.pdf)
- **在线原文链接**：[VisualQuality-R1: Reasoning-Induced Image Quality Assessment via Reinforcement Learning to Rank](https://arxiv.org/abs/2505.14460)
- **GitHub 代码仓库**：[https://github.com/TianheWu/VisualQuality-R1](https://github.com/TianheWu/VisualQuality-R1)

## 📖 论文核心内容简述
用绝对分数差 $|\hat{s}-s|<\epsilon$ 做二值奖励既违背视觉质量的相对本质，又无法多库联合强化训练。**VisualQuality-R1** 提出 **强化学习排序（Reinforcement Learning to Rank, RL2R）**：对每一对图像 $(x, y)$ 分别采样多条思维链推理轨迹得到预测均值与采样方差，代入 **Thurstone 模型** 计算成对比较概率并与真实优胜概率计算连续保真度奖励回传更新 GRPO。该模型不仅生成切中要害的定制化画质点评，还在追踪超分辨率与文生图算法演进上显著超越判别式与回归式基线。
