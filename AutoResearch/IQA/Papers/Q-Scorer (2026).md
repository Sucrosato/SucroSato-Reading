---
type: paper
title: "Revisiting MLLM Based Image Quality Assessment: Errors and Remedy"
year: 2026
venue: "AAAI 2026"
category: "视觉强化学习与智能体前沿 (Visual RL & Agentic IQA)"
tags:
  - IQA
  - paper
  - MLLM-IQA
  - regression
---

# Q-Scorer (2026)

> **论文标题**：*Revisiting MLLM Based Image Quality Assessment: Errors and Remedy*  
> **作者**：Zhenchen Tang, Songlin Yang, Bo Peng, Zichuan Wang, Jing Dong  
> **发表会议/期刊**：AAAI 2026 (Vol. 40, Issue 11, pp. 9475–9483)  
> **标识符**：arXiv:2511.07812  
> **所属模块**：M8（2025–2026 同期竞品防撞车扫描）

## 🔗 关联笔记
- [[Q-Align (2024)]] — 剖析其离散定性等级词（如 "good"）引入的语义混淆与转换误差
- [[DeQA-Score (2025)]] — 同步对照其软分布离散化方案并取得全面可比或领先精度
- [[SingVL S1 (2026)]] — 对比专用 IQA 分数 token + 回归头 vs 原生 `lm_head` 软选择读出

## 📎 原论文与代码链接
- **在线原文**：[Revisiting MLLM Based Image Quality Assessment: Errors and Remedy](https://arxiv.org/abs/2511.07812)
- **代码/主页**：[https://github.com/ZhenchenTang/Q-Scorer](https://github.com/ZhenchenTang/Q-Scorer)（待核实精确路径，arXiv 附官方链接）

## 📖 核心方法与主要发现
- **精准解剖 MLLM-IQA 两大误差来源**：指出以 [[Q-Align (2024)]] 为代表的离散词元评分范式存在两类系统性缺陷——**转换误差（Conversion Error）**（离散概率加权近似连续 MOS 导致的量化失真）与 **语义混淆（Semantic Confusion）**（复用日常语义形容词如 "good"、"poor" 引起的预训练语义先验干扰）。
- **专用 IQA Score Token + 轻量级回归模块**：引入与通用语言词表语义解耦的 IQA 专用评分 token（支持 5 token 或单 token 模式），并在末端接入轻量连续回归模块与保真度损失（Fidelity Loss），消除文本词元转换误差。
- **单库与跨域定量性能（PLCC / SRCC）**：单库训练（KonIQ）下 `Q-Scorer (5)` 在 KonIQ 达 **0.959 / 0.948**、SPAQ **0.898 / 0.898**、AGIQA-3K **0.821 / 0.736**、CSIQ **0.796 / 0.746**；`Q-Scorer (1)` 在 KonIQ 达 **0.960 / 0.950**、LIVE-C **0.903 / 0.888**，全面优于同口径 Q-Align（KonIQ 0.941/0.940）与 DeQA-Score（KonIQ 0.953/0.941）。
- **多库联合训练（Setting 2: KonIQ+SPAQ+KADID + F-loss）**：在 KonIQ / SPAQ / KADID 上分别达到 **0.961/0.951**、**0.938/0.935** 与 **0.963/0.961**（全面超越同口径 DeQA-Score）。

## 🎯 对 Jev-IQA 的启示、可比口径与边界
- **可借鉴机制 / 证伪依据**：**M8 最高优先级防撞车对象之一！** AAAI 2026 的 `Q-Scorer` 同样是“**单次前向、零生成、围绕 MLLM 离散词元打分误差做改进**”的工作！
  - Jev-IQA 必须明确差异化边界：**不能把“用连续回归头/无生成单前向替代文本生成”当作主要新颖性（已被 Q-Align/DeQA-Score/Q-Scorer 占领）**；Jev-IQA 的独特站位在于：（1）原生 System-1 混合线性注意力 + **前缀双向注意力**消除多选项/结构化评分偏置；（2）**单图独立零生成多维/结构化评分 + 成对比较风险审计 / 不确定度分离 / 跨库不遗忘机制**，这三者 Q-Scorer 均未触及。
- **训练与评测口径**：与 Q-Align / DeQA-Score / Q-Scorer 在 KonIQ 单库（同分布 + SPAQ / LIVE-C / KADID / AGIQA-3K / CSIQ 零样本跨域）与 KonIQ+SPAQ+KADID 多库混训口径完全可直比！
- **与 Jev-IQA（单图零生成）的差异与适配边界**：Q-Scorer 专注单标量质量分精确回归，不提供概率校准、不确定度分解或成对误排风险识别，且需新增专用回归头而非原生结构化决策原语。

## 📚 BibTeX
```bibtex
@inproceedings{tang2026qscorer,
  title     = {Revisiting {MLLM} Based Image Quality Assessment: Errors and Remedy},
  author    = {Tang, Zhenchen and Yang, Songlin and Peng, Bo and Wang, Zichuan and Dong, Jing},
  booktitle = {Proceedings of the AAAI Conference on Artificial Intelligence (AAAI)},
  volume    = {40},
  number    = {11},
  pages     = {9475--9483},
  year      = {2026},
  note      = {arXiv:2511.07812}
}
```
