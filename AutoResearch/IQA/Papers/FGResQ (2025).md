---
type: paper
title: "Fine-grained Image Quality Assessment for Perceptual Image Restoration"
year: 2025
venue: "arXiv 2025 (AAAI Accepted)"
category: "细粒度复原质量排序 (Fine-grained Restoration IQA)"
tags:
  - IQA
  - fine-grained-IQA
  - restoration-artifacts
  - pairwise-ranking
  - paper
---

# FGResQ (2025)

> **论文标题**：*Fine-grained Image Quality Assessment for Perceptual Image Restoration*  
> **作者**：Xiangfei Sheng, Xiaofeng Pan, Zhichao Yang, Pengfei Chen, Leida Li  
> **发表会议/期刊**：arXiv 2025（AAAI 录用）  
> **标识符**：arXiv:2508.14475  
> **所属模块**：M5 / M6（同源细粒度复原质量排序、粗细双任务协同监督）

## 🔗 关联笔记
- [[PIPAL (2020)]] — 前序复原 IQA 基准，FGResQ 进一步拓展至六类复原任务并引入直接细粒度成对偏好
- [[A-FINE (2025)]] — 聚焦参考图不完美与扩散增强，FGResQ 聚焦六大复原任务内的细粒度成对排序
- [[DeQA-Score (2025)]] — 同样结合分布/回归与成对排序损失

## 📎 原论文与代码链接
- **在线原文**：[Fine-grained Image Quality Assessment for Perceptual Image Restoration](https://arxiv.org/abs/2508.14475)
- **代码/主页**：[https://github.com/sxfly99/FGResQ](https://github.com/sxfly99/FGResQ) · [https://sxfly99.github.io/FGResQ-Home/](https://sxfly99.github.io/FGResQ-Home/)

## 📖 核心方法与主要发现
- **FGRestore 细粒度复原数据集**：针对超分辨、去模糊、去噪、去雾、去雨及混合复原 6 大图像复原任务构建 **18,408 张复原图像**与 **30,886 条同源细粒度成对人类偏好标注**，专门捕捉不同复原算法之间微小的伪影与质感差异。
- **粗粒度分数回归 + 细粒度质量排序协同（FGResQ）**：在模型训练中联合施加全局绝对质量回归与同源复原对的细粒度排序监督，避免单一标量 MSE 丢失微小优势的序关系。
- **定量提升**：在 FGRestore 全任务基准上，FGResQ 取得平均 **SRCC 0.703 / PLCC 0.717 / 成对排序 ACC 0.752**（其中去模糊 SRCC 0.821、去噪 ACC 0.713、去雨 ACC 0.721），全面优于主流 FR-IQA 与 NR-IQA 基线。

## 🎯 对 Jev-IQA 的启示、可比口径与边界
- **可借鉴机制 / 证伪依据**：与 Jev-IQA `M2` 假说在机制上高度一致——仅仅监督单图绝对分数回归（类似 `M0`）不足以分清“同一参考图在不同处理/算法下的细粒度优劣”；只有显式加入**同源跨操作/跨算法成对排序监督**，才能迫使单图输出头校准细微伪影之间的相对刻度。
- **训练与评测口径**：FGRestore 同时报告 SRCC/PLCC 与成对比较 ACC，与 Jev-IQA 12-24 方案中“主指标看同源跨操作正确率，同时监护真实图 SRCC 不退化”完全对齐。
- **与 Jev-IQA（单图零生成）的差异与适配边界**：FGResQ 为专用视觉架构且针对六大复原任务全监督微调；Jev-IQA 保持冻结前向推理协议与通用多模态预训练主干，可将 PIPAL（以及后续 FGRestore）作为“冻结后零样本跨操作盲测集”检验 `M2` 学到的跨失真去偏能力是否迁移至真实复原算法伪影。

## 📚 BibTeX
```bibtex
@article{sheng2025fgresq,
  title={Fine-grained Image Quality Assessment for Perceptual Image Restoration},
  author={Sheng, Xiangfei and Pan, Xiaofeng and Yang, Zhichao and Chen, Pengfei and Li, Leida},
  journal={arXiv preprint arXiv:2508.14475},
  year={2025}
}
```
