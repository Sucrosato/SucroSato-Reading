---
type: paper
title: "Enhancing Descriptive Image Quality Assessment with A Large-scale Multi-modal Dataset"
year: 2024
venue: "IEEE TIP (arXiv:2405.18842)"
category: "多模态大模型评估 (MLLM-based IQA)"
tags:
  - IQA
  - MLLM-IQA
  - descriptive-IQA
  - depictqa
  - paper
---

# DepictQA-Wild (2024)

> **论文标题**：*Enhancing Descriptive Image Quality Assessment with A Large-scale Multi-modal Dataset*（项目名：**DepictQA-Wild / Enhanced DepictQA**）  
> **作者**：Zhiyuan You, Jinjin Gu, Xin Cai, Zheyuan Li, Kaiwen Zhu, Chao Dong, Tianfan Xue  
> **发表会议/期刊**：IEEE Transactions on Image Processing (TIP) / arXiv 2024  
> **标识符**：arXiv:2405.18842  
> **所属模块**：M5 / M6（多任务质量与失真联合描述、全参考与无参考统一及置信度过滤）

## 🔗 关联笔记
- [[DepictQA (2024)]] — 前作 DepictQA-v1（ECCV 2024），首次提出全参考描述性 IQA
- [[DeQA-Score (2025)]] — 同团队后续工作，进一步将离散分布与 Thurstone 排序融入精确打分
- [[Co-Instruct (2024)]] — 同期比较型 MLLM 工作，对比“自由比较对话”与“结构化真值引导训练”

## 📎 原论文与代码链接
- **在线原文**：[Enhancing Descriptive Image Quality Assessment with A Large-scale Multi-modal Dataset](https://arxiv.org/abs/2405.18842)
- **代码/主页**：[https://github.com/XPixelGroup/DepictQA](https://github.com/XPixelGroup/DepictQA) · [https://depictqa.github.io/depictqa-wild/](https://depictqa.github.io/depictqa-wild/)

## 📖 核心方法与主要发现
- **多功能统一任务范式**：将单图质量评估与双图比较、简短/详尽描述、全参考（FR）与无参考（NR）统一于同一 VLM 框架，覆盖合成（KADID、CSIQ、BAPPS）、真实（KonIQ-10k）与 AIGC 场景。
- **DQ-495K 大规模真值引导数据集**：基于真实图像退化真值（涵盖 35 种失真类型、5 个强度等级）与“简略-详尽联合构建管线”生成 49.5 万条高质量多模态样本，避免纯无约束 GPT 蒸馏带来的失真幻觉。
- **分辨率保留与词元置信度估计**：训练阶段保留原图分辨率以防止插值抹除高频模糊/噪声细节，并在推理时通过生成词元概率估计回答置信度以过滤低质量输出。

## 🎯 对 Jev-IQA 的启示、可比口径与边界
- **可借鉴机制 / 证伪依据**：（1）覆盖 35 类失真的真值引导构造印证了我们 12-24 诊断中的关键假说——若合成操作覆盖过窄（如仅 JPEG 与白噪声），模型在跨细类比较上会出现系统性偏移；（2）保留原始分辨率提示高分辨率细节对区分“真锐利”与“伪噪声/振铃”的重要性。
- **训练与评测口径**：DepictQA-Wild 既做图像级描述也做基于 BAPPS/KADID 的双图比较，定量分数评估需依赖概率映射或辅助头，而对比准确率依赖双图联合输入。
- **与 Jev-IQA（单图零生成）的差异与适配边界**：Jev-IQA 无文本生成、不依赖参考图输入；其“全分辨率细节保持”与“细粒度多失真覆盖”可直接指导 `M0–M3` 与后续纯 KonIQ 合成操作扩充实验，但不可照搬其双图自回归生成框架。

## 📚 BibTeX
```bibtex
@article{you2024depictqawild,
  title={Enhancing Descriptive Image Quality Assessment with A Large-scale Multi-modal Dataset},
  author={You, Zhiyuan and Gu, Jinjin and Cai, Xin and Li, Zheyuan and Zhu, Kaiwen and Dong, Chao and Xue, Tianfan},
  journal={IEEE Transactions on Image Processing},
  year={2024},
  eprint={2405.18842},
  archivePrefix={arXiv}
}
```
