---
type: paper
title: "No-Reference Image Quality Assessment in the Spatial Domain"
year: 2012
venue: "IEEE Transactions on Image Processing (TIP) 2012"
category: "传统无参考与完全盲评估 (Classical NR-IQA)"
tags:
  - IQA
  - paper
  - NR-IQA
  - NSS
  - classical
---

# BRISQUE (2012)

> **论文标题**：*No-Reference Image Quality Assessment in the Spatial Domain*  
> **作者**：Anish Mittal, Anush Krishna Moorthy, Alan C. Bovik  
> **发表会议/期刊**：IEEE Transactions on Image Processing (TIP) 2012  
> **所属脉络阶段**：传统无参考与完全盲评估 (Classical NR-IQA)

## 🔗 前置知识
- [[无参考图像质量评估（NR-IQA）]] — 意见感知型传统无参考质量评估的标杆算法
- [[自然场景统计（NSS）]] — 直接在空域利用 MSCN 系数及其方向乘积拟合 GGD 与 AGGD 分布参数
- [[主观质量评估与MOS]] — 使用支持向量回归（SVR）将 36 维 NSS 统计特征映射至人类 DMOS

## 📎 原论文与代码链接
- **原论文 PDF（本地）**：[2012_Mittal_BRISQUE.pdf](file:///E:/work/Papers/2012_Mittal_BRISQUE.pdf)
- **在线原文链接**：[No-Reference Image Quality Assessment in the Spatial Domain](https://live.ece.utexas.edu/publications/2012/TIP%20BRISQUE.pdf)
- **GitHub 代码仓库**：[https://github.com/utlive/BRISQUE](https://github.com/utlive/BRISQUE)

## 📖 论文核心内容简述
早期无参考算法（如 DIIVINE、BLIINDS-II）需要在小波或 DCT 变换域进行极其耗时的多尺度分解。**BRISQUE** 证明仅在空域提取 **均值减去对比度归一化（MSCN）** 系数及其四个方向（水平、垂直、主副对角线）相邻乘积的分布参数（在原始尺度和 1/2 下采样尺度共提取 36 维特征），即可捕获各类失真对自然场景局部相关性的破坏，随后通过轻量 SVR 回归预测质量得分。它兼具毫秒级实时性与跨失真泛化力，至今仍是工业界相机 ISP 与流媒体监控最常用的经典基线。
