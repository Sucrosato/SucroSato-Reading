---
type: model
title: "SingVL S1: Multimodal System One Decision Models (inclusionAI)"
year: 2026
venue: "Hugging Face Open-Weights Release (inclusionAI / Ant AI Safety Lab)"
category: "多模态 Jev 与视觉扩展 (Multimodal & Visual Jev)"
aliases:
  - SingVL
  - SingVL S1
  - SingVL_S1_4B
  - SingVL_S1_27B
tags:
  - Jev
  - paper
  - model
  - Jev-Multimodal
  - Jev-Architecture
  - MLLM-IQA
  - milestone
---

# SingVL S1 (2026)

> **模型系列**：*Sing VL S1*（`SingVL_S1_4B` / `SingVL_S1_27B` 及对应 GGUF 量化版）  
> **发布团队**：inclusionAI / Ant AI Safety Lab（蚂蚁集团开源团队）  
> **发布时间与协议**：2026 年 11–12 月（27B 为 Apache-2.0 协议；基于 Qwen3.5 架构）  
> **所属脉络阶段**：多模态 Jev 与视觉扩展 (Multimodal & Visual Jev)

## 🔗 前置知识
- [[System One 决策模型与类型化原语]] — 完整实现 `choice`（2–256 选项）、`noul`（二元命题）与 `score`（2–10 档有序打分及 0-based 期望分）三大类型化原语，推理输出 `output_tokens = 0`
- [[共享视觉前缀与并行决策分支]] — 采用“前缀双向 Full Attention + 因果 GDN”设计（`use_cache=False`），与 [[Visual Jev (2026)]] 的“因果共享视觉前缀 KV Cache 并行分支”形成鲜明架构权衡
- [[多模态大语言模型（MLLM）]] — 基于 `Qwen3_5ForConditionalGeneration`（3:1 的 Gated DeltaNet 线性注意力 + Full Attention 混合底座），支持高分辨率视觉输入与最多 4 张图像
- [[Selection Bias in Jev (2026)]] — 借前缀双向注意力让图像与全部候选选项充分双向交互，大幅抑制传统因果 VLM 的选项顺序偏置
- [[DeQA-Score (2025)]] — 其内置 2–10 档 `score` 原语期望分 $\sum_i i \cdot p_i$ 与 IQA 软分布评分高度同源，可直接作为 NR-IQA / FR-IQA / 2AFC 的强开源底座
- [[Jev-IQA_Baseline_Plan]] — 项目中 NR-IQA 朴素基线（`B1` / `B3`）所采用的核心开源多模态决策底座

