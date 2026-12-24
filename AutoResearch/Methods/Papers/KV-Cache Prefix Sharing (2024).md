---
type: paper
title: "SGLang: Efficient Execution of Structured Language Model Programs"
year: 2024
venue: "NeurIPS 2024"
category: "系统推理与 KV-Cache 前缀共享 (LLM Systems & Prefix Caching)"
tags:
  - kv-cache
  - prefix-sharing
  - sglang
  - radix-attention
  - paper
---

# KV-Cache Prefix Sharing (2024)

> **论文标题**：*SGLang: Efficient Execution of Structured Language Model Programs*（核心机制：**RadixAttention**）  
> **作者**：Lianmin Zheng, Liangsheng Yin, Zhiqiang Xie, Chuyue Sun, Jeff Huang, Cody Hao Yu, Shiyi Cao, Christos Kozyrakis, Ion Stoica, Joseph E. Gonzalez, Clark Barrett, Ying Sheng  
> **发表会议/期刊**：Advances in Neural Information Processing Systems (NeurIPS), 2024  
> **标识符**：arXiv:2312.07104  
> **所属模块**：M6（多任务分支共享视觉前缀与单图一次编码多任务推理加速）

## 🔗 关联笔记
- [[SingVL S1 (2026)]] — System-1 单图一次前向框架
- [[LIQE (2023)]] — 多任务质量/失真/场景共享表征推理的 MLLM 系统等价加速机制

## 📎 原论文与代码链接
- **在线原文**：[SGLang: Efficient Execution of Structured Language Model Programs](https://arxiv.org/abs/2312.07104)
- **代码/主页**：[https://github.com/sgl-project/sglang](https://github.com/sgl-project/sglang)

## 📖 核心方法与主要发现
- **RadixAttention 基数树前缀缓存**：针对多分支提示、少样本模板、多轮对话共享大量相同历史/上下文词元（包括多模态图像词元）的场景，将 GPU 显存中的 KV-Cache 组织为**基数树（Radix Tree）**配合 LRU 驱逐策略，在并发与多分支请求间自动复用最长公共前缀的 KV 状态，无需重复预填充（Prefill）。
- **分支原语（`fork`）与结构化约束解码**：提供编程层面的 `fork` 分支原语，同一输入上下文（如单张高清图片编码后的视觉词元前缀）可分叉至多个独立任务指令并行打分或解码，配合压缩有限状态机（Compressed FSM）加速固定词表选项提取。
- **高缓存命中与吞吐加速**：在多分支/多轮高前缀重叠工作负载下实现 50%–80%+ 缓存命中率，显著降低首字延迟（TTFT）并在基准上实现最高 **6.4× 吞吐提升**。

## 🎯 对 Jev-IQA 的启示、可比口径与边界
- **可借鉴机制 / 证伪依据**：对 Jev-IQA 的多任务架构（M6）具有直接系统级指导意义——在 Qwen3.5-4B 上，视觉编码器与图像视觉词元的 Prefill 占据绝大部分计算成本；若同时需要输出“五档质量分布（Q）”和“诊断标签/失真属性（D/S）”，完全无需对同一张图片跑多次独立全前向，而是通过 **共享视觉前缀 KV-Cache**（将 `[System + Image Tokens]` 缓存并 `fork` 到轻量的 Q 分支后缀与 D/S 分支后缀，或同次前向加多读取头），使额外诊断分支的推理边际计算几乎趋近于零！
- **训练与评测口径**：推理期 Prefix Caching 是严格的数学等价优化（不改变任何注意力输出与 logits，前提是前缀注意力掩码为单向因果且位置编码一致），因此零精度损失、完全兼容纯单图零生成设定。
- **与 Jev-IQA（单图零生成）的差异与适配边界**：需注意在 Jev-IQA 训练/推理配方中，如果使用不同顺序/提示前缀包装（如 D5 选项翻转或不同指令头放于图像之前），则只有共享**完全相同的图像前置提示序列**时才能触发 KV-Cache 命中——即设计多任务提示词时应强制采用 **`[Image Prefix] + [Task Suffix]`** 结构，而非 `[Task Prefix] + [Image]`！

## 📚 BibTeX
```bibtex
@inproceedings{zheng2024sglang,
  title={SGLang: Efficient Execution of Structured Language Model Programs},
  author={Zheng, Lianmin and Yin, Liangsheng and Xie, Zhiqiang and Sun, Chuyue and Huang, Jeff and Yu, Cody Hao and Cao, Shiyi and Kozyrakis, Christos and Stoica, Ion and Gonzalez, Joseph E. and Barrett, Clark and Sheng, Ying},
  booktitle={Advances in Neural Information Processing Systems (NeurIPS)},
  year={2024},
  eprint={2312.07104},
  archivePrefix={arXiv}
}
```
