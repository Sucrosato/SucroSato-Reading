---
type: paper
title: "Qwen3.5: Native Multimodal Hybrid Attention Model Series"
year: 2026
venue: "Qwen Official Release & Model Card (Feb 2026)"
category: "多模态基础模型 (Multimodal Foundation Models)"
tags:
  - MLLM
  - Qwen
  - model-card
---

# Qwen3.5 (2026)

> **论文标题**：*Qwen3.5 Official Release (Native Multimodal Models)* *(注：截至核验尚未发布独立 arXiv 技术报告，以下严格依据官方发布博客与 Hugging Face 模型卡记录)*  
> **作者**：Qwen Team, Alibaba Group  
> **发表会议/期刊**：Qwen Official Blog / Hugging Face Model Release (2026-02-16)  
> **标识符**：Hugging Face Repo: `Qwen/Qwen3.5-4B`（无正式 arXiv ID，严禁编造）  
> **所属模块**：M1（Jev-IQA 核心实验底座）

## 🔗 关联笔记
- [[Qwen2.5-VL (2025)]] — 前代经典动态分辨率 VLM 底座
- [[Qwen3-VL (2025)]] — 前代纯 Transformer + DeepStack VLM 底座
- [[Jev-IQA_Baseline_Plan]] — 以 `Qwen/Qwen3.5-4B` 作为 B0/B2、D1–D6 及公平复现 `Q-Align` / `DeQA-Score` 的统一基础模型

## 📎 原论文与代码链接
- **在线原文**：[Qwen Official Blog (qwen.ai/blog)](https://qwen.ai/blog)
- **代码/主页**：[Qwen3.5-4B on Hugging Face](https://huggingface.co/Qwen/Qwen3.5-4B) / [QwenLM GitHub](https://github.com/QwenLM)

## 📖 核心方法与主要发现
- **原生早融合多模态基座（Native Early-Fusion）**：摒弃“纯文本 LLM + 外挂冻结视觉编码器后拼接”的两阶段松耦合范式，从预训练早期即在统一架构内交错融合文本、图像与视频 Token，使 4B 级别轻量密集模型也具备较强的原生视觉感知先验。
- **3:1 混合线性注意力架构（Gated DeltaNet + Gated Attention）**：用 **Gated DeltaNet** 线性注意力层与标准全注意力层按 **3:1 比例**交替堆叠，显著降低长上下文与高分辨率视觉 Token 序列的显存与计算二次复杂度。
- **模型谱系与上下文**：涵盖 0.8B、2B、4B、9B、27B 密集模型以及 35B-A3B、122B-A10B、397B-A17B 等稀疏 MoE 变体，支持 201 种语言/方言及默认 262,144（256k+）上下文窗口。

## 🎯 对 Jev-IQA 的启示、可比口径与边界
- **可借鉴机制 / 证伪依据**：`Qwen/Qwen3.5-4B` 与开源多模态 System-1 决策底座 `inclusionAI/SingVL_S1_4B` **同源同构**。在 Jev-IQA 评测中，原生 `Qwen3.5-4B` 单步前向推理仅耗 **`179.9 ms/img`**、峰值显存 **`8.90 GB`**（对比 `Qwen2.5-VL-7B-Instruct` 的 `385.1 ms/img`、`15.66 GB`），零样本四库均值 SRCC 达 `0.7620`（`B0`），为单步零生成 System-1 IQA 提供了高性价比底座。
- **训练与评测口径**：在 Jev-IQA 内部消融中，`Q-Align` 与 `DeQA-Score` 均在同一 `Qwen3.5-4B` 底座、同一 KonIQ-7k 训练集与同一像素预算（`min_pixels=200704, max_pixels=602112`）下严格重现，从而将算法收益与底座差异彻底解耦。
- **与 Jev-IQA（单图零生成）的差异与适配边界**：需注意在 `Qwen3.5-4B` Tokenizer 中，英文质量词（如 `' excellent'`、`' good'`）带前导空格时才为严格单 Token；且本地配置中 `deepstack_visual_indexes` 为空。

## 📚 BibTeX
```bibtex
@misc{qwen2026qwen35,
  title={Qwen3.5: Native Multimodal Foundation Models},
  author={{Qwen Team, Alibaba Group}},
  year={2026},
  month={February},
  howpublished={\url{https://qwen.ai/blog}},
  note={Model weights available at \url{https://huggingface.co/Qwen/Qwen3.5-4B}}
}
```
