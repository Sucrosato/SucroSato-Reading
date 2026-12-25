---
type: paper
title: "Q-Bench+: A Benchmark for Multi-Modal Foundation Models on Low-Level Vision From Single Images to Pairs"
year: 2024
venue: "IEEE TPAMI 2024"
category: "多模态大模型评估 (MLLM-based IQA)"
tags:
  - IQA
  - MLLM-IQA
  - benchmark
  - pairwise-comparison
  - paper
---

# Q-Bench+ (2024)

> **论文标题**：*Q-Bench+: A Benchmark for Multi-Modal Foundation Models on Low-Level Vision From Single Images to Pairs*  
> **作者**：Zicheng Zhang, Haoning Wu, Erli Zhang, Guangtao Zhai, Weisi Lin  
> **发表会议/期刊**：IEEE Transactions on Pattern Analysis and Machine Intelligence (TPAMI), Vol. 46, No. 12, pp. 10404–10418, 2024  
> **标识符**：DOI: 10.1109/TPAMI.2024.3445770 · arXiv:2402.07116  
> **所属模块**：M5 / M6（多模态基座模型单图与双图低层视觉感知/描述/质量评估基准）

## 🔗 关联笔记
- [[Q-Bench (2024)]] — 前作 ICLR 2024 单图低层视觉基准
- [[Co-Instruct (2024)]] — 基于双图/多图比较指令微调的开源 MLLM 方案
- [[Q-Align (2024)]] — 首个将 MLLM 离散词元概率用于 A3 质量评分的代表性工作

## 📎 原论文与代码链接
- **在线原文**：[Q-Bench+: A Benchmark for Multi-Modal Foundation Models on Low-Level Vision From Single Images to Pairs](https://doi.org/10.1109/TPAMI.2024.3445770) · [arXiv:2402.07116](https://arxiv.org/abs/2402.07116)
- **代码/主页**：[https://github.com/Q-Future/Q-Bench](https://github.com/Q-Future/Q-Bench)（项目系列仓库）

## 📖 核心方法与主要发现
- **从单图延伸至双图比较的三维评测体系**：在 Q-Bench（A1 感知问答、A2 底层描述、A3 质量评分）基础上构建 **LLVisionQA+**（2,990 张单图 + **1,999 组图像对**）与 **LLDescribe+**（499 张单图 + **450 组图像对**），全面检验 24 个主流 MLLM 的低层视觉比较能力。
- **人类与强闭源模型的“双图比较优势”现象**：在 LLVisionQA+ 测试集上，GPT-4V 单图低层感知准确率为 **74.10%**，而在双图成对比较子集上反而升至 **78.07%**，再现了人类心理物理实验中“成对比较比绝对打分更容易、更一致”的特性。
- **开源 MLLM 的双图退化警告**：与 GPT-4V 相反，大量开源 MLLM 在双图并排比较时容易受到空间注意力分散与上下文干扰，表现出双图准确率低于单图甚至退化的现象。

## 🎯 对 Jev-IQA 的启示、可比口径与边界
- **可借鉴机制 / 证伪依据**：揭示了一个关键对比——人类与 GPT-4V 受益于双图同屏对比，但轻量化/开源多模态模型在双图直接拼接输入时易发生注意力稀释；这反而凸显了 Jev-IQA **“训练时成对比较校准、推理时单图独立读出”** 路线在 4B 参数体量上的工程与精度优势。
- **训练与评测口径**：Q-Bench+ 的 A1/A2 为 VQA 与描述生成，A3 通过单图五档词元 Softmax 映射为质量分（与 Jev-IQA 读出方式一致）。
- **与 Jev-IQA（单图零生成）的差异与适配边界**：Jev-IQA 仅可参加 Q-Bench+ 的 A3（7 个标准 IQA 数据集单图质量打分）与基于单图独立前向的图像对诱导比较，不参与 A1/A2 文本生成评测。

## 📚 BibTeX
```bibtex
@article{zhang2024qbenchplus,
  title={Q-Bench+: A Benchmark for Multi-Modal Foundation Models on Low-Level Vision From Single Images to Pairs},
  author={Zhang, Zicheng and Wu, Haoning and Zhang, Erli and Zhai, Guangtao and Lin, Weisi},
  journal={IEEE Transactions on Pattern Analysis and Machine Intelligence},
  volume={46},
  number={12},
  pages={10404--10418},
  year={2024},
  doi={10.1109/TPAMI.2024.3445770}
}
```
