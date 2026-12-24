---
type: paper
title: "Overcoming Common Flaws in the Evaluation of Selective Classification Systems"
year: 2024
venue: "NeurIPS 2024"
category: "选择性预测评估方法学 (Selective Evaluation)"
tags:
  - selective-prediction
  - evaluation
  - AUGRC
  - paper
---

# Selective Evaluation Flaws (2024)

> **论文标题**：*Overcoming Common Flaws in the Evaluation of Selective Classification Systems*  
> **作者**：Jeremias Traub, Till J. Bungert, Carsten T. Lüth, Michael Baumgartner, Klaus H. Maier-Hein, Lena Maier-Hein, Paul F. Jäger  
> **发表会议/期刊**：NeurIPS 2024  
> **标识符**：arXiv:2407.01032 / DOI: 10.52202/079017-0076  
> **所属模块**：M7（成对比较风险、选择性排序与校准）

## 🔗 关联笔记
- [[Selective Classification (2017)]] — 指出其沿用的传统 AURC 指标存在结构性评测偏差
- [[ConfidNet (2019)]] — 重新评估主流失败检测置信度函数在新指标下的排名
- [[SCOPE (2026)]] — 同样关注固定风险约束下不同选择函数的严格评测口径

## 📎 原论文与代码链接
- **在线原文**：[Overcoming Common Flaws in the Evaluation of Selective Classification Systems](https://arxiv.org/abs/2407.01032)
- **代码/主页**：[https://github.com/IML-DKFZ/fd-shifts](https://github.com/IML-DKFZ/fd-shifts)

## 📖 核心方法与主要发现
- **揭示传统 AURC 的核心缺陷**：系统提出多阈值选择性评估指标必须满足的 5 项基本准则（任务对齐性、可解释性、灵活性等），证明广泛使用的 **AURC（Area Under Risk-Coverage Curve）** 隐含“所有覆盖率均匀加权”与极端低覆盖率放大效应，违背实际业务风险意义。
- **提出新指标 AUGRC**：定义 **Area under the Generalized Risk-Coverage curve（AUGRC）**，其曲线纵轴为**广义风险（即未检测到的失败率：错误且未被拒答的样本占总样本比例）**，面积直接解释为**所有置信阈值下的平均未检出失败风险**。
- **大规模重排实证**：在 **6 个基准数据集、13 种置信度评分函数** 上进行系统测试，采用 AUGRC 后在 **6 个数据集中的 5 个** 上改变了各方法之间的优劣排序，证明传统评估口径会系统性误导算法选型。

## 🎯 对 Jev-IQA 的启示、可比口径与边界
- **可借鉴机制 / 证伪依据**：对 Jev-IQA 的成对比较拒答评测具有直接方法论约束力！在比较“新风险信号 vs $|\Delta|$”时，不应只报单个 AUROC 或存在低覆盖率畸变的 AURC，必须同时报告 **AUGRC（平均未检出误排风险）** 以及 **高覆盖区间工作点（如 $c\in\{0.80, 0.90, 0.95\}$）的成对误排率**，防止某些只在极低覆盖率下占优的信号在全局指标上虚高。
- **训练与评测口径**：将成对比较视为二值正确/误排任务时，可直接用全数据集上的“未检出误排率 $P(\text{error} \land \text{accepted})$”对覆盖率积分计算成对 AUGRC。
- **与 Jev-IQA（单图零生成）的差异与适配边界**：AUGRC 属于纯评测指标框架，不依赖模型结构，可直接无痛接入 Jev-IQA 全部同库与跨库成对风险审计流水线。

## 📚 BibTeX
```bibtex
@inproceedings{traub2024overcoming,
  title     = {Overcoming Common Flaws in the Evaluation of Selective Classification Systems},
  author    = {Traub, Jeremias and Bungert, Till J. and L{\"u}th, Carsten T. and Baumgartner, Michael and Maier-Hein, Klaus H. and Maier-Hein, Lena and J{\"a}ger, Paul F.},
  booktitle = {Advances in Neural Information Processing Systems (NeurIPS)},
  year      = {2024},
  doi       = {10.52202/079017-0076},
  note      = {arXiv:2407.01032}
}
```
