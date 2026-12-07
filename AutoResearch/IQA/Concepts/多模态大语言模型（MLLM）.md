---
type: concept
title: "多模态大语言模型（MLLM）"
tags:
  - IQA
  - concept
  - MLLM-IQA
---

# 多模态大语言模型（MLLM）

## 🔗 前置知识
- [[视觉-语言预训练模型（CLIP）]] — 继承预训练视觉编码器并通过视觉投影层连接大语言模型

## 💡 节点含义与核心定义
**多模态大语言模型（MLLM / LMM）**（如 LLaVA、Qwen-VL、mPLUG-Owl）将视觉编码器与自回归大语言模型深度融合，推动 IQA 从“黑盒标量回归”跨越到 **可解释自然语言诊断、指令交互、统一评分与空间缺陷定位** 的新纪元。

### MLLM 应用于 IQA 的核心挑战与技术突破
1. **低层视觉感知盲区**：通用 MLLM 预训练侧重高层图文语义描述，往往忽视细微模糊或噪声，需构建低层视觉指令微调数据集（Q-Bench、Q-Instruct）。
2. **离散 Token 与连续分数的鸿沟（Score Discretization Gap）**：自回归 LLM 直接输出阿拉伯数字字符串精度极差。学界先后提出：
   - **离散等级词概率期望**（Q-Align）：预测 `excellent/good/fair/poor/bad` 词元概率加权求和；
   - **锚点成对软比较**（Compare2Score）：消除跨数据集绝对尺度歧义；
   - **高斯软标签分布回归**（DeQA-Score）：保留人类评分不确定性与等级序关系。
3. **超越单分数的可解释与空间细粒度理解**：输出详细的失真成因分析（DepictQA）及像素级局部质量掩码（Q-Ground）。
