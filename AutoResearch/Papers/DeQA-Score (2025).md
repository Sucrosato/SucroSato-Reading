---
type: paper
title: "Teaching Large Language Models to Regress Accurate Image Quality Scores using Score Distribution"
year: 2025
venue: "CVPR 2025"
category: "多模态大模型评估 (MLLM-based IQA)"
tags:
  - IQA
  - paper
  - MLLM-IQA
  - NR-IQA
  - milestone
---

# DeQA-Score (2025)

> **论文标题**：*Teaching Large Language Models to Regress Accurate Image Quality Scores using Score Distribution*  
> **作者**：Zhiyuan You, Xin Cai, Jinjin Gu, Tianfan Xue, Chao Dong  
> **发表会议/期刊**：CVPR 2025  
> **所属脉络阶段**：多模态大模型评估 (MLLM-based IQA)

## 🔗 前置知识
- [[Q-Align (2024)]] — 彻底修复 Q-Align 硬性单热（One-hot）离散化丢失分数连续精度与评分方差信息的理论缺陷
- [[NIMA (2018)]] — 将人类评分分布建模与离散等级词输出分布通过 KL 散度软标签对齐
- [[UNIQUE (2021)]] — 联合预测得分期望与不确定性方差，引入基于 Thurstone 模型的跨数据集保真度损失
- [[DepictQA (2024)]] — 补齐 DepictQA 家族在超高精度定量回归上的拼图

## 📎 原论文与代码链接
- **原论文 PDF（本地）**：[2025_You_DeQA-Score.pdf](file:///E:/work/Papers/2025_You_DeQA-Score.pdf)
- **在线原文链接**：[Teaching Large Language Models to Regress Accurate Image Quality Scores using Score Distribution](https://arxiv.org/abs/2501.11561)
- **GitHub 代码仓库**：[https://github.com/zhiyuanyou/DeQA-Score](https://github.com/zhiyuanyou/DeQA-Score)

## 📖 论文核心内容简述
Q-Align 将 `3.49` 分和 `2.51` 分都粗暴硬截断为同一个 One-hot 标签 `'fair' (3)`，且交叉熵损失认为把 `'good'` 错判为 `'fair'` 和错判为 `'bad'` 的惩罚完全一样！**DeQA-Score** 切中要害：利用数据集自带的评分均值与方差 $(\mu, \sigma^2)$ 积分构造保持前二阶矩不变的 **高斯离散软标签（Soft Label）**，以 KL 散度监督五个等级词概率分布，并同时输出预测方差结合 **Thurstone 保真度损失** 支持多库无损联训，成为 2025 年精度最高的标杆级 MLLM 评分器。
