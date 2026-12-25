---
type: paper
title: "Model Soups: Averaging Weights of Multiple Fine-Tuned Models Improves Accuracy Without Increasing Inference Time"
year: 2022
venue: "ICML 2022"
category: "抗遗忘与权重空间插值 (Anti-Forgetting & Weight Interpolation)"
tags:
  - Model-Soups
  - Weight-Averaging
  - M4
  - paper
---

# Model Soups (2022)

> **论文标题**：*Model Soups: Averaging Weights of Multiple Fine-Tuned Models Improves Accuracy Without Increasing Inference Time*  
> **作者**：Mitchell Wortsman, Gabriel Ilharco, Samir Yitzhak Gadre, Rebecca Roelofs, Raphael Gontijo-Lopes, Ari S. Morcos, Hongseok Namkoong, Ali Farhadi, Yair Carmon, Simon Kornblith, Ludwig Schmidt  
> **发表会议/期刊**：International Conference on Machine Learning (ICML), PMLR Vol. 162, pp. 23965–23998, 2022  
> **标识符**：arXiv:2203.05482  
> **所属模块**：M4（抗遗忘、权重空间插值与多域合并）

## 🔗 关联笔记
- [[WiSE-FT (2022)]] — 零样本与微调两点线性插值；Model Soups 将其扩展至多组微调模型权重平均
- [[LoRA (2022)]] — 多个 LoRA 适配器（或跨失真域/超参训练的 LoRA）可直接做权重空间加权平均
- [[UNIQUE (2021)]] — 若不直接混合数据，亦可通过跨 IQA 库单训模型再进行 Soup 权重融合作为对比方案

## 📎 原论文与代码链接
- **在线原文**：[Model Soups (arXiv)](https://arxiv.org/abs/2203.05482) · [PMLR Vol. 162](https://proceedings.mlr.press/v162/wortsman22a.html)
- **代码/主页**：[mlfoundations/model-soups](https://github.com/mlfoundations/model-soups)

## 📖 核心方法与主要发现
- **线性模式连通性与权重平均**：从同一预训练模型出发、采用不同超参数（学习率、数据增强、训练步数等）微调得到的多个模型往往落在同一平坦损失盆地内，直接对参数取平均可在**不增加任何推理时间或显存**的前提下获得类似集成（Ensemble）的精度与置信度校准收益。
- **两种实用配方**：
  - **Uniform Soup**：直接等权平均所有候选微调检查点；
  - **Greedy Soup**：按验证集精度降序排列模型，仅当加入某模型后当前 Soup 在验证集上严格提升时才纳入平均，避免差模型拖累。
- **定量标杆结果**：对 JFT-3B 预训练的 **ViT-G/14** 超参扫描结果制作 Greedy Soup，在 ImageNet 上达到 **90.94% Top-1 准确率**，同时在 ImageNet-V2 / R / Sketch / A / ObjectNet 五大 OOD 分布偏移基准上全面优于单模型最优解。

## 🎯 对 Jev-IQA 的启示、可比口径与边界
- **可借鉴机制 / 证伪依据**：除与 $\theta_0$ 做两点插值（WiSE-FT）外，可对不同训练阶段（或不同失真域子集：自然失真 KonIQ vs 合成失真 KADID vs AIGC）得到的 LoRA 检查点构造 **Greedy Soup**，同时提升 OOD 泛化与概率校准（降低单模型过拟合带来的熵坍缩）。
- **训练与评测口径**：Greedy Soup 依赖明确的验证集准则；在 IQA 场景中，若仅用 KonIQ 验证集做 Greedy 筛选，可能偏向 ID，需在包含 OOD 代理集或校准指标（ECE/Error-AUROC）的复合判据上验证合并权重。
- **与 Jev-IQA（单图零生成）的差异与适配边界**：当跨库目标（如合成失真 vs AIGC 美学偏好）存在尺度映射或梯度冲突时，直接 Uniform Soup 易退化，需在统一尺度/软分布对齐后进行低学习率近邻微调再融合。

## 📚 BibTeX
```bibtex
@inproceedings{wortsman2022modelsoups,
  title     = {Model Soups: Averaging Weights of Multiple Fine-Tuned Models Improves Accuracy Without Increasing Inference Time},
  author    = {Wortsman, Mitchell and Ilharco, Gabriel and Gadre, Samir Yitzhak and Roelofs, Rebecca and Gontijo-Lopes, Raphael and Morcos, Ari S. and Namkoong, Hongseok and Farhadi, Ali and Carmon, Yair and Kornblith, Simon and Schmidt, Ludwig},
  booktitle = {Proceedings of the 39th International Conference on Machine Learning (ICML)},
  series    = {Proceedings of Machine Learning Research},
  volume    = {162},
  pages     = {23965--23998},
  year      = {2022},
  publisher = {PMLR}
}
```
