---
type: paper
title: "Rich Human Feedback for Text-to-Image Generation"
year: 2024
venue: "CVPR 2024 (Best Paper Award)"
category: "AIGC 质量与人类偏好对齐 (AIGC & Reward Models)"
tags:
  - IQA
  - paper
  - AIGC-IQA
  - Dataset
  - Spatial-IQA
  - milestone
---

# RichHF-18k (2024)

> **论文标题**：*Rich Human Feedback for Text-to-Image Generation*  
> **作者**：Youwei Liang, Junfeng He, Gang Li, Peizhao Li, Arseniy Klimovskiy, Nicholas Carolan, Jiao Sun, Jordi Pont-Tuset, Sarah Young, Feng Yang, Junjie Ke, Krishnamurthy Dj Dvijotham, Katie Collins, Yiwen Luo, Yang Li, Kai J Kohlhoff, Deepak Ramachandran, Vidhya Navalpakkam  
> **发表会议/期刊**：CVPR 2024 (Best Paper Award)  
> **所属脉络阶段**：AIGC 质量与人类偏好对齐 (AIGC & Reward Models)

## 🔗 前置知识
- [[AIGC图像质量与人类偏好对齐]] — 将粗糙的单标量偏好升级为包含缺陷热力图、错配关键词与四维分数的富人类反馈
- [[ImageReward (2023)]] — 克服标量奖励模型无法指出‘生成图哪里画错了、Prompt 哪个词漏掉了’的瓶颈
- [[多模态大语言模型（MLLM）]] — 构建多模态反馈预测器 RAHF，支持局部缺陷修复重绘（Region Inpainting）与微调对齐

## 📎 原论文与代码链接
- **原论文 PDF（本地）**：[2024_Liang_RichHF-18k.pdf](file:///E:/work/Papers/2024_Liang_RichHF-18k.pdf)
- **在线原文链接**：[Rich Human Feedback for Text-to-Image Generation](https://arxiv.org/abs/2312.10240)
- **GitHub 代码仓库**：[https://github.com/google-research-datasets/richhf-18k](https://github.com/google-research-datasets/richhf-18k)

## 📖 论文核心内容简述
斩获 **CVPR 2024 最佳论文奖** 的代表作！针对文生图评估仅靠单一总分信息量匮乏的问题，Google 团队构建了 **RichHF-18k** 数据集，不仅收集真实度、图文对齐度、美学与综合四项细分打分，还让标注者在图像上 **点击标出解剖畸形/伪影区域生成空间缺陷热力图**，并在 Prompt 中 **勾选缺失或画错的关键词**。在此基础上训练的多模态模型 **RAHF** 可自动预测失真热力图驱动局部自动化重绘修复，将评估直接转化为精细生成闭环控制。
