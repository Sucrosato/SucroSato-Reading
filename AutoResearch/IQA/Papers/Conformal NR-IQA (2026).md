---
type: paper
title: "Conformal No-Reference Image Quality Assessment With Entropy-Adaptive Prediction Intervals"
year: 2026
venue: "IEEE Signal Processing Letters 2026"
category: "MLLM与不确定度校准 IQA 前沿 (MLLM & Uncertainty IQA)"
tags:
  - IQA
  - conformal-prediction
  - uncertainty
  - paper
---

# Conformal NR-IQA (2026)

> **论文标题**：*Conformal No-Reference Image Quality Assessment With Entropy-Adaptive Prediction Intervals*  
> **作者**：Yu-Jin Han, Taewan Kim  
> **发表会议/期刊**：IEEE Signal Processing Letters, 2026  
> **标识符**：DOI: 10.1109/LSP.2026.3745021  
> **所属模块**：M8（2025–2026 同期竞品防撞车扫描） / M7（不确定度校准）

## 🔗 关联笔记
- [[Conformal Poset Prediction (2026)]] — 同属保形预测路线，本文做单图 MOS 区间，后者做排序偏序
- [[Uncertainty Under Shift (2019)]] — 针对分布偏移提出分组校准与似然比加权补救
- [[SingVL S1 (2026)]] — 可直接外接为训练免费的保形预测区间包装器

## 📎 原论文与代码链接
- **在线原文**：[IEEE Signal Processing Letters (DOI: 10.1109/LSP.2026.3745021)](https://doi.org/10.1109/LSP.2026.3745021)
- **代码/主页**：待核实（IEEE SPL 短文未附独立公开仓库）

## 📖 核心方法与主要发现
- **免重训保形包装器（Conformal Wrapper）**：将任意预训练 NR-IQA 点估计模型转换为带**有限样本覆盖率保证**（Finite-Sample Coverage Guarantee）的 MOS 预测区间，除可交换性外无需强分布假设，也不重训主模型。
- **局部熵自适应区间缩放**：区间半宽由校准分位数乘以**免训练图像级尺度因子**确定，该尺度从亮度、纹理与对比度的**局部熵空间非均匀性**中提取，与不可观测的人类评分标准差（SOS）高度正相关，为清晰低歧义图像提供更窄更紧致的区间。
- **失真分组校准与偏移加权扩展**：通过按失真类型做分组条件校准（Per-Group Calibration），并在分布偏移下引入似然比加权（Likelihood-Ratio Weighting）维持覆盖率有效性。

## 🎯 对 Jev-IQA 的启示、可比口径与边界
- **可借鉴机制 / 证伪依据**：与 Jev-IQA 形成“正交互补 + 高度警惕防撞车”关系！
  - **直接可用机制**：局部空间熵非均匀性（亮度/纹理/对比度）是**完全正交于网络输出分数 $|\Delta|$ 的免训练图像物理特征**；在相同模型分数差 $|\Delta|$ 下，若至少一方局部熵空间非均匀性极高（局部区域极模糊/极不均，导致人类评分标准差大），成对误排风险显著升高——这为击败 $|\Delta|$ 提供了强有力的无训练物理特征候选！
  - **偏移处理警示**：其明确指出在跨库偏移下需要似然比加权（否则源域分位数同样失真），直接呼应 D6 发现。
- **训练与评测口径**：NR-IQA 区间覆盖率（Marginal / Group Coverage）、平均区间宽度（Efficiency）、与人类 SOS 的相关性；用于成对排序时可结合两图自适应区间重叠度 $\text{IoU}(I_1, I_2)$ 对比 $|\Delta|$。
- **与 Jev-IQA（单图零生成）的差异与适配边界**：本文做的是单图 MOS 回归区间包装而非多模态 System-1 架构或成对比较风险建模，不与 Jev-IQA 的核心贡献撞车，且可直接集成作为后处理对照基线。

## 📚 BibTeX
```bibtex
@article{han2026conformal,
  title   = {Conformal No-Reference Image Quality Assessment With Entropy-Adaptive Prediction Intervals},
  author  = {Han, Yu-Jin and Kim, Taewan},
  journal = {IEEE Signal Processing Letters},
  year    = {2026},
  doi     = {10.1109/LSP.2026.3745021}
}
```
