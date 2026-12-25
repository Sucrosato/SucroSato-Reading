---
type: paper
title: "Toward Generalized Image Quality Assessment: Relaxing the Perfect Reference Quality Assumption"
year: 2025
venue: "CVPR 2025"
category: "广义参考与复原伪影评估 (Generalized FR-IQA & Restoration IQA)"
tags:
  - IQA
  - restoration-artifacts
  - fidelity-naturalness
  - DiffIQA
  - paper
---

# A-FINE (2025)

> **论文标题**：*Toward Generalized Image Quality Assessment: Relaxing the Perfect Reference Quality Assumption*  
> **作者**：Du Chen, Tianhe Wu, Kede Ma, Lei Zhang  
> **发表会议/期刊**：CVPR 2025  
> **标识符**：arXiv:2503.11221  
> **所属模块**：M5（复原伪影评估、保真度与自然度权衡及超越参考图的跨类型排序）

## 🔗 关联笔记
- [[PIPAL (2020)]] — 首次揭示传统 FR-IQA 在 GAN 复原图上的失效，A-FINE 进一步推进至扩散模型增强图
- [[Perception-Distortion Tradeoff (2018)]] — 保真度（Fidelity）与感知自然度（Naturalness）权衡的理论根源
- [[gMAD (2020)]] — 同属 Kede Ma 团队，对反例敏感与泛化比较的延展

## 📎 原论文与代码链接
- **在线原文**：[Toward Generalized Image Quality Assessment: Relaxing the Perfect Reference Quality Assumption](https://arxiv.org/abs/2503.11221)
- **代码/主页**：[https://github.com/ChrisDud0257/AFINE](https://github.com/ChrisDud0257/AFINE) · [https://tianhewu.github.io/A-FINE-page.github.io/](https://tianhewu.github.io/A-FINE-page.github.io/)

## 📖 核心方法与主要发现
- **打破“参考图绝对完美”传统假设**：传统 FR-IQA 假设参考图质量严格高于待测图，但在扩散模型增强与超分辨率时代，复原算法常输出比低质原图更清晰、自然度更高的结果，导致纯粹惩罚像素/特征偏离的 FR 指标产生负相关或严重错序。
- **DiffIQA 与 SRIQA-Bench 新基准**：构建包含约 **18 万张**扩散增强图像的人类标注数据库 **DiffIQA**（标注结果优于、接近或劣于参考图），以及包含 10 种主流超分算法输出的 **SRIQA-Bench**。
- **A-FINE 自适应保真度-自然度融合框架**：联合评估待测图的固有自然度（Naturalness）与相对参考的保真度（Fidelity），并根据参考图自身质量自适应动态调节二者权重，在 TID2013、KADID-10k、PIPAL、DiffIQA 与 SRIQA-Bench 上取得领先表现。

## 🎯 对 Jev-IQA 的启示、可比口径与边界
- **可借鉴机制 / 证伪依据**：对 Jev-IQA 在 PIPAL 盲测尤为重要——当同源比较包含 PSNR 导向平滑复原图 vs 生成式锐化复原图（或不同算法伪影）时，“强细节但有轻微伪影”与“干净但过度平滑”之间存在类似自然度与保真度的隐含权衡，单纯由传统合成失真学到的物理退化单调序无法覆盖此类跨算法偏好。
- **训练与评测口径**：A-FINE 属于全参考（FR-IQA）模型，依赖原图作为输入计算保真度分支；而 Jev-IQA 在 PIPAL 上执行单图无参考独立评分后再比较。
- **与 Jev-IQA（单图零生成）的差异与适配边界**：Jev-IQA 在评估 PIPAL 复原伪影时必须独立报告其无参考同源比较准确率，不可与 FR-IQA（如 A-FINE）直接混排榜首；但其自然度分支思想可启发后续从真实高质量图与复原图混合分布中学习无参考自然度先验。

## 📚 BibTeX
```bibtex
@inproceedings{chen2025afine,
  title={Toward Generalized Image Quality Assessment: Relaxing the Perfect Reference Quality Assumption},
  author={Chen, Du and Wu, Tianhe and Ma, Kede and Zhang, Lei},
  booktitle={Proceedings of the IEEE/CVF Conference on Computer Vision and Pattern Recognition (CVPR)},
  year={2025},
  eprint={2503.11221},
  archivePrefix={arXiv}
}
```
