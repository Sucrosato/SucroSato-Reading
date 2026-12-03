---
type: paper
title: "Depicting Beyond Scores: Advancing Image Quality Assessment through Multi-modal Language Models"
year: 2024
venue: "ECCV 2024 (extended to DepictQA-Wild in TIP 2025)"
category: "多模态大模型评估 (MLLM-based IQA)"
tags:
  - IQA
  - paper
  - MLLM-IQA
  - FR-IQA
  - NR-IQA
  - milestone
---

# DepictQA (2024)

> **论文标题**：*Depicting Beyond Scores: Advancing Image Quality Assessment through Multi-modal Language Models*  
> **作者**：Zhiyuan You, Jinjin Gu, Zheyuan Li, Xin Cai, Kaiwen Zhu, Chao Dong, Tianfan Xue  
> **发表会议/期刊**：ECCV 2024 (extended to DepictQA-Wild in TIP 2025)  
> **所属脉络阶段**：多模态大模型评估 (MLLM-based IQA)

## 🔗 前置知识
- [[多模态大语言模型（MLLM）]] — 支持多图输入（参考图+双失真图）与自然语言细粒度质量推理的多模态评估模型
- [[全参考图像质量评估（FR-IQA）]] — 支持有参考条件下的失真定位与两张复原图优劣成因对比
- [[无参考图像质量评估（NR-IQA）]] — 支持无参考单图详细退化诊断与对比推理
- [[Q-Bench (2024)]] — 将 IQA 任务范式从‘输出冷冰冰的单一数字’正式推进为‘类人描述性诊断与对比解释’

## 📎 原论文与代码链接
- **原论文 PDF（本地）**：[2024_You_DepictQA.pdf](file:///E:/work/Papers/2024_You_DepictQA.pdf)
- **在线原文链接**：[Depicting Beyond Scores: Advancing Image Quality Assessment through Multi-modal Language Models](https://arxiv.org/abs/2312.08962)
- **GitHub 代码仓库**：[https://github.com/XPixelGroup/DepictQA](https://github.com/XPixelGroup/DepictQA)

## 📖 论文核心内容简述
在实际图像处理管线（如手机 ISP 调优或自适应复原路由）中，一个孤立的 `68.4` 分无法告诉系统‘究竟是噪点太大还是锐化过头’。**DepictQA** 首次系统构建了 **描述性图像质量评估（Descriptive IQA）** 框架，利用分层质量标注与 GPT-4 辅助合成数据训练支持多图联合编码与独特图像标签区分的 MLLM，能够同时胜任全参考与无参考下的单图失真详述、双图优劣权衡推理与复原决策指导。
