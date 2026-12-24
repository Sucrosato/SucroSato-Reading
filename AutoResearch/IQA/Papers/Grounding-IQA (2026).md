---
type: paper
title: "Grounding-IQA: Grounding Multimodal Language Model for Image Quality Assessment"
year: 2026
venue: "ICLR 2026"
category: "视觉强化学习与智能体前沿 (Visual RL & Agentic IQA)"
tags:
  - IQA
  - paper
  - MLLM-IQA
  - grounding
---

# Grounding-IQA (2026)

> **论文标题**：*Grounding-IQA: Grounding Multimodal Language Model for Image Quality Assessment*  
> **作者**：Zheng Chen, Xun Zhang, Wenbo Li, Renjing Pei, Fenglong Song, Xiongkuo Min, Xiaohong Liu, Xin Yuan, Yong Guo, Yulun Zhang  
> **发表会议/期刊**：ICLR 2026  
> **标识符**：arXiv:2411.17237  
> **所属模块**：M8（2025–2026 同期竞品防撞车扫描）

## 🔗 关联笔记
- [[Q-Ground (2024)]] — 从退化掩码输出走向框级质量指代与区域 VQA
- [[VGIQA (2026)]] — 同属空间局部质量定位前沿，VGIQA 进一步引入强化学习定位奖励
- [[Tool-IQA (2026)]] — 对比静态框级定位描述与动态放大镜局部检视

## 📎 原论文与代码链接
- **在线原文**：[Grounding-IQA: Grounding Multimodal Language Model for Image Quality Assessment](https://arxiv.org/abs/2411.17237)
- **代码/主页**：[https://github.com/zhengchen1999/Grounding-IQA](https://github.com/zhengchen1999/Grounding-IQA)（见 OpenReview / ICLR 2026 索引）

## 📖 核心方法与主要发现
- **将多模态指代定位引入 IQA**：解决传统 MLLM-IQA 只能给出笼统整图评价、无法精确对应画面具体局部区域质量问题的缺陷。
- **双子任务与大规模基准**：提出区域质量描述（GIQA-DES）与局部质量视觉问答（GIQA-VQA）双子任务，构建 **GIQA-160K** 训练集与 **GIQA-Bench** 评测基准，实现框级（Bounding-Box）局部失真指代与质量感知。

## 🎯 对 Jev-IQA 的启示、可比口径与边界
- **可借鉴机制 / 证伪依据**：与 [[VGIQA (2026)]] 一道代表 2026 年“空间局部细粒度定位”竞争方向；对 Jev-IQA 而言，虽无需做通用框级对话生成，但“局部空间质量不均导致整图打分失真”正是同场景成对版本比较（如局部修补/局部伪影）误排的重要诱因——可借鉴局部区域显著/失真一致性作为轻量级成对风险特征。
- **训练与评测口径**：局部区域描述与 VQA 指标（GIQA-Bench），而非单纯全图 MOS SRCC/PLCC。
- **与 Jev-IQA（单图零生成）的差异与适配边界**：Grounding-IQA 属于长文本生成与框定位交互范式，不参与单前向零生成与成对比较风险控制赛道竞争。

## 📚 BibTeX
```bibtex
@inproceedings{chen2026groundingiqa,
  title     = {{Grounding-IQA}: Grounding Multimodal Language Model for Image Quality Assessment},
  author    = {Chen, Zheng and Zhang, Xun and Li, Wenbo and Pei, Renjing and Song, Fenglong and Min, Xiongkuo and Liu, Xiaohong and Yuan, Xin and Guo, Yong and Zhang, Yulun},
  booktitle = {International Conference on Learning Representations (ICLR)},
  year      = {2026},
  note      = {arXiv:2411.17237}
}
```
