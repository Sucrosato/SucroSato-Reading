---
type: paper
title: "Blind Quality Assessment for in-the-Wild Images via Hierarchical Feature Fusion and Iterative Mixed Database Training"
year: 2023
venue: "IEEE JSTSP 2023"
category: "深度 CNN 无参考评估 (Deep CNN NR-IQA)"
tags:
  - IQA
  - NR-IQA
  - mixed-database-training
  - multi-scale
  - paper
---

# StairIQA (2023)

> **论文标题**：*Blind Quality Assessment for in-the-Wild Images via Hierarchical Feature Fusion and Iterative Mixed Database Training*  
> **作者**：Wei Sun, Xiongkuo Min, Danyang Tu, Siwei Ma, Guangtao Zhai  
> **发表会议/期刊**：IEEE Journal of Selected Topics in Signal Processing (JSTSP), Vol. 17, No. 6, pp. 1178–1192, 2023  
> **标识符**：DOI: 10.1109/JSTSP.2023.3270621 · arXiv:2105.14550  
> **所属模块**：M6（多库混合训练、多尺度低高层特征融合与跨库尺度兼容）

## 🔗 关联笔记
- [[UNIQUE (2021)]] — 对比：UNIQUE 采用统一 Thurstone 成对概率损失联训，StairIQA 采用迭代分库回归头
- [[KonIQ-10k (2020)]] — 主要真实场景训练与评测基准之一
- [[MANIQA (2022)]] — 同属深层多尺度特征融合方向，侧重 ViT 空间-通道注意力

## 📎 原论文与代码链接
- **在线原文**：[Blind Quality Assessment for in-the-Wild Images via Hierarchical Feature Fusion and Iterative Mixed Database Training](https://doi.org/10.1109/JSTSP.2023.3270621) · [arXiv:2105.14550](https://arxiv.org/abs/2105.14550)
- **代码/主页**：[https://github.com/sunwei925/StairIQA](https://github.com/sunwei925/StairIQA)

## 📖 核心方法与主要发现
- **阶梯状分层特征融合（Staircase Structure）**：针对传统 CNN 仅取最深层语义特征导致低层失真线索丢失的问题，将骨干网络各阶段特征通过下采样/1×1 卷积逐级对齐融合，兼顾局部细节退化与全局语义内容。
- **迭代混合数据库训练（IMDT）**：为避免直接拼接多个 IQA 数据集时因 MOS 标度/主观偏好不同引发的标签冲突，IMDT 为每个子库维护独立映射头部，并在迭代训练中交替采样各库更新共享骨干。
- **多库联合收益**：在 KonIQ-10k、SPAQ、LIVE-Wild 等真实失真库上取得 0.90+ 量级 SRCC/PLCC，并显著改善单库训练在跨库评测时的尺度漂移问题。

## 🎯 对 Jev-IQA 的启示、可比口径与边界
- **可借鉴机制 / 证伪依据**：对 Jev-IQA 极具警示意义——（1）IMDT 通过“共享骨干 + 分库回归头”隔离不同数据集的主观标尺差异，从侧面解释了为什么 Jev-IQA 在 D6 诊断中出现跨库缓存概率同值却绝对误差高达 42.29% 的尺度错配问题；（2）阶梯融合对应我们 D7 的多层视觉细节门控探索，但 D7-6 相比普通残差 D7-2 提升微弱（+0.00027 SRCC），说明单纯堆叠浅层特征并非当前跨失真比较的瓶颈。
- **训练与评测口径**：IMDT 在联合训练时需为目标库保留独立回归头，无法直接用于“未见库的绝对零样本校准”；在多库联训中，如引入 KADID 作为辅助机制库（`M0–M3`），应严格区分跨库共享表征与库内标度对齐。
- **与 Jev-IQA（单图零生成）的差异与适配边界**：Jev-IQA 坚持统一五档质量概率读出而非分库专用头；因此若采用 KonIQ + KADID 混合训练，应依靠成对相对排序（`M2`）而非绝对分数拼接来传递跨库不变的质量序关系。

## 📚 BibTeX
```bibtex
@article{sun2023stairiqa,
  title={Blind Quality Assessment for in-the-Wild Images via Hierarchical Feature Fusion and Iterative Mixed Database Training},
  author={Sun, Wei and Min, Xiongkuo and Tu, Danyang and Ma, Siwei and Zhai, Guangtao},
  journal={IEEE Journal of Selected Topics in Signal Processing},
  volume={17},
  number={6},
  pages={1178--1192},
  year={2023},
  doi={10.1109/JSTSP.2023.3270621}
}
```
