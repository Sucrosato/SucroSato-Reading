---
type: paper
title: "Large-Scale Crowdsourced Subjective Assessment of Picturewise Just Noticeable Difference"
year: 2022
venue: "IEEE TCSVT 2022"
category: "视觉心理物理学与最小可觉差 (Psychophysics & JND)"
tags:
  - IQA
  - JND
  - KonJND-1k
  - psychophysics
  - dataset
  - paper
---

# KonJND-1k (2022)

> **论文标题**：*Large-Scale Crowdsourced Subjective Assessment of Picturewise Just Noticeable Difference*  
> **作者**：Hanhe Lin, Guangan Chen, Mohsen Jenadeleh, Vlad Hosu, Ulf-Dietrich Reips, Raouf Hamzaoui, Dietmar Saupe  
> **发表会议/期刊**：IEEE Transactions on Circuits and Systems for Video Technology (TCSVT), Vol. 32, No. 9, pp. 5859–5873, 2022  
> **标识符**：DOI: 10.1109/TCSVT.2022.3163860  
> **所属模块**：M5（心理物理学感知阈值、JND 与同源细微失真不可分辨边界）

## 🔗 关联笔记
- [[KonIQ-10k (2020)]] — 同属康斯坦茨大学 Saupe/Lin/Hosu 团队的大规模众包视觉心理物理基准
- [[Thurstone Case V (1927)]] — 感知阈值与人类成对分辨概率的经典心理物理理论基础
- [[PIPAL (2020)]] — 对比高失真复原排序与低失真 JND 临界阈值区分

## 📎 原论文与代码链接
- **在线原文**：[Large-Scale Crowdsourced Subjective Assessment of Picturewise Just Noticeable Difference](https://doi.org/10.1109/TCSVT.2022.3163860)
- **代码/主页**：[https://github.com/angchen-dev/KonJND-1k](https://github.com/angchen-dev/KonJND-1k)（或康斯坦茨数据库主页）

## 📖 核心方法与主要发现
- **首个大规模图像级众包 JND 数据集**：包含 **1,008 张参考原图**，分别采用 **JPEG** 与 **BPG** 两种压缩编码生成退化版本，通过众包平台（AMT，503 名有效被试）采集超过 **61,000 次**图像级最小可觉差（PJND）主观阈值标定。
- **物理压缩强度与人眼感知的非线性和编码相关性**：JND 临界点（JND#1）对应的压缩参数 QF/QP 在不同纹理复杂度图像上呈显著分布差异，且 JPEG 与 BPG 在相近客观失真（PSNR/SSIM）下的视觉不可感知阈值并不相同。
- **客观指标在亚阈值区间的失灵与平局本质**：在 JND 阈值以下（视觉无损区），物理失真强度变化不会引起人类感知质量变化，强行按物理强度排序会引入与主观感知无关的伪监督信号。

## 🎯 对 Jev-IQA 的启示、可比口径与边界
- **可借鉴机制 / 证伪依据**：为 Jev-IQA 12-24 发现提供了心理物理学依据——（1）同一参考图经“轻度 JPEG vs 轻度 BPG/JPEG2000”压缩后，人眼往往进入 JND 临界平局或反超区间，单纯依靠“物理压缩参数单调排序”（如 D5-AR）在阈值附近必然与人类 MOS 产生冲突；（2）在 `M1–M3` 设计中对近似平局（near-tie）使用软目标（soft target）并单独分桶报告，正是尊重 JND 不确定带（zone of uncertainty）的严格做法。
- **训练与评测口径**：KonJND-1k 测量的是参考图与压缩图之间的“是否可见差异”二分临界点，而非跨失真之间的连续 MOS 偏好。
- **与 Jev-IQA（单图零生成）的差异与适配边界**：JND 实验通常是原图与失真图并行闪现/并排比较（接近全参考设定）；在单图 NR-IQA 场景下，模型无法看到无损原图，因此难以精确判定极微弱压缩是否处于 JND 以下，评估指标中必须对近乎平局对做软化或分桶拆解。

## 📚 BibTeX
```bibtex
@article{lin2022konjnd1k,
  title={Large-Scale Crowdsourced Subjective Assessment of Picturewise Just Noticeable Difference},
  author={Lin, Hanhe and Chen, Guangan and Jenadeleh, Mohsen and Hosu, Vlad and Reips, Ulf-Dietrich and Hamzaoui, Raouf and Saupe, Dietmar},
  journal={IEEE Transactions on Circuits and Systems for Video Technology},
  volume={32},
  number={9},
  pages={5859--5873},
  year={2022},
  doi={10.1109/TCSVT.2022.3163860}
}
```
