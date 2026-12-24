---
type: paper
title: "Robust Fine-Tuning of Zero-Shot Models"
year: 2022
venue: "CVPR 2022"
category: "抗遗忘与权重空间插值 (Anti-Forgetting & Weight Interpolation)"
tags:
  - WiSE-FT
  - OOD-Robustness
  - M4
  - paper
---

# WiSE-FT (2022)

> **论文标题**：*Robust Fine-Tuning of Zero-Shot Models*  
> **作者**：Mitchell Wortsman, Gabriel Ilharco, Jong Wook Kim, Mike Li, Simon Kornblith, Rebecca Roelofs, Raphael Gontijo-Lopes, Hannaneh Hajishirzi, Ali Farhadi, Hongseok Namkoong, Ludwig Schmidt  
> **发表会议/期刊**：IEEE/CVF Conference on Computer Vision and Pattern Recognition (CVPR), 2022, pp. 7959–7971  
> **标识符**：DOI: 10.1109/CVPR52688.2022.00780 · arXiv:2109.01903  
> **所属模块**：M4（抗遗忘、权重空间插值与跨库鲁棒性）

## 🔗 关联笔记
- [[Model Soups (2022)]] — 将零样本与微调两点权重插值进一步推广到多超参检查点的多点权重平均
- [[L2-SP (2018)]] — 训练期正则化（约束 $\theta$ 靠近 $\theta_0$）与 WiSE-FT 推理期权重空间插值形成互补
- [[LoRA (2022)]] — LoRA 权重可线性折算为 $\theta_0 + \alpha \Delta W$，天然等价于在权重空间连续调节 $\alpha$

## 📎 原论文与代码链接
- **在线原文**：[Robust Fine-Tuning of Zero-Shot Models (arXiv)](https://arxiv.org/abs/2109.01903) · [CVF Open Access](https://openaccess.thecvf.com/content/CVPR2022/html/Wortsman_Robust_Fine-Tuning_of_Zero-Shot_Models_CVPR_2022_paper.html)
- **代码/主页**：[mlfoundations/wise-ft](https://github.com/mlfoundations/wise-ft)

## 📖 核心方法与主要发现
- **分布偏移退化问题**：对 CLIP 等强零样本视觉语言模型进行常规端到端微调虽大幅提升分布内（ID）精度，却会系统性摧毁其在自然分布偏移（OOD）上的零样本鲁棒性。
- **权重空间集成（WiSE-FT）**：直接对零样本权重 $\theta_0$ 与微调后权重 $\theta_1$ 做线性凸组合：
  $$\theta_{\text{WiSE}} = (1 - \alpha)\theta_0 + \alpha \theta_1, \quad \alpha \in [0, 1]$$
  在**零额外推理开销**下同时获取类似模型集成的鲁棒性增益。
- **ImageNet 与 5 个 OOD 偏移定量结果（CLIP ViT-L/14@336px）**：
  - Zero-Shot CLIP：ImageNet ID **76.6%**，5-OOD（ImageNetV2/R/Sketch/ObjectNet/A）均值 **73.4%**；
  - 标准端到端微调（$\alpha=1$）：ID 升至 **86.2%**，但 OOD 跌至 **68.6%**（-4.8%）；
  - **WiSE-FT（$\alpha=0.5$）**：ID 达到 **86.8%**（反超标准微调），OOD 均值飙升至 **76.9%**（比标准微调高 +8.3%，且高出零样本基线 +3.5%）。
- **$\alpha=0.5$ 的普适性**：无需针对目标 OOD 域做复杂验证集搜索，$\alpha=0.5$ 在多种骨干与数据集上均接近最优帕累托前沿。

## 🎯 对 Jev-IQA 的启示、可比口径与边界
- **可借鉴机制 / 证伪依据**：为 Jev-IQA（D2）提供零推理成本的抗跨库遗忘机制：训练结束后直接以 $(1-\alpha)\theta_0 + \alpha \theta_{\text{FT}}$（或在合并后的 LoRA 增量上缩放 $\alpha \Delta W$）插值，无需保留额外推理分支即可在 KonIQ-10k（ID）与 LIVE-Wild / AGIQA3K / KADID10K（OOD）间取得显著更优的帕累托权衡，同时抑制微调引起的概率过自信与误差分辨 AUROC 坍塌。
- **训练与评测口径**：原论文面向多分类准确率，OOD 集合为自然/素描/对抗偏移；IQA 需在连续排序指标（SRCC/PLCC）与校准指标（ECE/Error-AUROC）上检验 $\alpha$ 曲线的平滑性与帕累托最优区间。
- **与 Jev-IQA（单图零生成）的差异与适配边界**：$\theta_0$ 与 $\theta_1$ 必须共享同一初始化轨迹且在微调中未发生剧烈表征坍缩（线性模式连通性前提）。当配合训练期的 Anchor-KL（[[LwF (2017)]] 思想）与低学习率 ViT LoRA 时，$\theta_1$ 更贴近 $\theta_0$ 的局部损失盆地，WiSE-FT 插值的收益更稳定。

## 📚 BibTeX
```bibtex
@inproceedings{wortsman2022wiseft,
  title     = {Robust Fine-Tuning of Zero-Shot Models},
  author    = {Wortsman, Mitchell and Ilharco, Gabriel and Kim, Jong Wook and Li, Mike and Kornblith, Simon and Roelofs, Rebecca and Gontijo-Lopes, Raphael and Hajishirzi, Hannaneh and Farhadi, Ali and Namkoong, Hongseok and Schmidt, Ludwig},
  booktitle = {Proceedings of the IEEE/CVF Conference on Computer Vision and Pattern Recognition (CVPR)},
  pages     = {7959--7971},
  year      = {2022},
  doi       = {10.1109/CVPR52688.2022.00780}
}
```
