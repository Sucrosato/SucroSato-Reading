---
type: paper
title: "Pick-a-Pic: An Open Dataset of User Preferences for Text-to-Image Generation"
year: 2023
venue: "NeurIPS 2023"
category: "AIGC 质量与人类偏好对齐 (AIGC & Reward Models)"
tags:
  - IQA
  - paper
  - AIGC-IQA
  - CLIP-IQA
  - Dataset
---

# PickScore (2023)

> **论文标题**：*Pick-a-Pic: An Open Dataset of User Preferences for Text-to-Image Generation*  
> **作者**：Yuval Kirstain, Adam Polyak, Uriel Singer, Shahbuland Matiana, Joe Penna, Omer Levy  
> **发表会议/期刊**：NeurIPS 2023  
> **所属脉络阶段**：AIGC 质量与人类偏好对齐 (AIGC & Reward Models)

## 🔗 前置知识
- [[AIGC图像质量与人类偏好对齐]] — 通过免费在线文生图 Web 应用从真实创作者处有机收集超 50 万条自然偏好
- [[视觉-语言预训练模型（CLIP）]] — 基于 CLIP-ViT-H/14 微调双塔内积并支持平局（Tie）软标签的 KL 散度偏好损失
- [[主观质量评估与MOS]] — 证明在文生图评测中成对偏好模型显著优于零样本 FID 与原始 CLIP Score

## 📎 原论文与代码链接
- **原论文 PDF（本地）**：[2023_Kirstain_PickScore.pdf](file:///E:/work/Papers/2023_Kirstain_PickScore.pdf)
- **在线原文链接**：[Pick-a-Pic: An Open Dataset of User Preferences for Text-to-Image Generation](https://arxiv.org/abs/2305.01569)
- **GitHub 代码仓库**：[https://github.com/yuvalkirstain/PickScore](https://github.com/yuvalkirstain/PickScore)

## 📖 论文核心内容简述
众包雇佣工人往往机械勾选而缺乏真实创作意图。作者搭建免费文生图平台 **Pick-a-Pic**，让真实用户在生成图像时自然点击更满意的结果（或标记两者平局），积累超 **50 万次** 高生态效度人类偏好与 3.5 万条真实 Prompt，并微调 CLIP 训练出极高效的 **PickScore**，在预测人类偏好上甚至达到超越普通单个人类标注者一致性的精度，广泛用于扩散模型 Best-of-N 采样重排与 DPO 训练。
