---
type: paper
title: "Adaptive Image Quality Assessment via Teaching Large Multimodal Model to Compare"
year: 2024
venue: "NeurIPS 2024 (Spotlight)"
category: "多模态大模型评估 (MLLM-based IQA)"
tags:
  - IQA
  - paper
  - MLLM-IQA
  - NR-IQA
  - milestone
---

# Compare2Score (2024)

> **论文标题**：*Adaptive Image Quality Assessment via Teaching Large Multimodal Model to Compare*  
> **作者**：Hanwei Zhu, Haoning Wu, Yixuan Li, Zicheng Zhang, Baoliang Chen, Lingyu Zhu, Yuming Fang, Guangtao Zhai, Weisi Lin, Shiqi Wang  
> **发表会议/期刊**：NeurIPS 2024 (Spotlight)  
> **所属脉络阶段**：多模态大模型评估 (MLLM-based IQA)

## 🔗 前置知识
- [[Q-Align (2024)]] — 解决绝对等级词评分模型跨数据集泛化时面临的感知尺度偏移与合成失真性能退化问题
- [[UNIQUE (2021)]] — 延续利用数据集内相对成对比较规避跨库绝对 MOS 量纲不一致的核心洞见
- [[主观质量评估与MOS]] — 推理阶段将待测图像与一组代表性锚点图像（Anchor Images）软比较，通过最大后验估计（MAP）自适应解算连续分数

## 📎 原论文与代码链接
- **原论文 PDF（本地）**：[2024_Zhu_Compare2Score.pdf](file:///E:/work/Papers/2024_Zhu_Compare2Score.pdf)
- **在线原文链接**：[Adaptive Image Quality Assessment via Teaching Large Multimodal Model to Compare](https://arxiv.org/abs/2405.19298)
- **GitHub 代码仓库**：[https://github.com/Q-Future/Compare2Score](https://github.com/Q-Future/Compare2Score)

## 📖 论文核心内容简述
直接教大模型打‘绝对等级’容易受单一训练集尺度偏置束缚，而‘两图对比谁更好’则具有跨场景普适性。**Compare2Score** 将多源数据集转化为海量同库图像对比较指令训练 MLLM 预测 `'Yes'`/`'No'` 优胜概率；推理时无需遍历全库，仅选取少量覆盖不同质量区间的 **锚点图像（Anchors）** 与待测图并行软比较，利用概率图最大后验（MAP）优雅反解出精确自适应的全局连续质量分，在零样本跨库与合成失真评测上大幅超越 Q-Align。
