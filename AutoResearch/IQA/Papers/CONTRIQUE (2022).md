---
type: paper
title: "Image Quality Assessment using Contrastive Learning"
year: 2022
venue: "IEEE Transactions on Image Processing (TIP) 2022"
category: "自监督与失真流形学习 (Self-Supervised NR-IQA)"
tags:
  - IQA
  - paper
  - NR-IQA
  - Self-Supervised
  - milestone
---

# CONTRIQUE (2022)

> **论文标题**：*Image Quality Assessment using Contrastive Learning*  
> **作者**：Pavan C. Madhusudana, Neil Birkbeck, Yilin Wang, Balu Adsumilli, Alan C. Bovik  
> **发表会议/期刊**：IEEE Transactions on Image Processing (TIP) 2022  
> **所属脉络阶段**：自监督与失真流形学习 (Self-Supervised NR-IQA)

## 🔗 前置知识
- [[无参考图像质量评估（NR-IQA）]] — 突破人类 MOS 标注样本稀缺限制的自监督无参考表征学习框架
- [[对比学习与自监督表征学习]] — 将失真类型与失真等级联合定义为伪类别，结合无标签真实图像多尺度一致性进行对比学习
- [[NIQE (2013)]] — 冻结预训练编码器后仅需简单岭回归（Ridge Regression）即可超越众多端到端监督模型

## 📎 原论文与代码链接
- **原论文 PDF（本地）**：[2022_Madhusudana_CONTRIQUE.pdf](file:///E:/work/Papers/2022_Madhusudana_CONTRIQUE.pdf)
- **在线原文链接**：[Image Quality Assessment using Contrastive Learning](https://arxiv.org/abs/2110.13266)
- **GitHub 代码仓库**：[https://github.com/pavancm/CONTRIQUE](https://github.com/pavancm/CONTRIQUE)

## 📖 论文核心内容简述
**CONTRIQUE** 将对比自监督学习成功引入盲图像质量评估：把‘同种合成失真类型且同退化强度’的不同图像块，以及‘同一真实世界图像同一尺度下的不同裁剪块’视为正样本对（显式禁止改变画质的翻转/颜色增强，同时强制跨长宽比与多尺度分辨敏感性）。预训练完成后完全冻结 ResNet-50 骨干，仅训练单层线性岭回归器即可在合成与真实基准上展现出极强的零样本与少样本泛化力。
