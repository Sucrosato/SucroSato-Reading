---
type: paper
title: "Qwen-Audio-Jev: A Unified Interface for Audio Decisions"
year: 2026
venue: "arXiv 2026"
category: "多模态 Jev 与视觉扩展 (Multimodal & Visual Jev)"
tags:
  - Jev
  - paper
  - Jev-Multimodal
  - Jev-QA
  - milestone
---

# Qwen-Audio-Jev (2026)

> **论文标题**：*Qwen-Audio-Jev: A Unified Interface for Audio Decisions*  
> **作者**：Ying Fang, Zhifu Gao, Qing Gu, Daren Chen, Guoguo Chen, Xie Chen et al. (Alibaba Group)  
> **发表会议/期刊**：arXiv 2026 (2610.21614)  
> **所属脉络阶段**：多模态 Jev 与视觉扩展 (Multimodal & Visual Jev)

## 🔗 前置知识
- [[System One 决策模型与类型化原语]] — 在多模态大模型解码器隐状态上挂载专用 Jev 决策头，完整实现 `CHOICE`、`NOUL`、`SCORE` 三原语
- [[概率校准与置信度路由（Calibration与Escalation）]] — 在多任务 SFT 基础上叠加校准导向群组奖励强化学习提升决策可靠性
- [[DeQA-Score (2025)]] — 其 `SCORE` 原语采用分布/排序/期望联合目标，与 IQA 领域软分布质量评分思想高度互补
- [[主观质量评估与MOS]] — 首个将多模态 Jev `SCORE` 原语端到端落地到感知质量评估基准（NISQA）的跨模态标杆样板

## 📎 原论文与代码链接
- **原论文 PDF（本地）**：[2026_Fang_Qwen-Audio-Jev.pdf](file:///E:/work/Papers/2026_Fang_Qwen-Audio-Jev.pdf)
- **在线原文链接**：[Qwen-Audio-Jev: A Unified Interface for Audio Decisions](https://arxiv.org/abs/2610.21614)
- **GitHub 代码仓库**：[https://github.com/QwenAudio/Qwen-Audio-Jev](https://github.com/QwenAudio/Qwen-Audio-Jev)

## 📖 论文核心内容简述
虽然面向音频模态，**Qwen-Audio-Jev** 却是目前“多模态 Jev + 感知质量评估”最完整的工程与方法范本：在 Qwen-Audio 解码器生成文本前的隐状态处外接专用 Jev 决策头，统一输出离散选择（`CHOICE`）、二元真值（`NOUL`）和有序等级打分（`SCORE`）。训练分两阶段——多任务 SFT 分别施加交叉熵、二元交叉熵和面向 `SCORE` 的分布/排序/期望损失，随后以**校准导向的群组奖励策略梯度（RL）**进一步打磨概率可靠性；在语音质量评估基准 NISQA 上以极高吞吐取得强 MOS 相关性，为图像领域的端到端 Visual-Jev-IQA 提供了可直接迁移的训练蓝图。