## 📎 模型仓库与资源链接
- **4B 主模型（BF16，~9 GB，2026-11-11）**：[inclusionAI/SingVL_S1_4B](https://huggingface.co/inclusionAI/SingVL_S1_4B)
- **4B GGUF 量化版（2026-11-12）**：[inclusionAI/SingVL_S1_4B_GGUF](https://huggingface.co/inclusionAI/SingVL_S1_4B_GGUF)（BF16 8.42 GB / Q8_0 4.48 GB / Q4_K_M 2.71 GB + 共享 F16 mmproj 0.67 GB）
- **27B 旗舰模型（BF16，Apache-2.0，2026-12-01）**：[inclusionAI/SingVL_S1_27B](https://huggingface.co/inclusionAI/SingVL_S1_27B)
- **27B GGUF 量化版（2026-12-04）**：[inclusionAI/SingVL_S1_27B_GGUF](https://huggingface.co/inclusionAI/SingVL_S1_27B_GGUF)

## 📖 核心内容与架构设计
**SingVL S1** 是蚂蚁集团 inclusionAI 面向结构化多模态决策场景打造的开源 **System One（类 Jev）多模态决策模型系列**。与逐 token 生成自由文本的常规对话 VLM 不同，它接收文本 / JSON 状态及最多 **4 张图像**（支持自动前置插图或显式 `<image>` 占位符），在单次前向推理中直接返回经过校准的候选概率分布与期望得分：

1. **混合注意力底座（Qwen3.5）**：
   - 语言主干按「3 层 Gated DeltaNet（线性注意力）+ 1 层 Full Attention」交替堆叠：**4B 版**共 32 层（8 层 Full + 24 层 GDN），**27B 版**共 64 层（16 层 Full + 48 层 GDN，`hidden_size=5120`）。
   - 视觉编码支持高像素输入（公开评测单图上限 1.64M–1.81M 像素），有利于保留模糊、噪点与压缩伪影等高频质量细节。
2. **前缀双向注意力改造（Prefix-Bidirectional Attention）**：
   - GDN 层保持因果递推（causal recurrence），Full Attention 层改造为**全输入双向注意力**并关闭 KV Cache（`use_cache=False`）。
   - 使图像特征、状态文本与所有候选选项描述在决策前充分双向交互，显著缓解“先出现的内容看不到后出现的候选准则”引起的视野受限与位置/顺序偏置。
3. **原生 `lm_head` 软选择读出（`jev_soft_choice`）**：
   - 不外挂专用分类头，采用无思考单轮模板（末尾固定附加空 `<think>` 块），直接取末位有效输入位置的隐状态经 `lm_head` 读取预定义候选 `token_ids` 的 logits 做 softmax；训练阶段使用全词表归一化（`soft-choice-full-vocab-v2`）聚焦单步概率校准。
4. **工程部署特性**：
   - 内置 Python SDK、CLI、FastAPI 服务（`POST /v1/systemone`）与 Decision Index 评测适配器；纯文本多问题支持最高 65,536 padded tokens 动态批处理；GGUF 仓库内置定制 `llama.cpp` 适配器以保持“Full 双向 + GDN 因果”注意力合约。

## 📊 公开基准表现（Public Decision Index 0.3）
在结构化决策基准 **Public Decision Index 0.3**（Text 43 个数据集 / 140,178 请求；Vision 11 个数据集 / 12,210 请求）上，SingVL S1 系列大幅领先同量级开源与闭源决策模型：

| 评测面板 | **SingVL_S1_27B** | **SingVL_S1_4B** | TypeSafe Jev 1.14 | StartLux-Decision v1.1 4B | Perplexity Decider Flash v1.2 (4B) |
| :--- | ---: | ---: | ---: | ---: | ---: |
| **Text** | **74.50** | **70.95** | 60.70 | 67.80 | 60.10 |
| **Vision** | **84.30** | **77.16** | — | 67.90 | 72.50 |

- **强项（快感知 / 细粒度视觉决策）**：27B 在 InfographicVQA（99.18）、KIE 文档抽取（96.47）、Mind2Web（95.68）、Winoground（95.50）、CV-Bench（90.09）、BLINK（89.18）上表现极强；4B 在同量级亦遥遥领先。
- **能力边界（慢推理受限）**：在深度多步推理基准 R-Bench-M（4B: 49.77 / 27B: 63.16）与 MMMU-Pro vision（4B: 50.17 / 27B: 61.39）上明显吃力，印证 System One“强直觉感知、弱慢思考推理”的定位。

## 🧪 与 Jev + IQA 研究的关联及启示
1. **已实证的强 NR-IQA 底座（`SingVL_S1_4B`）**：在前期基线实验中，4B 版本零样本 4 库均分达 `0.8348`（超同构原生 `Qwen3.5-4B` `+0.0728`），选项顺序偏置低 `7.7×`（`0.0338` vs `0.2589`）；仅微调 0.667% 语言层 LoRA 即把 KonIQ-10k 推至 SRCC `0.9320`。
2. **微调暴露的核心矛盾**：常规单库软标签 SFT 会导致跨领域严重遗忘（AGIQA3K / KADID10K 显著回落）与概率校准/不确定度区分能力退化（AUROC 下降），需结合 [[LLM-as-Jev (2026)]] 的 KL 锚定、排序损失与认知不确定度解耦加以解决。
3. **多维评估的架构痛点与改进方向**：由于 Full Attention 启用全输入双向注意力且 `use_cache=False`，单图多维 IQA（总分 + 5 个失真子维度 + 失真类型）需逐题串行前向；结合 [[Visual Jev (2026)]] 提出**共享视觉前缀 + 分支隔离局部双向注意力**是极具价值的架构创新方向。
4. **27B 旗舰版的潜在角色**：`SingVL_S1_27B`（及 GGUF 量化版）可作为项目中的**零样本性能上限参照**、**跨库防遗忘软分布蒸馏教师**，或快慢双系统级联的轻量 **System 2 复核基线**。
