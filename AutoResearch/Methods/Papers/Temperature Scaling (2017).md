---
type: paper
title: "On Calibration of Modern Neural Networks"
year: 2017
venue: "ICML 2017"
category: "置信度校准与分布外退化 (Calibration & Shift)"
tags:
  - calibration
  - uncertainty
  - paper
---

# Temperature Scaling (2017)

> **论文标题**：*On Calibration of Modern Neural Networks*  
> **作者**：Chuan Guo, Geoff Pleiss, Yu Sun, Kilian Q. Weinberger  
> **发表会议/期刊**：ICML 2017 (PMLR Vol. 70)  
> **标识符**：arXiv:1706.04599  
> **所属模块**：M7（成对比较风险、选择性排序与校准）

## 🔗 关联笔记
- [[Uncertainty Under Shift (2019)]] — 揭示温度缩放在分布偏移下会系统性失效
- [[SingVL S1 (2026)]] — System-1 软选择 logits 通过温度或先验校准单步概率
- [[SCOPE (2026)]] — 成对比较中仅靠单调缩放无法消除顺序偏置

## 📎 原论文与代码链接
- **在线原文**：[On Calibration of Modern Neural Networks](https://arxiv.org/abs/1706.04599)
- **代码/主页**：[https://github.com/gpleiss/temperature_scaling](https://github.com/gpleiss/temperature_scaling)

## 📖 核心方法与主要发现
- **发现现代网络普遍过度自信**：尽管深度残差网络准确率更高，其置信度校准误差（ECE）显著恶化；模型深度、宽度增加与 Weight Decay、Batch Normalization 均会推高过自信倾向。
- **单参数后处理温度缩放（Temperature Scaling）**：在冻结主干与分类头的前提下，对 softmax 前的 logits 除以单个标量温度参数 $T>0$（$p = \mathrm{softmax}(z/T)$），在保留全部排序与 $\arg\max$ 准确率的同时最小化验证集 NLL。
- **同分布 ECE 大幅下降**：在 CIFAR-100（ResNet-110 with Stochastic Depth）上，温度缩放将未校准模型的 ECE 从 **12.67%** 降至 **0.96%**（显著优于 Histogram Binning 的 2.46%、Isotonic Regression 的 4.16% 与 Matrix Scaling 的 20.09%）。
- **尺度无关性与局限**：在 1,000 类 ImageNet 上仅优化 1 个参数即可稳定收敛；但本质为单调保序变换，既不能改变样本间置信度相对排序，也无法修正分布外偏移导致的错误率骤增。

## 🎯 对 Jev-IQA 的启示、可比口径与边界
- **可借鉴机制 / 证伪依据**：为 D6 实证提供直接理论背书——Temperature Scaling 仅调整源域边际概率标尺，无法改善 `AUROC` / `AURC`（不改变相对风险排序），且在跨库移位（KonIQ 2.1% vs external-5 42.3%）下源域拟合的温度/标尺完全无法迁移。
- **训练与评测口径**：后处理校准基线需报告同域与跨域 ECE、NLL 与 Brier Score，并严格区分“绝对概率校准”与“排序区分度”。
- **与 Jev-IQA（单图零生成）的差异与适配边界**：原文面向多类分类 logits；在 Jev-IQA 成对比较中，单边分数差 $|\Delta|$ 的单调温度缩放等价于恒等排序，不能击败 $|\Delta|$ 本身，必须引入非单调、特征感知或分布重合度信号。

## 📚 BibTeX
```bibtex
@inproceedings{guo2017calibration,
  title     = {On Calibration of Modern Neural Networks},
  author    = {Guo, Chuan and Pleiss, Geoff and Sun, Yu and Weinberger, Kilian Q.},
  booktitle = {Proceedings of the 34th International Conference on Machine Learning (ICML)},
  year      = {2017},
  note      = {arXiv:1706.04599}
}
```
