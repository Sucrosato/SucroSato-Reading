---
type: paper
title: "LoRA Learns Less and Forgets Less"
year: 2024
venue: "TMLR 2024"
category: "低秩微调容量瓶颈与抗遗忘权衡 (LoRA Capacity vs Forgetting)"
tags:
  - LoRA
  - Catastrophic-Forgetting
  - Effective-Rank
  - M4
  - paper
---

# LoRA Learns Less and Forgets Less (2024)

> **论文标题**：*LoRA Learns Less and Forgets Less*  
> **作者**：Dan Biderman, Jacob Portes, Jose Javier Gonzalez Ortiz, Mansheej Paul, Philip Greengard, Connor Jennings, Daniel King, Sam Havens, Vitaliy Chiley, Jonathan Frankle, Cody Blakeney, John P. Cunningham  
> **发表会议/期刊**：Transactions on Machine Learning Research (TMLR), 2024 (Featured Certification)  
> **标识符**：arXiv:2405.09673  
> **所属模块**：M4（LoRA 容量边界、抗遗忘权衡与微分学习率设计）

## 🔗 关联笔记
- [[LoRA (2022)]] — 标准低秩微调范式；本文通过奇异值谱分析揭示其低秩结构瓶颈与抗遗忘机理
- [[Surgical Fine-Tuning (2023)]] — 解释为何仅在语言层挂低秩 LoRA 不足以适配像素级失真特征，需按模块/层级进行差异化调优
- [[WiSE-FT (2022)]] — 与低秩约束协同进一步压缩微调导致的域外遗忘

## 📎 原论文与代码链接
- **在线原文**：[LoRA Learns Less and Forgets Less (arXiv)](https://arxiv.org/abs/2405.09673) · [OpenReview](https://openreview.net/forum?id=aloEru2qCG)
- **代码/主页**：[danbider/lora-tradeoffs](https://github.com/danbider/lora-tradeoffs) · [HF LoRA-TMLR-2024](https://huggingface.co/LoRA-TMLR-2024)

## 📖 核心方法与主要发现
- **“学得少（Learns Less）”的谱机制**：通过对 Llama-2-7B 在编程（Magicoder / HumanEval）与数学（MetaMathQA / GSM8K）上的权重更新做 SVD 谱分析，发现全量微调学到的扰动矩阵**有效秩（Effective Rank）比常规 LoRA（$r=8, 16, 64$）高出 10–100×**，致使标准低秩 LoRA 在复杂目标域存在表达容量上限。
- **“忘得少（Forgets Less）”的隐式正则**：在同一组受控实验中，追踪源域常识推理基准（HellaSwag、ARC-Challenge、WinoGrande 平均分）的退化幅度，证实 LoRA 对域外预训练能力的破坏远小于全量微调，且其**抗遗忘效果优于显式 Weight Decay 与 Attention Dropout**，同时保持更高的输出分布熵与多样性。
- **高秩 LoRA 的代价**：将秩推高至 $r \ge 256$ 并覆盖全线性层虽可缩小目标域精度差距，但会同步放大域外遗忘并向全参微调的遗忘率坍缩。

## 🎯 对 Jev-IQA 的启示、可比口径与边界
- **可借鉴机制 / 证伪依据**：为 Jev-IQA 的 **D1/D2 双重设计**提供直接理论支点：(1) 解释了为什么在“语言层挂载低秩 LoRA”能以极小参数快速适配 KonIQ 并相对抑制全模型崩溃，但若完全冻结 ViT，视觉端低级失真表征缺少更新自由度从而遭遇容量瓶颈（D1）；(2) 解冻全 ViT 虽能突破上限却会引发剧烈跨库遗忘，因此采用**“ViT 差异化低学习率 LoRA + Anchor-KL + WiSE-FT”**恰好利用低秩约束的“Forgets Less”红利，把视觉特征微扰限制在保留通用视觉先验的窄通道内（D2）。
- **训练与评测口径**：原文针对 7B 纯文本 LLM 在代码/数学长链微调与 HellaSwag/ARC 遗忘评测；IQA 属于细粒度感知校准任务而非海量新知识注入，所需有效秩通常低于代码/数学继续预训练，但视觉前端的高频失真滤波仍需非零适应自由度。
- **与 Jev-IQA（单图零生成）的差异与适配边界**：Jev-IQA 更关注概率分布校准（ECE/Error-AUROC）在微调后的保持；本文展示 LoRA 比全微调更易保持输出多样性（分布不至于过早坍塌），与 Anchor-KL 结合可更稳健地守护认知不确定度。

## 📚 BibTeX
```bibtex
@article{biderman2024loralearns,
  title   = {LoRA Learns Less and Forgets Less},
  author  = {Biderman, Dan and Portes, Jacob and Ortiz, Jose Javier Gonzalez and Paul, Mansheej and Greengard, Philip and Jennings, Connor and King, Daniel and Havens, Sam and Chiley, Vitaliy and Frankle, Jonathan and Blakeney, Cody and Cunningham, John P.},
  journal = {Transactions on Machine Learning Research},
  year    = {2024},
  url     = {https://openreview.net/forum?id=aloEru2qCG}
}
```
