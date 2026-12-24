---
type: paper
title: "Towards Open-Ended Visual Quality Comparison"
year: 2024
venue: "ECCV 2024 (Oral)"
category: "多模态大模型评估 (MLLM-based IQA)"
tags:
  - IQA
  - MLLM-IQA
  - visual-comparison
  - co-instruct
  - paper
---

# Co-Instruct (2024)

> **论文标题**：*Towards Open-Ended Visual Quality Comparison*  
> **作者**：Haoning Wu, Hanwei Zhu, Zicheng Zhang, Erli Zhang, Chaofeng Chen, Liang Liao, Chunyi Li, Annan Wang, Wenxiu Sun, Qiong Yan, Xiaohong Liu, Guangtao Zhai, Shiqi Wang, Weisi Lin  
> **发表会议/期刊**：ECCV 2024 (Oral)  
> **标识符**：arXiv:2402.16641  
> **所属模块**：M5（同源/跨源多图质量比较与 MLLM 比较范式对照）

## 🔗 关联笔记
- [[Compare2Score (2024)]] — 同属 Q-Future 团队，从双图比较概率迈向多图锚点连续分数反解
- [[Q-Bench (2024)]] — 前序单图低层感知基准，Co-Instruct 将其扩展至多图开放式比较
- [[Q-Bench+ (2024)]] — 面向单图到双图低层比较的标准化测评集
- [[DepictQA (2024)]] — 同样聚焦语言化比较与质量归因，侧重全参考/失真细节推理

## 📎 原论文与代码链接
- **在线原文**：[Towards Open-Ended Visual Quality Comparison](https://arxiv.org/abs/2402.16641)
- **代码/主页**：[https://github.com/Q-Future/Co-Instruct](https://github.com/Q-Future/Co-Instruct)

## 📖 核心方法与主要发现
- **开放式多图质量比较范式**：针对传统 IQA 绝对标量受主观尺度偏移限制的问题，提出首个面向多图（2–4 张）开放式质量比较与推理的多模态大模型 **Co-Instruct**。
- **Co-Instruct-562K 数据构建管线**：结合两条路径构建 56.2 万条比较指令数据——（1）**Merge2Compare**：利用 LLM 将已有单图画质描述（如 Q-Instruct）融合改写为双图/多图比较文本；（2）**Teach2Compare**：以 GPT-4V 为教师模型在无标注图像组上生成对比伪标签。
- **MICBench 多图比较基准与定量表现**：构建包含 2,000 道多图（3–4 张）选择题的 **MICBench**。实验表明，Co-Instruct 平均准确率超越同期开源 LMM 约 30 个百分点以上，并在多个质量比较选择题基准与 MICBench 上超越其教师模型 GPT-4V。

## 🎯 对 Jev-IQA 的启示、可比口径与边界
- **可借鉴机制 / 证伪依据**：证明“比较式监督”能有效迫使视觉编码器对齐相对感知差异而非记忆单图绝对量纲；同时提示当比较对象跨越不同内容或不同退化类型时，单纯的单图描述拼接（Merge2Compare）仍依赖一致的跨图像质量标准。
- **训练与评测口径**：Co-Instruct 属于 **双图/多图联合输入 + 自回归文本生成（System-2）** 范式，推理成本随图像对数量二次增长（$O(N^2)$）。
- **与 Jev-IQA（单图零生成）的差异与适配边界**：Jev-IQA 严守单图单次前向与零生成约束（推理 $O(N)$），只在训练阶段（`M1–M3`）通过配对比较损失（对比分差）校准单图标量头；因此 Co-Instruct 只能作为高成本双图上限参考，不能直接迁移其多图同时输入推理机制。

## 📚 BibTeX
```bibtex
@inproceedings{wu2024coinstruct,
  title={Towards Open-Ended Visual Quality Comparison},
  author={Wu, Haoning and Zhu, Hanwei and Zhang, Zicheng and Zhang, Erli and Chen, Chaofeng and Liao, Liang and Li, Chunyi and Wang, Annan and Sun, Wenxiu and Yan, Qiong and Liu, Xiaohong and Zhai, Guangtao and Wang, Shiqi and Lin, Weisi},
  booktitle={Proceedings of the European Conference on Computer Vision (ECCV)},
  year={2024},
  eprint={2402.16641},
  archivePrefix={arXiv}
}
```
