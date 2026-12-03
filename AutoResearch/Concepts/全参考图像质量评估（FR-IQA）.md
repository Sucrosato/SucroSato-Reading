---
type: concept
title: "全参考图像质量评估（FR-IQA）"
tags:
  - IQA
  - concept
  - FR-IQA
---

# 全参考图像质量评估（FR-IQA）

## 🔗 前置知识
- [[IQA（图像质量评估）]] — 按参考图像可用性划分的两大核心任务范式之一
- [[人类视觉系统（HVS）与信号保真度]] — 旨在克服传统 MSE/PSNR 与人眼感知不一致的缺陷

## 💡 节点含义与核心定义
**全参考图像质量评估（Full-Reference IQA, FR-IQA）** 在拥有原始无失真参考图像的条件下，度量待测失真图像与参考图像之间的感知相似度或感知距离，同时广泛充当图像复原、压缩与生成模型的 **感知损失函数（Perceptual Loss）**。

### 核心演进脉络
1. **手工结构/特征先验阶段（2003–2011）**：从逐像素误差转向局部结构相似性（SSIM、MS-SSIM）、自然统计互信息（VIF）与底层视觉相位特征（FSIM）。
2. **深度感知度量阶段（2018–2023）**：利用深度神经网络特征空间度量语义与纹理相似性（WaDIQaM、LPIPS、PieAPP、DISTS、TOPIQ），应对超分辨率与 GAN 伪影（PIPAL）并保证作为优化损失时的数值稳定性（FR-IQA Optimization）。

> [!NOTE] 半参考（Reduced-Reference, RR-IQA）补充说明
> 早期通信受限场景还研究过仅传输参考图部分统计特征的 RR-IQA，随着带宽提升与盲评估崛起，研究重心已全面集中于 FR-IQA 与 NR-IQA。
