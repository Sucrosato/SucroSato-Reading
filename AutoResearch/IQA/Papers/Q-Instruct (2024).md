---
type: paper
title: "Q-Instruct: Improving Low-level Visual Abilities for Multi-modality Foundation Models"
year: 2024
venue: "CVPR 2024"
category: "多模态大模型评估 (MLLM-based IQA)"
tags:
  - IQA
  - paper
  - MLLM-IQA
  - Dataset
---

# Q-Instruct (2024)

> **论文标题**：*Q-Instruct: Improving Low-level Visual Abilities for Multi-modality Foundation Models*  
> **作者**：Haoning Wu, Zicheng Zhang, Erli Zhang, Chaofeng Chen, Liang Liao, Annan Wang, Kaixin Xu, Chunyi Li, Jingwen Hou, Guangtao Zhai, Geng Xue, Wenxiu Sun, Qiong Yan, Weisi Lin  
> **发表会议/期刊**：CVPR 2024  
> **所属脉络阶段**：多模态大模型评估 (MLLM-based IQA)

## 🔗 前置知识
- [[多模态大语言模型（MLLM）]] — 大规模低层视觉指令微调（Visual Instruction Tuning），赋予通用大模型专业画质观察力
- [[Q-Bench (2024)]] — 针对 Q-Bench 暴露出的开源 MLLM 低层感知短板，对症构建 20 万条高质量人类视觉反馈指令数据

## 📎 原论文与代码链接
- **原论文 PDF（本地）**：[2024_Wu_Q-Instruct.pdf](file:///E:/work/Papers/2024_Wu_Q-Instruct.pdf)
- **在线原文链接**：[Q-Instruct: Improving Low-level Visual Abilities for Multi-modality Foundation Models](https://arxiv.org/abs/2311.06783)
- **GitHub 代码仓库**：[https://github.com/Q-Future/Q-Instruct](https://github.com/Q-Future/Q-Instruct)

## 📖 论文核心内容简述
开源多模态大模型之所以对模糊、噪点和欠曝‘视而不见’，根源在于训练语料几乎全是高层图文问答。**Q-Instruct** 组织大规模人工精细标注，采集了针对 1.89 万张多样化图像的 **5.8 万条详尽人类低层视觉主观描述（Pathways）**，并衍生转化为 **20 万条多题型指令微调数据**（涵盖是非判断、多选诊断与长文本分析），在不牺牲高层通用 VQA 能力的前提下大幅跃升了开源 MLLM 的底层画质感知水平。
