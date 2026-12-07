---
type: paper
title: "Multiscale Structural Similarity for Image Quality Assessment"
year: 2003
venue: "IEEE Asilomar Conference on Signals, Systems & Computers 2003"
category: "传统全参考基石 (Classical FR-IQA)"
tags:
  - IQA
  - paper
  - FR-IQA
  - classical
---

# MS-SSIM (2003)

> **论文标题**：*Multiscale Structural Similarity for Image Quality Assessment*  
> **作者**：Zhou Wang, Eero P. Simoncelli, Alan C. Bovik  
> **发表会议/期刊**：IEEE Asilomar Conference on Signals, Systems & Computers 2003  
> **所属脉络阶段**：传统全参考基石 (Classical FR-IQA)

## 🔗 前置知识
- [[全参考图像质量评估（FR-IQA）]] — 全参考结构相似性评估的核心多尺度扩展
- [[人类视觉系统（HVS）与信号保真度]] — 模拟人眼在不同观看距离与空间频率下的多尺度感知特性
- [[SSIM (2004)]] — 在单尺度 SSIM 亮度、对比度与结构三要素分解基础上进行金字塔递推融合

## 📎 原论文与代码链接
- **原论文 PDF（本地）**：[2003_Wang_MS-SSIM.pdf](file:///E:/work/Papers/2003_Wang_MS-SSIM.pdf)
- **在线原文链接**：[Multiscale Structural Similarity for Image Quality Assessment](https://ece.uwaterloo.ca/~z70wang/publications/msssim.pdf)
- **GitHub 代码仓库**：[https://github.com/VainF/pytorch-msssim](https://github.com/VainF/pytorch-msssim)

## 📖 论文核心内容简述
单尺度 SSIM 的性能高度依赖图像分辨率与人眼观看距离的匹配。**MS-SSIM** 通过对参考图像与失真图像循环施加低通滤波与 2 倍下采样构建多尺度金字塔，在每个尺度上计算对比度比较 $c_j(x,y)$ 与结构比较 $s_j(x,y)$，仅在最粗尺度 $M$ 计算亮度比较 $l_M(x,y)$，最终按人类心理物理学标定的指数权重乘积融合。MS-SSIM 至今仍是图像压缩、超分辨率与生成模型训练中最常与 $\ell_1$ 损失结合使用的可微结构保真度损失之一。
