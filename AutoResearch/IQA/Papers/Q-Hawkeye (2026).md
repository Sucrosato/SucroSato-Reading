---
type: paper
title: "Q-Hawkeye: Reliable Visual Policy Optimization for Image Quality Assessment"
year: 2026
venue: "arXiv 2026"
category: "视觉强化学习与智能体前沿 (Visual RL & Agentic IQA)"
tags:
  - IQA
  - paper
  - MLLM-IQA
  - RL-Agentic-IQA
  - uncertainty
---

# Q-Hawkeye (2026)

> **论文标题**：*Q-Hawkeye: Reliable Visual Policy Optimization for Image Quality Assessment*  
> **作者**：Wulin Xie, Rui Dai, Ruidong Ding, Kaikui Liu, Xiangxiang Chu, Xinwen Hou, Jie Wen  
> **发表会议/期刊**：arXiv 2026  
> **标识符**：arXiv:2601.22920  
> **所属模块**：M8（2025–2026 同期竞品防撞车扫描）

## 🔗 关联笔记
- [[Q-Insight (2025)]] — 同样基于 GRPO，本文针对 GRPO 梯度不稳定与文本幻觉问题改进优化目标
- [[VisualQuality-R1 (2025)]] — 同为 2025–2026 视觉强化学习 IQA 代表工作
- [[Heteroscedastic Uncertainty (2017)]] — 对比采样方差加权训练 vs 推理期风险评估

## 📎 原论文与代码链接
- **在线原文**：[Q-Hawkeye: Reliable Visual Policy Optimization for Image Quality Assessment](https://arxiv.org/abs/2601.22920)
- **代码/主页**：待核实

## 📖 核心方法与主要发现
- **剖析 RL-IQA 两大可靠性缺陷**：指出常规 GRPO 在 IQA 中对所有样本施加均等优势权重，会放大高不确定/模糊样本上的噪声梯度；同时模型容易依赖语言文本推理惯性而弱化真实底层视觉感知（Text-driven Hallucination）。
- **不确定度感知动态优化（UADO）**：通过多次 rollout 计算同一图像预测质量分数的**滚动方差（Rollout Variance）**估计样本预测不确定度，并按不确定度动态重加权每张图像的策略梯度更新强度，稳定训练优化。
- **感知对齐优化（PAO）**：构造原始高质量图像与对应退化变体的成对输入，引入带双熵正则的隐式感知损失，强迫模型推理严格锚定视觉证据而非语言先验。
- **定量基准表现**：基于 Qwen2.5-VL-7B 仅在 KonIQ-10k（~7k 训练集）训练，KonIQ 同分布测试达 **95.9 / 95.1**（PLCC / SRCC），跨库零样本 SPAQ 达 **90.4 / 90.3**、LIVE-Wild 达 **80.7 / 75.2**，8 个数据集总体平均约 **80.0 / 76.2**。

## 🎯 对 Jev-IQA 的启示、可比口径与边界
- **可借鉴机制 / 证伪依据**：
  - **重要防撞车信号**：`Q-Hawkeye (2026)` 已经将“不确定度加权（UADO）”引入 MLLM-IQA 训练；不过它依赖 **多条生成式 CoT rollouts 的方差**，仅服务于训练期 RL 梯度稳健化，既不能实现单前向零生成测试期推理，也未用于成对误排风险识别或跨域选择性拒答。
  - **可对照验证点**：其 KonIQ 单库训 + 跨库零样本评测结果显示 SPAQ 高达 90.4/90.3 而 8 库均值仅 80.0/76.2，恰恰证明即使强 RL 推理模型在跨异构失真库时依然存在巨大精度落差，亟需测试期成对风险控制。
- **训练与评测口径**：KonIQ-10k（~7k train split）单库训，多库零样本测评 PLCC / SRCC；Jev-IQA 4B 单前向零生成基线可在同口径上与其做速度-精度-风险控制帕累托对比。
- **与 Jev-IQA（单图零生成）的差异与适配边界**：Q-Hawkeye 是 7B 慢思考生成模型，推理开销为单前向的数十倍；Jev-IQA 主打 4B 单前向零生成与推理期成对风险控制，形成清晰快慢对比定位。

## 📚 BibTeX
```bibtex
@article{xie2026qhawkeye,
  title   = {{Q-Hawkeye}: Reliable Visual Policy Optimization for Image Quality Assessment},
  author  = {Xie, Wulin and Dai, Rui and Ding, Ruidong and Liu, Kaikui and Chu, Xiangxiang and Hou, Xinwen and Wen, Jie},
  journal = {arXiv preprint arXiv:2601.22920},
  year    = {2026}
}
```
