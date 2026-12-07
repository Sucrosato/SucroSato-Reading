---
type: paper
title: "Visual Jev: Accurate and Efficient Decisions from Shared Visual Context"
year: 2026
venue: "arXiv 2026"
category: "多模态 Jev 与视觉扩展 (Multimodal & Visual Jev)"
tags:
  - Jev
  - paper
  - Jev-Multimodal
  - MLLM-IQA
  - milestone
---

# Visual Jev (2026)

> **论文标题**：*Visual Jev: Accurate and Efficient Decisions from Shared Visual Context*  
> **作者**：Guanxu Yu, Yuhang Yao  
> **发表会议/期刊**：arXiv 2026 (2609.25845)  
> **所属脉络阶段**：多模态 Jev 与视觉扩展 (Multimodal & Visual Jev)

## 🔗 前置知识
- [[共享视觉前缀与并行决策分支]] — 核心提出共享视觉上下文前缀（KV Cache 复用）与多问题并行分支的视觉决策执行范式
- [[System One 决策模型与类型化原语]] — 验证在视觉语言模型上直接复用原生 LM-head 读取候选词元概率即可实现高精度决策
- [[多模态大语言模型（MLLM）]] — 基于 Qwen 等视觉语言模型骨干，以轻量 LoRA answer-SFT 释放视觉闭卷决策能力
- [[Q-Align (2024)]] — 与 IQA 领域多维属性并行打分高度契合：单次视觉编码即可并行完成总体质量与多维退化判定

## 📎 原论文与代码链接
- **原论文 PDF（本地）**：[2026_Yu_Visual-Jev.pdf](file:///E:/work/Papers/2026_Yu_Visual-Jev.pdf)
- **在线原文链接**：[Visual Jev: Accurate and Efficient Decisions from Shared Visual Context](https://arxiv.org/abs/2609.25845)
- **GitHub 代码仓库**：[https://github.com/guanxuyu-sv/Visual-Jev](https://github.com/guanxuyu-sv/Visual-Jev)

## 📖 论文核心内容简述
在多标签核查、复杂视觉推理与图像多维评测中，系统往往需要对同一张图像提出多个独立的封闭式决策问题。**Visual Jev** 将 Jev 决策范式引入视觉语言模型，揭示了一个关键发现：**无需外挂专用分类头**，直接复用 VLM 原生 LM-head 读出候选选项概率，再辅以答案监督后训练（answer-SFT via LoRA）与温度缩放校准，即可把 4B 底座在 GQA、SNLI-VE、TextVQA、TallyQA 上的宏平均准确率从 83.4% 提升至 88.5%、错误区分度 AUROC 从 0.834 提升至 0.890；配合共享视觉前缀批量并行分支执行，将单题摊销延迟压缩 3.7×～8.9×，为“单图多维度并行 IQA”提供了最直接的架构模板。
