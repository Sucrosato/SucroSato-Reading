---
type: paper
title: "A Comprehensive Study of Multimodal Large Language Models for Image Quality Assessment"
year: 2024
venue: "ECCV 2024"
category: "基础理论与综述 (Theory & Surveys)"
tags:
  - IQA
  - paper
  - MLLM-IQA
  - theory
---

# MLLMs-for-IQA Study (2024)

> **论文标题**：*A Comprehensive Study of Multimodal Large Language Models for Image Quality Assessment*  
> **作者**：Tianhe Wu, Kede Ma, Jie Liang, Yujiu Yang, Lei Zhang  
> **发表会议/期刊**：ECCV 2024  
> **所属脉络阶段**：基础理论与综述 (Theory & Surveys)

## 🔗 前置知识
- [[多模态大语言模型（MLLM）]] — 系统诊断闭源与开源 MLLM（GPT-4V、Gemini Pro Vision 等）在多种心理物理提示下的能力边界
- [[主观质量评估与MOS]] — 严格对比单刺激、双刺激与多刺激测试协议结合思维链（CoT）及上下文学习（ICL）的效果
- [[Q-Bench (2024)]] — 深入揭示通用多模态大模型普遍存在的‘强高层语义偏置、弱细粒度退化辨识’核心缺陷

## 📎 原论文与代码链接
- **原论文 PDF（本地）**：[2024_Wu_MLLMs-for-IQA-Study.pdf](file:///E:/work/Papers/2024_Wu_MLLMs-for-IQA-Study.pdf)
- **在线原文链接**：[A Comprehensive Study of Multimodal Large Language Models for Image Quality Assessment](https://arxiv.org/abs/2403.10854)
- **GitHub 代码仓库**：[https://github.com/TianheWu/MLLMs-for-IQA](https://github.com/TianheWu/MLLMs-for-IQA)

## 📖 论文核心内容简述
本文将经典视觉心理物理学实验范式（单刺激绝对评估、双刺激全参考对比、多刺激排序选择）与 NLP 提示工程（Zero-shot、Few-shot ICL、CoT）做正交交叉实验，全面评测主流商用与开源 MLLM。研究发现：现有通用 MLLM 在真实场景粗粒度感知上表现亮眼，但 **严重受困于内容语义偏见**，且在分辨率下采样与细微色差、轻度合成失真区分上显著落败，为后续锚点比较（Compare2Score）与视觉工具增强（IQA-T1）指明了改进方向。
