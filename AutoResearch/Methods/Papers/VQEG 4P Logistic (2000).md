---
type: paper
title: "Final Report from the Video Quality Experts Group on the Validation of Objective Models of Video Quality Assessment"
year: 2000
venue: "Video Quality Experts Group (VQEG) FR-TV Phase I Report, 2000"
category: "质量评估统计协议 (IQA/VQA Evaluation Standards)"
tags:
  - IQA
  - VQA
  - evaluation-protocol
  - standard
---

# VQEG 4P Logistic (2000)

> **论文标题**：*Final Report from the Video Quality Experts Group on the Validation of Objective Models of Video Quality Assessment*  
> **作者**：A. M. Rohaly, J. Libert, P. Corriveau, A. Webster (Eds., Video Quality Experts Group)  
> **发表会议/期刊**：Video Quality Experts Group (VQEG) FR-TV Phase I Final Report, March 2000  
> **标识符**：VQEG Phase I FR-TV Report (Mar. 2000)  
> **所属模块**：M1 / M2（IQA 标准化评测协议引用）

## 🔗 关联笔记
- [[IQA（图像质量评估）]] — 奠定 IQA/VQA 领域在计算 PLCC 与 RMSE 前执行单调 Logistic 非线性映射的行业标准
- [[LIVE IQA (2006)]] — Sheikh, Sabir & Bovik (IEEE TIP 2006) 将 VQEG 4参数/5参数 Logistic 映射正式推广为静止图像质量评估（LIVE/CSIQ/TID/KonIQ）的标准评测流程

## 📎 原论文与代码链接
- **在线原文**：[VQEG FR-TV Phase I Project Page](https://www.vqeg.org/projects/frtv-phase-i/)
- **代码/主页**：[ITU Study Group Reference / VQEG](https://www.itu.int/)

## 📖 核心方法与主要发现
- **非线性映射必要性**：客观质量模型预测值（如 PSNR、SSIM、神经网络回归输出或五档期望分 $\hat{s}$）往往与人类主观评分（MOS/DMOS）之间存在尺度偏移或两端饱和的非线性压缩关系。若直接计算线性相关性会低估具有良好单调排序能力的模型精度。
- **4 参数 Logistic 单调映射（4PL）**：VQEG 与后续 IQA 文献广泛采用 4 参数 Sigmoid 函数将预测分 $s$ 映射至主观 MOS 空间：
  $$\hat{y}_{\text{4p}}(s) = \frac{\beta_1 - \beta_2}{1 + \exp\left(-\frac{s - \beta_3}{|\beta_4|}\right)} + \beta_2$$
  其中 $\beta_1, \beta_2$ 控制上下渐近线，$\beta_3$ 为拐点位置，$\beta_4$ 控制斜率尺度。
- **5 参数广义 Logistic 映射（5PL）**：在 [[LIVE IQA (2006)]]（Sheikh 等, TIP 2006）中进一步引入线性修正项构成 5 参数形式，以拟合分数两端的非对称压缩与残余线性趋势：
  $$\hat{y}_{\text{5p}}(s) = b_1 \left(\frac{1}{2} - \frac{1}{1 + \exp(b_2 (s - b_3))}\right) + b_4 s + b_5$$
- **评测指标解耦**：完成非线性映射后再计算 **PLCC**（Pearson 线性相关系数）与 **RMSE**；而 **SRCC**（Spearman 秩相关系数）与 **KRCC**（Kendall 秩相关系数）仅依赖排序单调性，不受任何严格单调 Logistic 映射影响。

## 🎯 对 Jev-IQA 的启示、可比口径与边界
- **可借鉴机制 / 证伪依据**：Jev-IQA 评测脚本严格遵循该协议报告 `PLCC_4p`（基于 4PL 拟合后的 Pearson 相关系数），同时并列报告原始 MAE 与温度缩放校准指标（`TS-NLL`、`TS-ECE`），避免单靠非线性拟合后的 PLCC 掩盖绝对分值偏移或概率过自信问题。
- **训练与评测口径**：不同 IQA 论文对 4PL 与 5PL 的拟合实现（如 `scipy.optimize.curve_fit` 初值设置与边界约束）可能造成小数点后第 3–4 位微小差异；而 **SRCC** 具有严格单调映射不变性，是跨论文横向对照最稳健的主指标。
- **与 Jev-IQA（单图零生成）的差异与适配边界**：属后处理评估标准，与模型前向推理形式无关。

## 📚 BibTeX
```bibtex
@techreport{vqeg2000final,
  author={Rohaly, A. M. and Libert, J. and Corriveau, P. and Webster, A.},
  title={Final Report from the Video Quality Experts Group on the Validation of Objective Models of Video Quality Assessment},
  institution={Video Quality Experts Group (VQEG)},
  year={2000},
  month={March},
  note={FR-TV Phase I}
}
```
