---
type: paper
title: "Qwen3-VL Technical Report"
year: 2025
venue: "arXiv:2511.21631 (2025)"
category: "多模态基础模型 (Multimodal Foundation Models)"
tags:
  - MLLM
  - Qwen
  - paper
---

# Qwen3-VL (2025)

> **论文标题**：*Qwen3-VL Technical Report*  
> **作者**：Shuai Bai, Yuxuan Cai, Ruizhe Chen, Keqin Chen, Xionghui Chen, Zesen Cheng, Lianghao Deng, Wei Ding, Chang Gao, Chunjiang Ge, Wenbin Ge, Zhifang Guo, Qidong Huang, Jie Huang, Fei Huang, Binyuan Hui, Shutong Jiang, Zhaohai Li, Mingsheng Li, Mei Li, Kaixin Li, Zicheng Lin, Junyang Lin, Xuejing Liu, Jiawei Liu, Chenglong Liu, Yang Liu, Dayiheng Liu, Shixuan Liu, Dunjie Lu, Ruilin Luo, Chenxu Lv, Rui Men, Lingchen Meng, Xuancheng Ren, Xingzhang Ren, Sibo Song, Yuchong Sun, Jun Tang, Jianhong Tu, Jianqiang Wan, Peng Wang, Pengfei Wang, Qiuyue Wang, Yuxuan Wang, Tianbao Xie, Yiheng Xu, Haiyang Xu, Jin Xu, Zhibo Yang, Mingkun Yang, Jianxin Yang, An Yang, Bowen Yu, Fei Zhang, Hang Zhang, Xi Zhang, Bo Zheng, Humen Zhong, Jingren Zhou, Fan Zhou, Jing Zhou, Yuanzhi Zhu, Ke Zhu  
> **发表会议/期刊**：arXiv preprint, 2025  
> **标识符**：`arXiv:2511.21631`  
> **所属模块**：M1 / M3（基础模型与多层视觉特征注入先例）

## 🔗 关联笔记
- [[Qwen2.5-VL (2025)]] — 前代纯动态 ViT + M-RoPE 架构基础
- [[Qwen3.5 (2026)]] — 进一步引入原生早融合与 Gated DeltaNet 混合注意力的下一代底座
- [[Jev-IQA 方法与论文索引]] — 第 2.2 节 DeepStack 多层视觉融合机制在 D6-V 中的直接结构参照

## 📎 原论文与代码链接
- **在线原文**：[Qwen3-VL Technical Report (arXiv:2511.21631)](https://arxiv.org/abs/2511.21631)
- **代码/主页**：[https://github.com/QwenLM/Qwen3-VL](https://github.com/QwenLM/Qwen3-VL)

## 📖 核心方法与主要发现
- **DeepStack 多层级视觉注入（第 2.2 节、表 12）**：突破传统 VLM 仅将 ViT 最末层特征送入语言模型输入层的范式，从 ViT 多个中间层提取视觉 Token 并分层注入到语言模型的对应浅层残差流中，使语言主干能够同时保留低层空间/纹理细节与高层语义抽象。
- **Interleaved-MRoPE 与文本-时间戳对齐**：采用交错式多维旋转位置编码，强化长视频时空对齐与跨模态空间定位精度。
- **全尺寸密集与 MoE 覆盖**：提供从端侧 2B/4B/8B 密集模型到大规模 MoE 的完整规格（其中 `Qwen/Qwen3-VL-4B-Instruct` 作为纯 Transformer 架构对齐参照）。

## 🎯 对 Jev-IQA 的启示、可比口径与边界
- **可借鉴机制 / 证伪依据**：DeepStack 机制为 Jev-IQA 的 **D6-V 多层 ViT 视觉特征融合** 提供了官方架构先例——提示仅读取 ViT 末层 Token 会损失对细微噪声、模糊和伪影敏感的浅中层高频表征。
- **训练与评测口径**：需注意在本地 `Qwen3.5-4B` 模型配置中 `deepstack_visual_indexes` 默认为空（未启用中间层直注），因此 D6-V 的外部多层拼接或 Merger 前残差融合实验，需明确区分其与 Qwen3-VL 原论文“分层注入 LLM 内部”的注入位置差异。
- **与 Jev-IQA（单图零生成）的差异与适配边界**：`Qwen/Qwen3-VL-4B-Instruct` 在部署计划中亦作为无 GDN 算子依赖的纯 Transformer 兜底对照底座。

## 📚 BibTeX
```bibtex
@article{bai2025qwen3vl,
  title={Qwen3-VL Technical Report},
  author={Bai, Shuai and Cai, Yuxuan and Chen, Ruizhe and Chen, Keqin and Chen, Xionghui and Cheng, Zesen and Deng, Lianghao and Ding, Wei and Gao, Chang and Ge, Chunjiang and others},
  journal={arXiv preprint arXiv:2511.21631},
  year={2025}
}
```
