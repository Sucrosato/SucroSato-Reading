---
type: concept
title: "System One 决策模型与类型化原语"
tags:
  - Jev
  - concept
  - Jev-Architecture
---

# System One 决策模型与类型化原语

## 🔗 前置知识
- [[Jev（System One 决策模型）]] — Jev 类非自回归决策范式的核心抽象层
- [[多模态大语言模型（MLLM）]] — 对比传统自回归文本生成（System Two）与单次前向概率决策（System One）

## 💡 节点含义与核心定义
受卡尼曼“双系统认知理论”启发，**System One 决策模型（Typed Decision Model, TDM）** 专攻高速、直觉式的结构化判断任务，跳过冗长的自回归自由文本生成，将状态上下文直接映射为严格类型安全（Type-Safe）的概率输出。

### 三大核心类型化原语
1. **`CHOICE`（离散多选）**：在给定候选项集合上输出归一化分类概率分布，用于路由、失真类型识别或封闭多选问答。
2. **`NOUL`（二元真值 / Yes-No）**：输出某命题为真的校准概率 $p \in [0, 1]$，用于安全审核、缺陷存在性检测或质量合格判别。
3. **`SCORE`（有序等级打分）**：在有序标尺（如 1–5 级或 2–10 级）上输出分布概率及数学期望，与 [[主观质量评估与MOS]] 及 [[Q-Align (2024)]] 的离散等级打分范式高度同源。

### 实现路径分化
- **架构保持型（LM-head Readout）**：直接读取开源 LLM/VLM 末位候选词元的 logits，配合轻量 LoRA 与 KL 锚定微调（如 [[LLM-as-Jev (2026)]]、[[Releasing the Inner Jev (2026)]]、[[Visual Jev (2026)]]）。
- **原生/专用决策头型**：在解码器隐状态上挂载专用决策头或从第一性原理设计满足排列不变性与空值感知的结构（如 [[Qwen-Audio-Jev (2026)]]、[[Jeva (2026)]]）。
