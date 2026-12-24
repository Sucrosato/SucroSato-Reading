---
type: paper
title: "Massive Online Crowdsourced Study of Subjective and Objective Picture Quality"
year: 2016
venue: "IEEE Transactions on Image Processing (TIP) 2016"
category: "基准数据集与真实失真 (Benchmarks & Authentic NR-IQA)"
tags:
  - IQA
  - paper
  - NR-IQA
  - Dataset
---

# LIVE-WILD (2016)

> **论文标题**：*Massive Online Crowdsourced Study of Subjective and Objective Picture Quality*  
> **作者**：Deepti Ghadiyaram, Alan C. Bovik  
> **发表会议/期刊**：IEEE Transactions on Image Processing (TIP), Vol. 25, No. 1, pp. 372–387, 2016  
> **标识符**：DOI: `10.1109/TIP.2015.2500021`  
> **所属模块**：M1（核心基准数据集引用）

## 🔗 关联笔记
- [[IQA（图像质量评估）]] — 真实失真盲图像质量评估（In-the-Wild NR-IQA）的奠基性众包数据库
- [[KonIQ-10k (2020)]] — 继承 LIVE-WILD 众包范式并将其从千级规模扩展至万级（10,073 张）
- [[SPAQ (2020)]] — 进一步针对智能手机摄影扩展至 11,125 张与多属性标注

## 📎 原论文与代码链接
- **在线原文**：[Massive Online Crowdsourced Study of Subjective and Objective Picture Quality (IEEE Xplore / DOI)](https://doi.org/10.1109/TIP.2015.2500021)
- **代码/主页**：[LIVE In the Wild Image Quality Challenge Database](https://live.ece.utexas.edu/research/ChallengeDB/index.html)

## 📖 核心方法与主要发现
- **真实复合失真采集**：针对早期的 [[LIVE IQA (2006)]] 等合成失真库无法反映真实移动拍摄场景中多因素耦合退化的局限，构建了 **LIVE In the Wild Image Quality Challenge Database**（文献中常简称 **LIVE-WILD**、**LIVE-itW**、**LIVEC** 或 **CLIVE**）。
- **数据规模与标注质量**：共包含 **1,162 张**由各类移动终端在自然环境下真实拍摄的图像；通过 Amazon Mechanical Turk 组织大规模在线众包主观实验，吸引超过 **8,100 名**独立评分者贡献了 **350,000+ 条**主观评分（平均每张图像约 175 条评分）。
- **MOS 量纲与分布**：主观质量分数（MOS）范围约为 **0–100**（实际分布约 3.42–92.43），覆盖低照度噪点、运动模糊、失焦、过曝欠曝及存储重压缩等真实复合失真。
- **跨库基准地位**：在现代 NR-IQA 与 MLLM-IQA（如 [[Q-Align (2024)]]、[[DeQA-Score (2025)]]、[[Q-Insight (2025)]]）中，全库 **1,162 张**图像通常作为**纯零样本跨域泛化**（KonIQ 训练 → LIVE-WILD 测试）的核心真实失真测试集。

## 🎯 对 Jev-IQA 的启示、可比口径与边界
- **可借鉴机制 / 证伪依据**：在 Jev-IQA 的四库核心测试矩阵中，LIVE-WILD 用于检验 KonIQ-7k 单库微调模型在跨源真实移动拍摄分布下的排序与不确定性校准保持能力（例如 `D3-V2` 在 LIVE-WILD 上达到 SRCC `0.8848`、`PLCC_4p` `0.9122`、方差风险 AUROC `0.6865`）。
- **训练与评测口径**：与 `Data-DeQA-Score/LIVE-WILD` 全库 **1,162 张**测试清单一致；需注意部分早期论文（如 [[UNIQUE (2021)]]、[[LIQE (2023)]]）会对其做 80/20 库内划分或联合训练，不可与纯 KonIQ 训练后的零样本跨域 SRCC 直接混比。
- **与 Jev-IQA（单图零生成）的差异与适配边界**：属单图真实失真评测标准库，无参考图，完全契合 Jev-IQA 单图单步前向评测范式。

## 📚 BibTeX
```bibtex
@article{ghadiyaram2016massive,
  author={Ghadiyaram, Deepti and Bovik, Alan C.},
  journal={IEEE Transactions on Image Processing},
  title={Massive Online Crowdsourced Study of Subjective and Objective Picture Quality},
  year={2016},
  volume={25},
  number={1},
  pages={372--387},
  doi={10.1109/TIP.2015.2500021}
}
```
