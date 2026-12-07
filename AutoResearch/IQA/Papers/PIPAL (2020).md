---
type: paper
title: "PIPAL: A Large-Scale Image Quality Assessment Dataset for Perceptual Image Restoration"
year: 2020
venue: "ECCV 2020"
category: "深度全参考与感知距离 (Deep FR-IQA)"
tags:
  - IQA
  - paper
  - FR-IQA
  - Dataset
  - milestone
---

# PIPAL (2020)

> **论文标题**：*PIPAL: A Large-Scale Image Quality Assessment Dataset for Perceptual Image Restoration*  
> **作者**：Jinjin Gu, Haoming Cai, Haoyu Chen, Xiaoxing Ye, Jimmy Ren, Chao Dong  
> **发表会议/期刊**：ECCV 2020  
> **所属脉络阶段**：深度全参考与感知距离 (Deep FR-IQA)

## 🔗 前置知识
- [[IQA基准数据集体系]] — 首个大规模包含 GAN 感知图像超分辨率与复原算法伪影的基准数据库
- [[主观质量评估与MOS]] — 引入国际象棋 Elo 动态等级分系统高效汇集超过 113 万次人类成对比较标注
- [[Perception-Distortion Tradeoff (2018)]] — 实证检验现有指标能否正确评价位于感知-失真边界附近的 GAN 超分算法
- [[LPIPS (2018)]] — 发现包括 LPIPS 在内的既有指标在面对 GAN 生成的奇怪虚假纹理时与人类主观排序严重脱节

## 📎 原论文与代码链接
- **原论文 PDF（本地）**：[2020_Gu_PIPAL.pdf](file:///E:/work/Papers/2020_Gu_PIPAL.pdf)
- **在线原文链接**：[PIPAL: A Large-Scale Image Quality Assessment Dataset for Perceptual Image Restoration](https://arxiv.org/abs/2007.12142)
- **GitHub 代码仓库**：[https://github.com/HaomingCai/PIPAL-Codebase](https://github.com/HaomingCai/PIPAL-Codebase)

## 📖 论文核心内容简述
随着 ESRGAN 等生成式超分辨率算法兴起，研究者尴尬地发现传统指标（PSNR/SSIM）甚至早期深度指标（LPIPS）都无法准确区分‘真实的清晰细节’与‘GAN 捏造的怪异伪影’。**PIPAL** 构建了涵盖传统失真、PSNR 导向复原与 **GAN 感知复原输出** 共 2.9 万张失真图、113 万次人类成对判断并基于 Elo 系统标定的基准，配套举办 NTIRE IQA 挑战赛，直接催生了 IQT、AHIQ、MANIQA 等新一代空间容错与注意力 IQA 模型。
