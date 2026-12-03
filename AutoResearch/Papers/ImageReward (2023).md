---
type: paper
title: "ImageReward: Learning and Evaluating Human Preferences for Text-to-Image Generation"
year: 2023
venue: "NeurIPS 2023"
category: "AIGC 质量与人类偏好对齐 (AIGC & Reward Models)"
tags:
  - IQA
  - paper
  - AIGC-IQA
  - RL-Agentic-IQA
  - milestone
---

# ImageReward (2023)

> **论文标题**：*ImageReward: Learning and Evaluating Human Preferences for Text-to-Image Generation*  
> **作者**：Jiazheng Xu, Xiao Liu, Yuchen Wu, Yuxuan Tong, Qinkai Li, Ming Ding, Jie Tang, Yuxiao Dong  
> **发表会议/期刊**：NeurIPS 2023  
> **所属脉络阶段**：AIGC 质量与人类偏好对齐 (AIGC & Reward Models)

## 🔗 前置知识
- [[AIGC图像质量与人类偏好对齐]] — 首个通用文生图人类偏好奖励模型（Reward Model）与直接梯度微调框架
- [[主观质量评估与MOS]] — 标注 13.7 万对专家级图文对齐、肢体结构合理性与毒性/偏见排序比较数据
- [[视觉-语言预训练模型（CLIP）]] — 采用图文交叉注意力基座 BLIP 克服纯双塔 CLIP 难以细粒度核对复杂文本指令的短板

## 📎 原论文与代码链接
- **原论文 PDF（本地）**：[2023_Xu_ImageReward.pdf](file:///E:/work/Papers/2023_Xu_ImageReward.pdf)
- **在线原文链接**：[ImageReward: Learning and Evaluating Human Preferences for Text-to-Image Generation](https://arxiv.org/abs/2304.05977)
- **GitHub 代码仓库**：[https://github.com/THUDM/ImageReward](https://github.com/THUDM/ImageReward)

## 📖 论文核心内容简述
FID 和纯 CLIP Score 无法识别扩散模型生成的肢体畸形、数量错误与审美违和。**ImageReward** 系统构建了面向文生图的多维人类标注管线与 13.7 万对偏好比较数据集，基于 BLIP 训练出首个通用文生图人类偏好奖励模型；更进一步提出 **ReFL（Reward Feedback Learning）** 算法，洞察到扩散去噪后期的中间潜变量已能清晰体现人类偏好差异，从而绕过不可微采样链直接将 ImageReward 梯度回传微调 Stable Diffusion，开创了视觉生成模型 RLHF/奖励对齐先河。
