---
type: paper
title: "What Uncertainties Do We Need in Bayesian Deep Learning for Computer Vision?"
year: 2017
venue: "NeurIPS 2017"
category: "认知与偶然不确定度分解 (Aleatoric & Epistemic)"
tags:
  - aleatoric-uncertainty
  - epistemic-uncertainty
  - heteroscedastic
  - paper
---

# Heteroscedastic Uncertainty (2017)

> **论文标题**：*What Uncertainties Do We Need in Bayesian Deep Learning for Computer Vision?*  
> **作者**：Alex Kendall, Yarin Gal  
> **发表会议/期刊**：NeurIPS 2017  
> **标识符**：arXiv:1703.04977  
> **所属模块**：M7（成对比较风险、选择性排序与校准）

## 🔗 关联笔记
- [[Deep Evidential Regression (2020)]] — 以单次前向 NIG 先验取代 MC-Dropout 采样来同时输出双不确定度
- [[DEUP (2023)]] — 分析基于方差的认知不确定度在模型失配时的不足
- [[PURM (2025)]] — 将异方差高斯输出引入 Bradley-Terry 成对奖励建模

## 📎 原论文与代码链接
- **在线原文**：[What Uncertainties Do We Need in Bayesian Deep Learning for Computer Vision?](https://arxiv.org/abs/1703.04977)
- **代码/主页**：[https://github.com/alexgkendall/SegNet-Uncertainty](https://github.com/alexgkendall/SegNet-Uncertainty)

## 📖 核心方法与主要发现
- **双源不确定度统一建模**：在计算机视觉中严格区分 **输入依赖的异方差偶然不确定度（Heteroscedastic Aleatoric Uncertainty）**（观测噪声/标注歧义，加数据不可消除）与 **认知不确定度（Epistemic Uncertainty）**（参数知识匮乏，OOD 区域高企，通过 MC-Dropout 采样估计）。
- **异方差高斯负对数似然（Learned Loss Attenuation）**：回归头同时输出均值 $\hat{y}$ 与方差 $\hat{\sigma}^2$，损失为 $\frac{1}{2\hat{\sigma}^2}\|y-\hat{y}\|^2 + \frac{1}{2}\log \hat{\sigma}^2$，自动降低模糊/强噪声标注的梯度权重，提升模型鲁棒性。
- **视觉基准性能**：结合两种不确定度在 CamVid 语义分割达到 **67.5%** mean IoU，在 NYU Depth v2 单目深度估计取得 **0.506** RMSE 与 **0.110** 相对误差。

## 🎯 对 Jev-IQA 的启示、可比口径与边界
- **可借鉴机制 / 证伪依据**：精确诊断了为何当前 Jev-IQA 的“分布方差 $V_1+V_2$”几乎无法打败 $|\Delta|$：标准软分布输出的方差 $V$ 与偶然不确定度（即人类标注分歧 $\sigma_{\text{MOS}}$）混杂，而在跨域（OOD）图像上，缺乏 MC-Dropout / 表征距离支撑的方差头容易随偏移一起“自信地坍缩”，无法真正捕捉模型**认知失误风险**。
- **训练与评测口径**：回归不确定度评估应分别检验其与人类打分标准差（SOS）的相关性（偶然）及 OOD/误排检测能力（认知）。
- **与 Jev-IQA（单图零生成）的差异与适配边界**：Jev-IQA 严守 System-1 单次前向（禁止多次 MC-Dropout 采样），因此若引入认知不确定度，需借助单前向确定性特征（如 [[Deep Evidential Regression (2020)]] 的证据头或表征流形距离），而非多次随机前向。

## 📚 BibTeX
```bibtex
@inproceedings{kendall2017uncertainties,
  title     = {What Uncertainties Do We Need in Bayesian Deep Learning for Computer Vision?},
  author    = {Kendall, Alex and Gal, Yarin},
  booktitle = {Advances in Neural Information Processing Systems (NeurIPS)},
  year      = {2017},
  note      = {arXiv:1703.04977}
}
```
