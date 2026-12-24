---
type: paper
title: "Qwen2.5-VL Technical Report"
year: 2025
venue: "arXiv:2502.13923 (2025)"
category: "多模态基础模型 (Multimodal Foundation Models)"
tags:
  - MLLM
  - Qwen
  - paper
---

# Qwen2.5-VL (2025)

> **论文标题**：*Qwen2.5-VL Technical Report*  
> **作者**：Shuai Bai, Keqin Chen, Xuejing Liu, Jialin Wang, Wenbin Ge, Sibo Song, Kai Dang, Peng Wang, Shijie Wang, Jun Tang, Humen Zhong, Yuanzhi Zhu, Mingkun Yang, Zhaohai Li, Jianqiang Wan, Pengfei Wang, Wei Ding, Zheren Fu, Yiheng Xu, Jiabo Ye, Xi Zhang, Tianbao Xie, Zesen Cheng, Hang Zhang, Zhibo Yang, Haiyang Xu, Junyang Lin (Qwen Team, Alibaba Group)  
> **发表会议/期刊**：arXiv preprint, 2025  
> **标识符**：`arXiv:2502.13923`  
> **所属模块**：M1（基础模型引用）

## 🔗 关联笔记
- [[Qwen3-VL (2025)]] — 下一代引入 DeepStack 多层视觉注入与交错 M-RoPE 的架构演进版本
- [[Qwen3.5 (2026)]] — 进一步演化为原生早融合与 3:1 Gated DeltaNet 混合注意力的 Jev-IQA 主底座
- [[Q-Insight (2025)]] — 基于 `Qwen2.5-VL-7B-Instruct` 进行 GRPO 视觉强化学习 IQA
- [[VisualQuality-R1 (2025)]] — 基于 `Qwen2.5-VL-7B-Instruct` 进行 RL2R 排序强化学习 IQA

## 📎 原论文与代码链接
- **在线原文**：[Qwen2.5-VL Technical Report (arXiv:2502.13923)](https://arxiv.org/abs/2502.13923)
- **代码/主页**：[https://github.com/QwenLM/Qwen2.5-VL](https://github.com/QwenLM/Qwen2.5-VL)

## 📖 核心方法与主要发现
- **原生动态分辨率 ViT**：重新设计视觉编码器，采用原生动态分辨率输入并引入窗口注意力（Window Attention）降低高分辨率视觉计算复杂度，仅保留少量全注意力层并结合 SwiGLU 与 RMSNorm 对齐语言主干。
- **空间与时间坐标感知**：将旋转位置编码升级为面向绝对像素坐标与绝对时间间隔的多维 M-RoPE（Multimodal RoPE），显著提升细粒度目标定位、文档解析与长视频理解能力。
- **模型谱系与参数规模**：开源提供 3B、7B 与 72B 三个核心尺寸（其中 `Qwen2.5-VL-7B-Instruct` 约 8.3B 总参数），成为 2025 年 RL-IQA（如 [[Q-Insight (2025)]]、[[VisualQuality-R1 (2025)]]）最主流的开源多模态底座。

## 🎯 对 Jev-IQA 的启示、可比口径与边界
- **可借鉴机制 / 证伪依据**：在 Jev-IQA 基线矩阵中，`Qwen2.5-VL-7B-Instruct` 作为 **B0'** 传统大参数纯 Transformer VLM 零样本参照（`A–E` logits 读出）：四库均值 SRCC 为 `0.6933`（KonIQ `0.6890`、LIVE-WILD `0.7476`、AGIQA3K `0.7547`、KADID10K `0.5821`），单图推理耗时 `385.1 ms`、峰值显存 `15.66 GB`——对比之下，仅 4B 参数的 `Qwen3.5-4B` 在零样本四库均值（`0.7620`）、推理速度（`179.9 ms/img`）与显存占用（`8.90 GB`）上全面占优。
- **训练与评测口径**：引述 [[Q-Insight (2025)]] 与 [[VisualQuality-R1 (2025)]] 时需注明其底座为 `Qwen2.5-VL-7B-Instruct`（7B 级、需 CoT 采样生成），而 Jev-IQA 采用 `Qwen3.5-4B`（4B 级、单步零生成），存在底座代际与参数/算力预算差异。
- **与 Jev-IQA（单图零生成）的差异与适配边界**：原生面向自回归多模态生成，需通过模板截断与词表单 Token 对齐提取离散选项 logits。

## 📚 BibTeX
```bibtex
@article{bai2025qwen25vl,
  title={Qwen2.5-VL Technical Report},
  author={Bai, Shuai and Chen, Keqin and Liu, Xuejing and Wang, Jialin and Ge, Wenbin and Song, Sibo and Dang, Kai and Wang, Peng and Wang, Shijie and Tang, Jun and Zhong, Humen and Zhu, Yuanzhi and Yang, Mingkun and Li, Zhaohai and Wan, Jianqiang and Wang, Pengfei and Ding, Wei and Fu, Zheren and Xu, Yiheng and Ye, Jiabo and Zhang, Xi and Xie, Tianbao and Cheng, Zesen and Zhang, Hang and Yang, Zhibo and Xu, Haiyang and Lin, Junyang},
  journal={arXiv preprint arXiv:2502.13923},
  year={2025}
}
```
