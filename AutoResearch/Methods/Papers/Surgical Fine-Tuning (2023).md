---
type: paper
title: "Surgical Fine-Tuning Improves Adaptation to Distribution Shifts"
year: 2023
venue: "ICLR 2023"
category: "分层选择性微调与分布偏移适应 (Surgical Fine-Tuning & ViT Adaptation)"
tags:
  - Surgical-Fine-Tuning
  - Distribution-Shift
  - ViT-Adaptation
  - M4
  - paper
---

# Surgical Fine-Tuning (2023)

> **论文标题**：*Surgical Fine-Tuning Improves Adaptation to Distribution Shifts*  
> **作者**：Yoonho Lee, Annie S. Chen, Fahim Tajwar, Ananya Kumar, Huaxiu Yao, Percy Liang, Chelsea Finn  
> **发表会议/期刊**：International Conference on Learning Representations (ICLR), 2023  
> **标识符**：arXiv:2210.11466  
> **所属模块**：M4（分布偏移适配与 ViT 差异化微调依据）

## 🔗 关联笔记
- [[LoRA (2022)]] — 决定低秩适配器应仅挂在语言高层，还是必须深入视觉前端层
- [[LoRA Learns Less and Forgets Less (2024)]] — 从参数空间容量角度协同论证局部/低秩微调对防遗忘的必要性
- [[SingVL S1 (2026)]] — 直接解释基线中“冻结 ViT 仅调语言层 LoRA”为何遭遇 IQA 瓶颈（D1）

## 📎 原论文与代码链接
- **在线原文**：[Surgical Fine-Tuning Improves Adaptation to Distribution Shifts (arXiv)](https://arxiv.org/abs/2210.11466) · [OpenReview](https://openreview.net/forum?id=APuPRxjHvZ)
- **代码/主页**：[AnnieChen96/surgical-finetuning](https://github.com/AnnieChen96/surgical-finetuning)

## 📖 核心方法与主要发现
- **颠覆“只调最后几层”的传统迁移范式**：传统迁移学习通常冻结浅层特征提取器、仅微调最后几层或分类头；本文通过受控实验证明，**最优微调层级取决于分布偏移的类型**。
- **输入级图像退化偏移（Input-Level Corruptions）必须微调前层**：在 **CIFAR-10-C** 等图像退化/噪声/模糊偏移基准上，**仅微调最浅的输入端视觉层（First Layers）显著优于仅微调最后几层或全网微调**。原因在于高斯噪声、模糊、压缩伪影改变的是像素级低频/高频局部统计，而高层语义判定逻辑仍然有效；微调前端视觉层可在源头对齐退化特征，同时锁住高层先验避免过拟合与遗忘。
- **其他偏移的对应关系**：特征级或标签级偏移则更适合微调中层或末层，证明“一刀切冻结前端视觉编码器”在感知失真任务上存在结构性误区。

## 🎯 对 Jev-IQA 的启示、可比口径与边界
- **可借鉴机制 / 证伪依据**：这是解释 Jev-IQA **D1 核心发现**（为什么冻结 ViT 仅挂 LLM LoRA 构成精度与泛化瓶颈，而对 ViT 启用低学习率 LoRA 即可稳定突破）的最强机制证据！通用 MLLM 的 ViT 预训练主要面向高层语义对齐（识别物体与 OCR），天然具有对压缩/模糊/噪点“不变性（Invariance）”的偏好，而非 IQA 所需的“退化敏感性（Sensitivity）”。冻结 ViT 等于把判别像素伪影的任务硬塞给后段语言层；赋予 ViT 低学习率 LoRA 微调权则允许视觉端在保留语义不变骨架的同时重新打开高频质量敏感通道（D1+D2）。
- **训练与评测口径**：原文实验主要在标准图像分类/腐败基准（CIFAR-10-C、Waterbirds、Living-17 等）上的全层子集微调验证；在 4B 多模态大模型中，直接全量更新 ViT 易导致跨库过拟合，因此转化为 **“ViT 低学习率 LoRA + LLM 标准学习率 LoRA”的差异化更新策略**更为稳健。
- **与 Jev-IQA（单图零生成）的差异与适配边界**：IQA 跨库（如自然失真 KonIQ → 合成失真 KADID10K / AIGC 失真 AGIQA3K）本身混合了输入级退化偏移与标签尺度偏移，因此需要 ViT 前端适度适应（D1）与 Anchor-KL / WiSE-FT 抗遗忘（D2）的协同平衡。

## 📚 BibTeX
```bibtex
@inproceedings{lee2023surgical,
  title     = {Surgical Fine-Tuning Improves Adaptation to Distribution Shifts},
  author    = {Lee, Yoonho and Chen, Annie S. and Tajwar, Fahim and Kumar, Ananya and Yao, Huaxiu and Liang, Percy and Finn, Chelsea},
  booktitle = {International Conference on Learning Representations (ICLR)},
  year      = {2023},
  url       = {https://openreview.net/forum?id=APuPRxjHvZ}
}
```
