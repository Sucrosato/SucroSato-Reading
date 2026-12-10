---
type: concept
title: "Jev（System One 决策模型）"
tags:
  - Jev
  - IQA
  - concept
  - root
---

# Jev（System One 决策模型）

> [!IMPORTANT] 知识图谱根节点
> 本笔记是 **Jev（System One 决策模型）** 及 **Jev + IQA 交叉研究** 知识图谱的顶层根节点；各核心概念与代表性论文均通过 `前置知识` 双向链接逐层汇聚于此，并与 [[IQA（图像质量评估）]] 知识图谱形成跨领域桥接。

## 🔗 前置知识
- [[IQA（图像质量评估）]] — 探索将低延迟、概率校准的 System One 类型化决策范式引入图像感知质量评估（IQA）与快慢双系统级联诊断
- [[多模态大语言模型（MLLM）]] — 从自回归自由文本生成范式演化出单次前向推理、类型化概率输出的视觉/多模态决策接口

## 💡 节点含义与核心定义
**Jev 类“系统一（System One）”决策模型**（源于 TypeSafe AI 于 2026 年 9 月发布的商业化模型 Jev 及其引发的开源复现与多模态扩展浪潮）摒弃传统自回归大模型逐 token 生成自然语言的“慢思考（System Two）”路径：给定输入状态（文本、图像、音频或结构化特征）与类型化问题定义，模型在**单次前向推理**内直接并行输出经过校准的概率分布、离散选项（`CHOICE`）、二元真值概率（`NOUL`）或有序等级得分（`SCORE`）。

### 1. Jev 范式与 IQA 的天然契合点
- **从离散等级词到统一多维决策**：传统 MLLM-IQA 标杆 [[Q-Align (2024)]] 与 [[DeQA-Score (2025)]] 读取五档等级词 logits 计算期望得分，本质上就是 `SCORE` 原语的雏形；结合 [[共享视觉前缀与并行决策分支]]，单图编码一次即可并行完成总分 MOS、多维失真属性诊断与可用性筛查。
- **快慢双系统（System 1 + System 2）级联 IQA**：借鉴 [[概率校准与置信度路由（Calibration与Escalation）]]，用高速 Visual-Jev 处理常规高置信样本，仅将低置信度/边界难例升级路由至 [[Tool-IQA (2026)]]、[[IQA-T1 (2026)]] 或 [[AgenticIQA (2026)]] 等慢思考工具型模型进行局部放大与底层算子诊断。
- **连续精度与可信度保障**：结合多叉区间决策树解码与偏置/一致性审计，攻克离散分档量化误差与评级词字面偏置问题。

### 2. Jev + IQA 核心参考路线图（2026）
> [!TIP] 图谱阅读建议
> 在 Obsidian 关系图谱（Graph View）中开启 **箭头（Arrows）**，结合 `#Jev-Multimodal`、`#Jev-Architecture`、`#Jev-QA`、`#Jev-Routing`、`#Jev-Robustness` 与 `#MLLM-IQA`、`#RL-Agentic-IQA` 标签分组，即可同时观察 Jev 自身演化脉络以及其与已有 IQA 节点（[[Q-Align (2024)]]、[[DeQA-Score (2025)]]、[[Q-Insight (2025)]]、[[IQA-T1 (2026)]]、[[Tool-IQA (2026)]]、[[VGIQA (2026)]]）的交叉关联。

| 阶段 / 模块 | 核心议题 | 代表性工作 |
| :-- | :-- | :-- |
| **1. 开源复现与原生架构** | 通用 LLM 概率读出、KL 锚定微调、排列不变性与空值感知、多叉区间连续解码 | [[LLM-as-Jev (2026)]], [[Releasing the Inner Jev (2026)]], [[Jeva (2026)]], [[NumericJev (2026)]] |
| **2. 多模态 Jev 与视觉/音频扩展** | 共享视觉前缀并行分支、前缀双向混合注意力底座、端到端像素选择、多模态三原语质量评分 | [[Visual Jev (2026)]], [[SingVL S1 (2026)]], [[PixelJev (2026)]], [[Qwen-Audio-Jev (2026)]] |
| **3. 媒体质量评估先驱（Jev-QA）** | 文本特征零样本视频质量评估、与 MLLM-IQA 软分布评分基线对照 | [[JEVQA (2026)]], [[Q-Align (2024)]], [[DeQA-Score (2025)]], [[Q-Insight (2025)]] |
| **4. 置信度路由与双系统级联** | 高置信直出、低置信升级至工具型/推理型 System-2 诊断模型 | [[JEV-as-a-Judge (2026)]], [[Tool-IQA (2026)]], [[IQA-T1 (2026)]], [[VGIQA (2026)]], [[AgenticIQA (2026)]] |
| **5. 偏置、一致性、证据归因与安全** | 字面选项偏置、选择偏差、概率一致性、单次前向证据归因与视觉黑盒攻击 | [[Type-Safe Is Not Error-Free (2026)]], [[Selection Bias in Jev (2026)]], [[Probabilistic Coherence in System One (2026)]], [[Jevidence (2026)]], [[VisualJevBench (2026)]] |
