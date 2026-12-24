---
type: paper
title: "Self-Evolving Vision-Language Models for Image Quality Assessment via Voting and Ranking"
year: 2026
venue: "ICLR 2026"
category: "视觉强化学习与智能体前沿 (Visual RL & Agentic IQA)"
tags:
  - IQA
  - paper
  - MLLM-IQA
  - self-evolving
---

# EvoQuality (2026)

> **论文标题**：*Self-Evolving Vision-Language Models for Image Quality Assessment via Voting and Ranking*  
> **作者**：Wen Wen, Tianwu Zhi, Kanglong Fan, Yang Li, Xinge Peng, Yabin Zhang, Yiting Liao, Junlin Li, Li Zhang  
> **发表会议/期刊**：ICLR 2026  
> **标识符**：arXiv:2509.25787  
> **所属模块**：M8（2025–2026 同期竞品防撞车扫描）

## 🔗 关联笔记
- [[Compare2Score (2024)]] — 同源“先成对投票/比较、再排序打分”思想的无标注自演化延展
- [[VisualQuality-R1 (2025)]] — 均采用 GRPO 强化相对排序能力
- [[SingVL S1 (2026)]] — 启发目标域无标注图像下的成对投票自校准/防遗忘思路

## 📎 原论文与代码链接
- **在线原文**：[Self-Evolving Vision-Language Models for Image Quality Assessment via Voting and Ranking](https://arxiv.org/abs/2509.25787)
- **代码/主页**：待核实

## 📖 核心方法与主要发现
- **无人工 MOS 标注的自演化 VLM-IQA**：提出 **EvoQuality** 框架，让视觉语言模型在无人工质量标签条件下通过自举迭代持续提升 IQA 性能。
- **成对多数投票伪标签 + 迭代 GRPO**：利用成对比较的自洽性多数投票（Pairwise Majority Voting）过滤并生成高质量排序伪标签，随后通过 GRPO 迭代优化模型排序与评分策略。
- **SPAQ 基准跃升**：以 `Qwen2.5-VL-7B` 为底座（基线 PLCC / SRCC 为 **0.853 / 0.843**），经 Round 1 自演化升至 **0.902 / 0.899**（SRCC +6.6%），Round 2 达 **0.903 / 0.900**（SRCC +6.8%）。

## 🎯 对 Jev-IQA 的启示、可比口径与边界
- **可借鉴机制 / 证伪依据**：
  - **防撞车核验**：EvoQuality 聚焦“无标签自演化训练”，与 Jev-IQA 的“System-1 单前向结构化决策 + 成对比较风险控制”目标不重叠。
  - **启发点（无监督跨域自诊断）**：其“成对投票一致性”概念印证了一致性度量在无 MOS 目标域（如 external-5）中的高信息密度——若单图分数排序与成对比较/子维度投票自洽性冲突，说明处于高认知风险区，可作为测试期无监督风险信号或目标域自校准信号！
- **训练与评测口径**：无监督/自监督 VLM-IQA 在 SPAQ / KonIQ 等真实失真库上的 PLCC / SRCC。
- **与 Jev-IQA（单图零生成）的差异与适配边界**：EvoQuality 训练依赖生成式 GRPO 与大量采样投票，推理也非零生成低延迟模式。

## 📚 BibTeX
```bibtex
@inproceedings{wen2026evoquality,
  title     = {Self-Evolving Vision-Language Models for Image Quality Assessment via Voting and Ranking},
  author    = {Wen, Wen and Zhi, Tianwu and Fan, Kanglong and Li, Yang and Peng, Xinge and Zhang, Yabin and Liao, Yiting and Li, Junlin and Zhang, Li},
  booktitle = {International Conference on Learning Representations (ICLR)},
  year      = {2026},
  note      = {arXiv:2509.25787}
}
```
