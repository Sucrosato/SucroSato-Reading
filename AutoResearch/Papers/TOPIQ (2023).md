---
type: paper
title: "TOPIQ: A Top-Down Approach from Semantics to Distortions for Image Quality Assessment"
year: 2023
venue: "IEEE Transactions on Image Processing (TIP) 2024 (arXiv 2023)"
category: "Transformer 与多维注意力 (ViT & Attention IQA)"
tags:
  - IQA
  - paper
  - FR-IQA
  - NR-IQA
  - ViT-IQA
---

# TOPIQ (2023)

> **论文标题**：*TOPIQ: A Top-Down Approach from Semantics to Distortions for Image Quality Assessment*  
> **作者**：Chaofeng Chen, Jiadi Mo, Jingwen Hou, Haoning Wu, Liang Liao, Wenxiu Sun, Qiong Yan, Weisi Lin  
> **发表会议/期刊**：IEEE Transactions on Image Processing (TIP) 2024 (arXiv 2023)  
> **所属脉络阶段**：Transformer 与多维注意力 (ViT & Attention IQA)

## 🔗 前置知识
- [[全参考图像质量评估（FR-IQA）]] — 通过跨尺度语义引导注意力统一全参考（CGFI）与无参考（CFANet）双任务
- [[无参考图像质量评估（NR-IQA）]] — 以自顶向下高层语义引导底层局部失真聚焦，模拟人类视觉搜索认知机制
- [[HyperIQA (2020)]] — 延续‘高层语义指导低层质量感知’理念，将其升级为多尺度交叉注意力金字塔架构
- [[Vision Transformer（ViT）与自注意力机制]] — 引入跨尺度注意力网络（CFANet）实现高层语义 Token 对浅层高分辨率特征图的空间调制

## 📎 原论文与代码链接
- **原论文 PDF（本地）**：[2023_Chen_TOPIQ.pdf](file:///E:/work/Papers/2023_Chen_TOPIQ.pdf)
- **在线原文链接**：[TOPIQ: A Top-Down Approach from Semantics to Distortions for Image Quality Assessment](https://arxiv.org/abs/2308.03060)
- **GitHub 代码仓库**：[https://github.com/chaofengc/IQA-PyTorch](https://github.com/chaofengc/IQA-PyTorch)

## 📖 论文核心内容简述
人类观察图像时，高层视觉皮层先快速锁定语义感兴趣区域，再自顶向下（Top-Down）引导初级视觉皮层检查该区域的细节失真。**TOPIQ**（由知名开源库 `IQA-PyTorch / pyiqa` 作者团队提出）构建了轻量高效的 **跨尺度特征注意力网络（CFANet）**：以深层高层语义特征作为 Query，逐级自顶向下引导融合浅层高分辨率纹理特征，不仅在 NR-IQA、FR-IQA 及人脸质量评估（FIQA）上全面超越重型 ViT 模型，且参数量与推理开销大幅降低。
