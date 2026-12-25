---
type: paper
title: "A Statistical Evaluation of Recent Full Reference Image Quality Assessment Algorithms"
year: 2006
venue: "IEEE Transactions on Image Processing (TIP) 2006"
category: "基准数据集与合成失真 (Benchmarks & Synthetic IQA)"
tags:
  - IQA
  - paper
  - FR-IQA
  - Dataset
  - milestone
---

# LIVE IQA (2006)

> **论文标题**：*A Statistical Evaluation of Recent Full Reference Image Quality Assessment Algorithms*  
> **作者**：Hamid R. Sheikh, Muhammad F. Sabir, Alan C. Bovik  
> **发表会议/期刊**：IEEE Transactions on Image Processing (TIP), Vol. 15, No. 11, pp. 3440–3451, 2006  
> **标识符**：DOI: `10.1109/TIP.2006.881959`  
> **所属模块**：M1（核心基准数据集与标准协议引用）

## 🔗 关联笔记
- [[IQA（图像质量评估）]] — 全参考与无参考图像质量评估历史上引用最广泛的早期奠基性标准数据库
- [[VQEG 4P Logistic (2000)]] — 本文系统确立并推广了 IQA 领域计算 PLCC/RMSE 前的 4P/5P Logistic 非线性映射评测规程
- [[SSIM (2004)]] — 在 LIVE IQA Release 2 上完成经典全参考算法的系统统计学对比
- [[LIVE-WILD (2016)]] — 从实验室单因素合成失真演进至大规模真实摄影失真（注意二者绝不可混用）

## 📎 原论文与代码链接
- **在线原文**：[A Statistical Evaluation of Recent Full Reference Image Quality Assessment Algorithms (IEEE Xplore / DOI)](https://doi.org/10.1109/TIP.2006.881959)
- **代码/主页**：[LIVE Image Quality Assessment Database (Release 2)](https://live.ece.utexas.edu/research/Quality/subjective.htm)

## 📖 核心方法与主要发现
- **LIVE Release 2 数据库构成**：基于 **29 张**高画质参考图像，施加 **5 类**典型合成退化（JPEG2000 压缩、JPEG 压缩、白高斯噪声 WN、高斯模糊 GBlur、JPEG2000 比特流快速衰落信道丢包 FastFading），共构成 **779 张**失真图像（部分文献加计参考图记 982 张总记录），配对实验室主观差分平均分 **DMOS**。
- **评测统计方法学规范化**：本文依据 [[VQEG 4P Logistic (2000)]] 指南，正式推广了在计算 PLCC 与 RMSE 之前对客观预测分数进行 **5 参数（含线性项扩展）或 4 参数单调 Logistic 非线性回归** 的标准流程，以消除算法输出尺度与主观 DMOS 量纲的非线性压缩差异。
- **跨方法基准定位**：尽管现代深度学习 NR-IQA 在 LIVE IQA 库内 80/20 拆分下早已趋于饱和（SRCC 普遍达到 `0.96–0.98`），它仍是 [[UNIQUE (2021)]]、[[TReS (2022)]]、[[LIQE (2023)]] 等多库研究不可或缺的基础合成基准。

## 🎯 对 Jev-IQA 的启示、可比口径与边界
- **可借鉴机制 / 证伪依据**：在论文写作与文献综述中必须严格区分 **LIVE IQA (2006)**（779 张经典合成失真，DMOS）与 **[[LIVE-WILD (2016)]]**（1,162 张真实众包失真，MOS）；同时 Jev-IQA 采用的 `PLCC_4p` 计算流程正溯源于 VQEG (2000) 与本文建立的统计规范。
- **训练与评测口径**：与 CSIQ/TID2013 相同，若纳入扩展对比，需统一翻转 DMOS 方向（高分=高质量）并按 29 张参考图隔离划分。
- **与 Jev-IQA（单图零生成）的差异与适配边界**：仅使用 779 张失真图像作无参考单图推理，不输入参考图。

## 📚 BibTeX
```bibtex
@article{sheikh2006statistical,
  author={Sheikh, Hamid R. and Sabir, Muhammad F. and Bovik, Alan C.},
  journal={IEEE Transactions on Image Processing},
  title={A Statistical Evaluation of Recent Full Reference Image Quality Assessment Algorithms},
  year={2006},
  volume={15},
  number={11},
  pages={3440--3451},
  doi={10.1109/TIP.2006.881959}
}
```
