---
type: concept
title: "Vision Transformer（ViT）与自注意力机制"
tags:
  - IQA
  - concept
  - ViT-IQA
---

# Vision Transformer（ViT）与自注意力机制

## 🔗 前置知识
- [[卷积神经网络（CNN）与深度视觉表征]] — 突破 CNN 固定输入尺寸裁剪与局部感受野受限的瓶颈

## 💡 节点含义与核心定义
**Vision Transformer（ViT）** 将图像切分为序列化的 Patch Token 并通过多头自注意力（MHSA）建模全局长程依赖，为 IQA 带来了 **原生分辨率多尺度输入** 与 **全局构图-局部伪影协同感知** 的能力。

### ViT 赋能 IQA 的核心优势
1. **规避缩放/裁剪带来的质量失真**：传统 CNN 强制将高分辨率图像缩放至 $224\times 224$ 会抹除高频噪声或改变模糊尺度；基于 Patch 序列与哈希位置编码的 Transformer（如 MUSIQ）可直接处理任意长宽比与原始分辨率。
2. **多维跨尺度交互**：通过通道-空间双向注意力（MANIQA）或自顶向下语义交叉注意力（TOPIQ），精细捕捉 GAN 生成伪影与非局部结构扭曲。
