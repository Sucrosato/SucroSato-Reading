---
type: paper
title: "Towards Distortion-Debiased Blind Image Quality Assessment"
year: 2024
venue: "ACM MM 2024"
category: "失真去偏与域泛化无参考评估 (Debiased NR-IQA)"
tags:
  - IQA
  - NR-IQA
  - distortion-bias
  - debiasing
  - paper
---

# Distortion-Debiased BIQA (2024)

> **论文标题**：*Towards Distortion-Debiased Blind Image Quality Assessment*  
> **作者**：Lize Zhou, Xiaoqi Wang, Jian Xiong, Xianzhong Long, Hao Gao  
> **发表会议/期刊**：ACM International Conference on Multimedia (ACM MM) 2024  
> **标识符**：ACM MM 2024（OpenReview / GitHub，具体 DOI 待核实）  
> **所属模块**：M5 / M6（失真强度偏差、合成-真实域偏差与去偏机制）

## 🔗 关联笔记
- [[LIQE (2023)]] — 多任务融合失真类型与质量评估，但未显式对失真强度与域间偏移去偏
- [[StairIQA (2023)]] — 跨库尺度偏差治理的另一条路径（分头迭代训练）
- [[RankIQA (2017)]] — 纯合成退化预训练在域外迁移中面临的域偏差问题

## 📎 原论文与代码链接
- **在线原文**：[Towards Distortion-Debiased Blind Image Quality Assessment (OpenReview)](https://openreview.net/)（ACM MM 2024 官方录用页）
- **代码/主页**：官方 PyTorch 代码仓库（检索词 *Towards Distortion-Debiased Blind Image Quality Assessment*，支持 KonIQ / CSIQ / KADID）

## 📖 核心方法与主要发现
- **显式解构 BIQA 中的两类系统性失真偏差**：（1）**强度偏差（Intensity Bias）**——模型对重度失真过度敏感而对轻度/微小失真存在系统性低估或误差放大；（2）**域偏差（Domain Bias）**——合成失真与真实自然失真分布差异导致跨库预测系统性偏移。
- **强度感知去偏与伪参考复原机制**：结合失真感知分支与图像/特征级复原模块——对轻度失真通过去噪复原生成伪参考辅助校准，对重度失真交由失真感知分支并通过强度感知交叉注意力（Intensity-aware Cross-Attention）计算动态强度矩阵。
- **失真域识别辅助加权**：引入辅助“失真域识别”任务，利用域内相似性动态重加权质量输出，在 LIVE、CSIQ、TID2013、KADID-10k 与 KonIQ-10k、SPAQ、LIVEC 等合成与真实基准上报告了优异的跨库稳健性。

## 🎯 对 Jev-IQA 的启示、可比口径与边界
- **可借鉴机制 / 证伪依据**：与我们 12-24 诊断高度共鸣——我们的误差分析表明 25%–60% 的有符号排名误差方差可被真实细失真类型解释（且不同失真存在稳定正向/负向常数偏移），而该文从“强度非线性偏置”与“合成/真实域偏置”提供了另一侧面的解释框架；同时警示若“失真分类头”设计不当（如 D5-A2 仅加粗类辅助分类），不仅不能去偏，反而会拉大跨类与同类差距（+1.1–2.9pp 退步）。
- **训练与评测口径**：传统 BIQA 回归框架，针对单库或混库绝对 MOS 拟合，未专门针对“同源跨失真成对排序准确率”做分组审计。
- **与 Jev-IQA（单图零生成）的差异与适配边界**：Jev-IQA 采用 VLM 主干与五档分布读出，不额外引入像素级图像复原解码器；但我们可通过 `M2` 跨失真成对损失直接对齐不同失真间的系统偏移，而不必增加复杂的生成式伪参考模块。

## 📚 BibTeX
```bibtex
@inproceedings{zhou2024distortiondebiased,
  title={Towards Distortion-Debiased Blind Image Quality Assessment},
  author={Zhou, Lize and Wang, Xiaoqi and Xiong, Jian and Long, Xianzhong and Gao, Hao},
  booktitle={Proceedings of the ACM International Conference on Multimedia (ACM MM)},
  year={2024}
}
```
