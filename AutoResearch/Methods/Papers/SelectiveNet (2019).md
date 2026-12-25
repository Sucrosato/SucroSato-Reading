---
type: paper
title: "SelectiveNet: A Deep Neural Network with an Integrated Reject Option"
year: 2019
venue: "ICML 2019"
category: "选择性预测与拒绝选项 (Selective Prediction)"
tags:
  - selective-prediction
  - architecture
  - paper
---

# SelectiveNet (2019)

> **论文标题**：*SelectiveNet: A Deep Neural Network with an Integrated Reject Option*  
> **作者**：Yonatan Geifman, Ran El-Yaniv  
> **发表会议/期刊**：ICML 2019 (PMLR Vol. 97)  
> **标识符**：arXiv:1901.09192  
> **所属模块**：M7（成对比较风险、选择性排序与校准）

## 🔗 关联笔记
- [[Selective Classification (2017)]] — 从冻结主干的后处理拒答升级为联合优化表征的选择头
- [[ConfidNet (2019)]] — 同样引入辅助头预测失败风险，但直接以真实类别概率 TCP 为监督目标
- [[DEUP (2023)]] — 用二级预测器显式拟合样本级超额风险

## 📎 原论文与代码链接
- **在线原文**：[SelectiveNet: A Deep Neural Network with an Integrated Reject Option](https://arxiv.org/abs/1901.09192)
- **代码/主页**：[https://github.com/geifmany/SelectiveNet](https://github.com/geifmany/SelectiveNet)

## 📖 核心方法与主要发现
- **端到端三头协同架构**：共享主干特征之上并行设置主预测头 $f(x)$、选择头 $g(x)\in[0,1]$ 与辅助全覆盖预测头 $h(x)$，避免 $f(x)$ 因过度忽略难样本而丧失底层表征能力。
- **覆盖约束下的选择性损失**：优化覆盖加权经验风险加上二次惩罚项 $\lambda \max(0, c - \hat{\phi}(g))^2$，显式引导特征空间为特定目标覆盖率 $c$ 做可分性重排。
- **分类与回归双验证**：在 CIFAR-10（0.75 覆盖率相比 MC-Dropout 相对降险 **26.8%**；0.95 覆盖率相比 SR 降险 **8.5%**）与 SVHN（0.80 覆盖率相对提升 **14.07%**）上大幅领先后处理基线；在 Concrete 连续回归任务中 0.70 覆盖率下相对 MC-Dropout 降 MSE **17.09%**（27.94 vs 33.70）。

## 🎯 对 Jev-IQA 的启示、可比口径与边界
- **可借鉴机制 / 证伪依据**：揭示了一个关键机理——若模型仅用标准回归/软标签交叉熵训练，其隐表征未针对“区分高风险 vs 低风险比较对”进行优化（这解释了为何单用现成 $V_1+V_2$ 对 $|\Delta|$ 仅有 <0.15pp 微弱增益）。可在冻结或微调 `SingVL_S1_4B` 时引入针对成对误排的专用选择头/成对风险损失。
- **训练与评测口径**：选择头必须配辅助全覆盖头防表征坍缩，并在目标覆盖率区间 $\{0.5, 0.7, 0.8, 0.9\}$ 验证对比基线。
- **与 Jev-IQA（单图零生成）的差异与适配边界**：SelectiveNet 针对单样本固定覆盖率训练，若移植至成对比较风险，需从成对输入差异特征 $(h_1, h_2, |h_1-h_2|, \Delta)$ 构造成对选择头 $g(x_1, x_2)$，同时需警惕在训练域覆盖率约束下对跨域偏移的泛化边界。

## 📚 BibTeX
```bibtex
@inproceedings{geifman2019selectivenet,
  title     = {SelectiveNet: A Deep Neural Network with an Integrated Reject Option},
  author    = {Geifman, Yonatan and El-Yaniv, Ran},
  booktitle = {Proceedings of the 36th International Conference on Machine Learning (ICML)},
  year      = {2019},
  note      = {arXiv:1901.09192}
}
```
