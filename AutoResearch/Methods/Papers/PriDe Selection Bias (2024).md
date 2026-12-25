---
type: paper
title: "Large Language Models Are Not Robust Multiple Choice Selectors"
year: 2024
venue: "ICLR 2024 (Spotlight)"
category: "选项/位置偏置与推理去偏 (Selection Bias & Debiasing)"
tags:
  - Selection-Bias
  - PriDe
  - M3
  - paper
---

# PriDe Selection Bias (2024)

> **论文标题**：*Large Language Models Are Not Robust Multiple Choice Selectors*  
> **作者**：Chujie Zheng, Hao Zhou, Fandong Meng, Jie Zhou, Minlie Huang  
> **发表会议/期刊**：International Conference on Learning Representations (ICLR), 2024 (Spotlight)  
> **标识符**：arXiv:2309.03882  
> **所属模块**：M3（System-1 决策、选项与顺序偏置去偏）

## 🔗 关联笔记
- [[Selection Bias in Jev (2026)]] — 将选择偏置系统性检验延伸至 Jev 风格约束决策头
- [[CircularEval MMBench (2024)]] — 多模态基准中通过循环置换选项暴露并发评估选项顺序脆弱性
- [[LVLM Selection Bias (2025)]] — 揭示大视觉语言模型中该偏置随细粒度干扰选项难度加剧的现象与 logit 级修正
- [[Type-Safe Is Not Error-Free (2026)]] — 共同揭示 `A–E` 词元先验与字面先验对原生 `lm_head` 读出的潜在干扰

## 📎 原论文与代码链接
- **在线原文**：[Large Language Models Are Not Robust Multiple Choice Selectors (arXiv)](https://arxiv.org/abs/2309.03882) · [OpenReview](https://openreview.net/forum?id=shr9et6zQI)
- **代码/主页**：[chujiezheng/LLM-MCQ-Bias](https://github.com/chujiezheng/LLM-MCQ-Bias)

## 📖 核心方法与主要发现
- **选择偏置与 RStd 度量**：定义 **RStd**（各选项 ID 如 A/B/C/D 召回率的标准差）量化多选题选择偏置。在 MMLU 等基准中，仅将正确答案全部移至 D 槽位即可导致 `gpt-3.5-turbo` 准确率骤降 **6.3 个百分点**（67.2% → 60.9%）。
- **根因诊断（Token Bias）**：通过消融实验（直接移除选项 ID 字母改为比较内容似然时 RStd 大幅降低，而单纯替换或打乱符号几乎不改变 RStd），证实偏差主要来自模型对特定选项词元（如 `'A'`）赋予的固有先验概率质量（Token Bias），而非单纯理解能力缺失。
- **PriDe 无监督推理期去偏**：通过仅对 **5% 测试样本**做选项内容全排列来无标签估计模型对选项 ID 的先验概率分布 $\hat{P}_{\text{prior}}$，并在剩余样本上做逐样本去偏校准。
- **MMLU 定量结果（20 个 LLM 零样本均表现）**：`PriDe (5%)` 仅需 **1.15×** 标准推理开销即可将 RStd 平均降低 **-7.6** 并提升准确率 **+1.2**，逼近 4× 计算代价的全循环置换基线（RStd -8.7）。

## 🎯 对 Jev-IQA 的启示、可比口径与边界
- **可借鉴机制 / 证伪依据**：直接解释了为何原生 `Qwen3.5-4B`（causal VLM）在 IQA 五档打分探针中出现高达 `0.2589` 的选项倒序偏差，而 [[SingVL S1 (2026)]] 借前缀双向注意力将偏置压低 7.7×（至 `0.0338`）。同时，PriDe 风格的先验分离校准（如在少量样本上估计 `A–E` 先验偏移）可作为零样本和微调后 MLLM 的推理期去偏基线。
- **训练与评测口径**：标准 PriDe 假设选项内容可做等价排列且无固定序关系；但在 IQA 有序五档量表（`Bad < Poor < Fair < Good < Excellent`）中，选项本身有单调语义序，因此应区分“槽位/字母 ID 偏置”与“单调序先验”，在成对比较（2AFC）及正/倒序探针（`A:Bad..E:Excellent` vs `A:Excellent..E:Bad`）下分别测算 `ΔSRCC` 与 `Mean |s_fwd - s_rev|`。
- **与 Jev-IQA（单图零生成）的差异与适配边界**：Jev-IQA 采用原生 `lm_head` 单步读出，不经自由生成链即可直接读取并在线减去字母先验或联合使用前缀双向注意力从结构端治本。

## 📚 BibTeX
```bibtex
@inproceedings{zheng2024pride,
  title     = {Large Language Models Are Not Robust Multiple Choice Selectors},
  author    = {Zheng, Chujie and Zhou, Hao and Meng, Fandong and Zhou, Jie and Huang, Minlie},
  booktitle = {International Conference on Learning Representations (ICLR)},
  year      = {2024},
  url       = {https://openreview.net/forum?id=shr9et6zQI}
}
```
