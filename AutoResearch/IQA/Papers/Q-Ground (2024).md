---
type: paper
title: "Q-Ground: Image Quality Grounding with Large Multi-modality Models"
year: 2024
venue: "ACM Multimedia (ACM MM) 2024 (Oral)"
category: "多模态大模型评估 (MLLM-based IQA)"
tags:
  - IQA
  - paper
  - MLLM-IQA
  - Spatial-IQA
---

# Q-Ground (2024)

> **论文标题**：*Q-Ground: Image Quality Grounding with Large Multi-modality Models*  
> **作者**：Chaofeng Chen, Sensen Yang, Haoning Wu, Liang Liao, Zicheng Zhang, Annan Wang, Wenxiu Sun, Qiong Yan, Weisi Lin  
> **发表会议/期刊**：ACM Multimedia (ACM MM) 2024 (Oral)  
> **所属脉络阶段**：多模态大模型评估 (MLLM-based IQA)

## 🔗 前置知识
- [[多模态大语言模型（MLLM）]] — 赋予多模态大模型根据自然语言画质描述精准分割出像素级失真区域掩码的能力
- [[Q-Instruct (2024)]] — 从整图文本问答推进到‘文本失真描述 + 像素级空间掩码（Mask）’联合对齐
- [[PaQ-2-PiQ (2020)]] — 将局部空间质量感知从规则矩形网格升级为任意语义形状的精细失真区域定位

## 📎 原论文与代码链接
- **原论文 PDF（本地）**：[2024_Chen_Q-Ground.pdf](file:///E:/work/Papers/2024_Chen_Q-Ground.pdf)
- **在线原文链接**：[Q-Ground: Image Quality Grounding with Large Multi-modality Models](https://arxiv.org/abs/2407.17035)
- **GitHub 代码仓库**：[https://github.com/Q-Future/Q-Ground](https://github.com/Q-Future/Q-Ground)

## 📖 论文核心内容简述
当用户或下游局部修复模型询问‘这张照片哪里过曝了、哪一块有运动模糊’时，仅靠文字描述仍缺乏精确空间坐标。**Q-Ground** 定义了 **图像质量空间定位（Image Quality Grounding）** 新任务并构建大规模精细掩码标注数据集 **Q-Ground-100K**，连接多尺度视觉特征解码器与多模态大模型，首次实现同时用自然语言解释局部退化类型并输出对应的像素级分割掩码。
