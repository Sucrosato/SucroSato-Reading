---
type: paper
title: "JEVQA - Video Quality from Metadata, Bitstream, and Pixel Features with a General-Purpose Decision Model"
year: 2026
venue: "arXiv 2026"
category: "媒体质量评估先驱 (Jev for Media Quality Assessment)"
tags:
  - Jev
  - IQA
  - paper
  - Jev-QA
  - milestone
---

# JEVQA (2026)

> **论文标题**：*JEVQA - Video Quality from Metadata, Bitstream, and Pixel Features with a General-Purpose Decision Model*  
> **作者**：Werner Robitza  
> **发表会议/期刊**：arXiv 2026 (2609.24395)  
> **所属脉络阶段**：媒体质量评估先驱 (Jev for Media Quality Assessment)

## 🔗 前置知识
- [[System One 决策模型与类型化原语]] — 首次将通用商业 System One 模型 Jev 的等级概率分布输出直接用于零样本媒体质量预测
- [[主观质量评估与MOS]] — 以经典客观指标 VMAF、人类主观 MOS 及 ITU-T P.1204 为对照评估零样本相关性
- [[IQA（图像质量评估）]] — 作为 Jev 切入感知质量评估的首篇先驱工作，其文本化特征输入的局限自然引出端到端像素级 Visual-Jev-IQA

## 📎 原论文与代码链接
- **原论文 PDF（本地）**：[2026_Robitza_JEVQA.pdf](file:///E:/work/Papers/2026_Robitza_JEVQA.pdf)
- **在线原文链接**：[JEVQA - Video Quality from Metadata, Bitstream, and Pixel Features with a General-Purpose Decision Model](https://arxiv.org/abs/2609.24395)
- **官方项目主页 / 代码资源**：[https://arxiv.org/abs/2609.24395](https://arxiv.org/abs/2609.24395)

## 📖 论文核心内容简述
**JEVQA** 是首个将 Jev 通用决策模型引入音视频感知质量评估（VQA）的探索性工作：作者无需任何任务专属微调，将视频编码元数据、码流统计信息与预提取的像素级统计特征整理为结构化输入状态，利用 Jev 在预定义质量标尺上返回的概率分布直接零样本预测视频质量分。实验表明，通用决策模型在零样本条件下即可逼近传统标准工具模型（如 ITU-T P.1204.1）与 VMAF 的相关性；但受限于原版 Jev 仅接收文本输入，该方法仍依赖手工提取并文本化的像素统计特征，恰好凸显了向端到端像素级 **Visual-Jev + IQA** 演进的必要性。
