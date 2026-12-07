---
type: paper
title: "From Text Decisions to Pixels: A Study of Jev-Style Visual Choice Models"
year: 2026
venue: "arXiv 2026"
category: "多模态 Jev 与视觉扩展 (Multimodal & Visual Jev)"
tags:
  - Jev
  - paper
  - Jev-Multimodal
  - Jev-Routing
---

# PixelJev (2026)

> **论文标题**：*From Text Decisions to Pixels: A Study of Jev-Style Visual Choice Models*  
> **作者**：Xunlan Zhou, Xianliang Yang, Li Zhao (Microsoft Research Asia)  
> **发表会议/期刊**：arXiv 2026 (2609.29283)  
> **所属脉络阶段**：多模态 Jev 与视觉扩展 (Multimodal & Visual Jev)

## 🔗 前置知识
- [[System One 决策模型与类型化原语]] — 将原本面向纯文本状态的 Jev 选择模型拓展至原生图像像素输入
- [[概率校准与置信度路由（Calibration与Escalation）]] — 结合标量校准将视觉决策置信度直接映射到 accept-or-review 工作流
- [[Visual Jev (2026)]] — 同样聚焦原生像素到结构化视觉选项的 LM-head 概率读出与少样本语言侧适配

## 📎 原论文与代码链接
- **原论文 PDF（本地）**：[2026_Zhou_PixelJev.pdf](file:///E:/work/Papers/2026_Zhou_PixelJev.pdf)
- **在线原文链接**：[From Text Decisions to Pixels: A Study of Jev-Style Visual Choice Models](https://arxiv.org/abs/2609.29283)
- **官方项目主页 / 代码资源**：[https://arxiv.org/abs/2609.29283](https://arxiv.org/abs/2609.29283)

## 📖 论文核心内容简述
传统文本决策模型处理图像时不得不先借助图像描述（Captioning）把视觉信息转成文本，极易丢失细粒度像素线索。**PixelJev** 系统研究了端到端原生像素输入的 Jev 风格视觉选择模型，在首助手词元位置直接通过多模态底座的语言模型头读取运行时动态候选集的概率分布；论文完整评测了从冻结模型零样本推理到语言侧少样本 LoRA 适配的光谱表现，并引入标量概率校准服务于“自动采纳或转人工/慢系统复核（accept-or-review）”决策场景，对构建原生像素级 IQA 快速路由层具有重要参考价值。
