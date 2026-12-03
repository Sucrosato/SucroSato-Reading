---
type: paper
title: "Q-Bench: A Benchmark for General-Purpose Foundation Models on Low-level Vision"
year: 2024
venue: "ICLR 2024 (Spotlight) / TPAMI 2024 (Q-Bench+)"
category: "多模态大模型评估 (MLLM-based IQA)"
tags:
  - IQA
  - paper
  - MLLM-IQA
  - Dataset
  - milestone
---

# Q-Bench (2024)

> **论文标题**：*Q-Bench: A Benchmark for General-Purpose Foundation Models on Low-level Vision*  
> **作者**：Haoning Wu, Zicheng Zhang, Erli Zhang, Chaofeng Chen, Liang Liao, Annan Wang, Chunyi Li, Wenxiu Sun, Qiong Yan, Guangtao Zhai, Weisi Lin  
> **发表会议/期刊**：ICLR 2024 (Spotlight) / TPAMI 2024 (Q-Bench+)  
> **所属脉络阶段**：多模态大模型评估 (MLLM-based IQA)

## 🔗 前置知识
- [[多模态大语言模型（MLLM）]] — 首个全面评测通用多模态大模型低层视觉感知、描述与评分能力的黄金基准
- [[CLIP-IQA (2023)]] — 将 CLIP 反义词成对 Softmax 思想迁移至自回归 LLM 的 `good` vs. `poor` 首词元 Logits 概率提取
- [[IQA基准数据集体系]] — 构建 LLVisionQA 问答库与 LLDescribe 细粒度失真描述基准

## 📎 原论文与代码链接
- **原论文 PDF（本地）**：[2024_Wu_Q-Bench.pdf](file:///E:/work/Papers/2024_Wu_Q-Bench.pdf)
- **在线原文链接**：[Q-Bench: A Benchmark for General-Purpose Foundation Models on Low-level Vision](https://arxiv.org/abs/2309.14181)
- **GitHub 代码仓库**：[https://github.com/Q-Future/Q-Bench](https://github.com/Q-Future/Q-Bench)

## 📖 论文核心内容简述
GPT-4V、LLaVA 等通用多模态大模型能看懂复杂场景语义，但它们看得清噪点、模糊与曝光失真吗？**Q-Bench** 从三大维度建立评测体系：1）**低层视觉感知问答**（判断全局/局部伪影存在性与程度）；2）**低层视觉长文本描述**；3）**零样本量化质量打分**——开创性地提出不采信大模型直接输出的随机数字符号，而是提取回答词元 `'good'` 与 `'poor'` 的 **Softmax Logits 相对概率** 转化为连续分数，直接奠定了后续 Q-Align 等大模型评分方法的技术原型。
