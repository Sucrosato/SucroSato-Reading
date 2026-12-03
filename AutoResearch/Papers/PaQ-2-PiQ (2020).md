---
type: paper
title: "From Patches to Pictures (PaQ-2-PiQ): Mapping the Perceptual Space of Picture Quality"
year: 2020
venue: "CVPR 2020"
category: "深度 CNN 无参考评估 (Deep CNN NR-IQA)"
tags:
  - IQA
  - paper
  - NR-IQA
  - Dataset
  - Spatial-IQA
---

# PaQ-2-PiQ (2020)

> **论文标题**：*From Patches to Pictures (PaQ-2-PiQ): Mapping the Perceptual Space of Picture Quality*  
> **作者**：Zhenqiang Ying, Haoran Niu, Praful Gupta, Dhruv Mahajan, Deepti Ghadiyaram, Alan C. Bovik  
> **发表会议/期刊**：CVPR 2020  
> **所属脉络阶段**：深度 CNN 无参考评估 (Deep CNN NR-IQA)

## 🔗 前置知识
- [[IQA基准数据集体系]] — 包含 4 万张真实整图、12 万个局部裁剪块及近 400 万人类主观评分的超大规模数据库
- [[无参考图像质量评估（NR-IQA）]] — 系统揭示真实图像‘局部区域质量’与‘整图全局质量’之间的非线性空间映射关系
- [[WaDIQaM (2018)]] — 引入目标检测中的 RoIPool 架构实现单次前向推理同时输出整图分数与密集空间质量热力图

## 📎 原论文与代码链接
- **原论文 PDF（本地）**：[2020_Ying_PaQ-2-PiQ.pdf](file:///E:/work/Papers/2020_Ying_PaQ-2-PiQ.pdf)
- **在线原文链接**：[From Patches to Pictures (PaQ-2-PiQ): Mapping the Perceptual Space of Picture Quality](https://arxiv.org/abs/1912.10088)
- **GitHub 代码仓库**：[https://github.com/baidut/PaQ-2-PiQ](https://github.com/baidut/PaQ-2-PiQ)

## 📖 论文核心内容简述
一张构图中心对焦清晰而背景散景模糊的人像照片，整图质量很高，但如果把背景单独裁剪出来却是低分‘模糊块’——这说明整图质量绝非局部块质量的简单算术平均！**PaQ-2-PiQ**（亦常被称为 FLIVE 数据集）采集了迄今最大规模之一的整图+局部 RoI 双重主观标注，并设计基于 ResNet + **RoIPool** 的快速区域质量网络，首次实现细粒度 **空间局部质量图（Spatial Quality Map）** 预测，成为后续局部感知与 Grounding-IQA 的重要基石。
