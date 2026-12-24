---
type: paper
title: "PaliGemma: A Versatile 3B VLM for Transfer"
year: 2024
venue: "arXiv 2024"
category: "多模态前缀双向注意力 VLM (Multimodal Prefix-LM VLM)"
tags:
  - PaliGemma
  - Prefix-LM
  - Block-Attention
  - M3
  - paper
---

# PaliGemma (2024)

> **论文标题**：*PaliGemma: A Versatile 3B VLM for Transfer*  
> **作者**：Lucas Beyer, Andreas Steiner, André Susano Pinto, Alexander Kolesnikov, Xiao Wang, Daniel Salz, Maxim Neumann, Ibrahim Alabdulmohsin, Michael Tschannen, Emanuele Bugliarello, Thomas Unterthiner, Daniel Keysers, Skanda Koppula, Fangyu Liu, Adam Grycner, Alexey Gritsenko, Neil Houlsby, Manoj Kumar, Keran Rong, Julian Eisenschlos, Rishabh Kabra, Matthias Bauer, Matko Bošnjak, Xi Chen, Matthias Minderer, Paul Voigtlaender, Ioana Bica, Ivana Balazevic, Joan Puigcerver, Pinelopi Papalampidi, Olivier Henaff, Xi Xiong, Radu Soricut, Jeremiah Harmsen, Xiaohua Zhai  
> **发表会议/期刊**：arXiv 2024  
> **标识符**：arXiv:2407.07726  
> **所属模块**：M3（多模态前缀双向注意力与可迁移 VLM 设计）

## 🔗 关联笔记
- [[Prefix-LM Attention (2020)]] — 首次系统验证 Prefix-LM 双向输入掩码相对纯 Causal LM 的显著理解优势
- [[SingVL S1 (2026)]] — 在 Qwen3.5 混合主干中对 Full Attention 层采用同源的全输入双向掩码改造
- [[Surgical Fine-Tuning (2023)]] — PaliGemma 同样强调视觉编码器协同解冻/微调在细粒度视觉迁移任务中的必要性

## 📎 原论文与代码链接
- **在线原文**：[PaliGemma: A Versatile 3B VLM for Transfer (arXiv)](https://arxiv.org/abs/2407.07726)
- **代码/主页**：[google-research/big_vision (PaliGemma)](https://github.com/google-research/big_vision)

## 📖 核心方法与主要发现
- **多模态 Prefix-LM / Block Attention 范式**：以 SigLIP-So400m 为视觉编码器、Gemma-2B 为语言解码器，将线性投影后的图像 token 与任务提示文本共同作为**前缀块（Prefix Block）**，对整个 `[图像 + 提示]` 前缀施加**完全双向注意力掩码（Block-Bidirectional Attention）**，仅对输出后缀部分使用因果自回归掩码。
- **跨任务迁移的统一优势**：相比强加因果掩码于图像-提示前缀的通用对话 VLM，Block-Bidirectional Prefix 允许图像 patch token 与文本指令/问题 token 相互双向调制，在开放词汇检测、图像分割、细粒度视觉问答等需要空间-语义紧密对齐的迁移任务中表现出极强的迁移效率。
- **全模型迁移洞察**：论文系统表明，在许多细粒度视觉下游迁移中，仅微调 LLM 或冻结 ViT 往往不是最优解，视觉编码器与语言解码器协同微调是充分发挥 3B 级别 VLM 潜力的关键。

## 🎯 对 Jev-IQA 的启示、可比口径与边界
- **可借鉴机制 / 证伪依据**：PaliGemma 验证了“视觉 token + 提示词文本前缀双向块注意力”在开源紧凑级 VLM（3B–4B 量级）上的工程可行性与迁移优势，直接支撑 Jev-IQA 中将多模态 System-1 前向视为 Prefix-LM 决策器（所有图像与选项文本构成双向前缀，单步末位隐状态直接接入 `lm_head` 读出概率）的理论合理性。
- **训练与评测口径**：PaliGemma 仍主要针对自回归文本生成（如坐标框、问答短句）做下游微调，未专门验证结构化软选择概率校准与选项置换鲁棒性。
- **与 Jev-IQA（单图零生成）的差异与适配边界**：Jev-IQA 在此基础上进一步取消目标生成阶段（`output_tokens=0`），并将双向前缀扩展至包含所有候选评级准则；同时针对多维度并行打分需求，结合分支掩码隔离探索“视觉一次编码 + 多分支并行读出”（D3）。

## 📚 BibTeX
```bibtex
@article{beyer2024paligemma,
  title   = {PaliGemma: A Versatile 3B VLM for Transfer},
  author  = {Beyer, Lucas and Steiner, Andreas and Pinto, Andr{\'e} Susano and Kolesnikov, Alexander and Wang, Xiao and Salz, Daniel and Neumann, Maxim and Alabdulmohsin, Ibrahim and Tschannen, Michael and Bugliarello, Emanuele and others},
  journal = {arXiv preprint arXiv:2407.07726},
  year    = {2024}
}
```
