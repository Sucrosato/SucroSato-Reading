---
type: paper
title: "AGIQA-3K: An Open Database for AI-Generated Image Quality Assessment"
year: 2023
venue: "IEEE Transactions on Circuits and Systems for Video Technology (TCSVT) 2023/2024"
category: "AIGC 质量与人类偏好对齐 (AIGC Quality & Alignment)"
tags:
  - IQA
  - paper
  - AIGC-IQA
  - NR-IQA
  - Dataset
---

# AGIQA-3K (2023)

> **论文标题**：*AGIQA-3K: An Open Database for AI-Generated Image Quality Assessment*  
> **作者**：Chunyi Li, Zicheng Zhang, Haoning Wu, Wei Sun, Xiongkuo Min, Xiaohong Liu, Guangtao Zhai, Weisi Lin  
> **发表会议/期刊**：IEEE Transactions on Circuits and Systems for Video Technology (TCSVT), Vol. 34, No. 8, pp. 6833–6846, 2024 (Early Access 2023)  
> **标识符**：DOI: `10.1109/TCSVT.2023.3319020` / `arXiv:2306.04717`  
> **所属模块**：M1（核心基准数据集引用）

## 🔗 关联笔记
- [[IQA（图像质量评估）]] — 首个同时面向感知质量与图文对齐评估的开源 AIGC 生成图像质量基准
- [[ImageReward (2023)]] — 与人类偏好奖励建模并行的细粒度 AIGC 主观质量评分基准
- [[DeQA-Score (2025)]] — 作为核心跨域（Natural → AIGC）零样本测试集使用

## 📎 原论文与代码链接
- **在线原文**：[AGIQA-3K: An Open Database for AI-Generated Image Quality Assessment (arXiv:2306.04717)](https://arxiv.org/abs/2306.04717)
- **代码/主页**：[https://github.com/lcysyzxdxc/AGIQA-3k-Database](https://github.com/lcysyzxdxc/AGIQA-3k-Database)

## 📖 核心方法与主要发现
- **跨架构 AIGC 样本覆盖**：针对传统自然图像或人工失真 IQA 模型难以评估扩散/生成模型特有结构畸变与纹理违和感的问题，基于 **6 种**代表性文生图模型（覆盖 GAN、自回归与扩散架构：AttnGAN、GLIDE、DALL-E 2、Midjourney、Stable Diffusion v1.5、Stable Diffusion XL）生成共 **2,982 张** AI 生成图像（AGIs）。
- **双维度精细主观评分**：对每张生成图分别采集人类主观 MOS：1）**感知质量（Perceptual Quality）**，衡量清晰度、逼真度与伪影；2）**图文对齐度（Text-to-Image Alignment）**，衡量图像对提示词语义的忠实度，并提出对齐基线 **StairReward**。
- **跨范式评测难点**：自然真实失真（KonIQ）上微调的 MLLM 往往在 AGIQA-3K 上出现显著迁移下降（例如纯 KonIQ 微调的 `Q-Align` SRCC `0.735`、`DeQA-Score` `0.729`），说明 AIGC 结构畸变与摄影失真在底层视觉表征上存在明显鸿沟。

## 🎯 对 Jev-IQA 的启示、可比口径与边界
- **可借鉴机制 / 证伪依据**：在 Jev-IQA 中，全库 **2,982 张**图像（按感知质量 MOS 口径）是四库零样本主榜单的核心成员；实验中 `D3-V2`（纯 KonIQ 微调）在 AGIQA-3K 取得 SRCC `0.7735`（3-View TTA `0.7756`），明显高于同底座 `DeQA-Score`（`0.7447`）和 `Q-Align`（`0.7440`），且引入 Anchor-KL 抗遗忘有效保留了底座原有的 AIGC 先验。
- **训练与评测口径**：标准 NR-IQA 跨库对比（DeQA-Score、Q-Insight、Jev-IQA）均仅评测其**感知质量 MOS** 分支（全库 2,982 张，不输入生成提示词）；不可与图文对齐分或库内训练结果混淆。
- **与 Jev-IQA（单图零生成）的差异与适配边界**：仅输入生成图像本身评估感知质量，与单图零生成范式完全兼容。

## 📚 BibTeX
```bibtex
@article{li2024agiqa,
  author={Li, Chunyi and Zhang, Zicheng and Wu, Haoning and Sun, Wei and Min, Xiongkuo and Liu, Xiaohong and Zhai, Guangtao and Lin, Weisi},
  journal={IEEE Transactions on Circuits and Systems for Video Technology},
  title={AGIQA-3K: An Open Database for AI-Generated Image Quality Assessment},
  year={2024},
  volume={34},
  number={8},
  pages={6833--6846},
  doi={10.1109/TCSVT.2023.3319020}
}
```
