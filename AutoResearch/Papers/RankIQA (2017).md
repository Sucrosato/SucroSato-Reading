---
type: paper
title: "RankIQA: Learning from Rankings for No-Reference Image Quality Assessment"
year: 2017
venue: "ICCV 2017"
category: "深度 CNN 无参考评估 (Deep CNN NR-IQA)"
tags:
  - IQA
  - paper
  - NR-IQA
  - Deep-Learning
  - learning-to-rank
---

# RankIQA (2017)

> **论文标题**：*RankIQA: Learning from Rankings for No-Reference Image Quality Assessment*  
> **作者**：Xialei Liu, Joost van de Weijer, Andrew D. Bagdanov  
> **发表会议/期刊**：ICCV 2017  
> **所属脉络阶段**：深度 CNN 无参考评估 (Deep CNN NR-IQA)

## 🔗 前置知识
- [[CNNIQA (2014)]] — 解决早期小网络表达力不足、而深层骨干网络（如 VGG-16）在小规模 IQA 数据集上严重过拟合的矛盾
- [[卷积神经网络（CNN）与深度视觉表征]] — 通过孪生网络（Siamese Network）排序预训练向单分支回归网络迁移权重
- [[主观质量评估与MOS]] — 巧妙利用同源图像不同退化强度的天然序关系替代昂贵的人工 MOS 标注

## 📎 原论文与代码链接
- **原论文 PDF（本地）**：[2017_Liu_RankIQA.pdf](file:///E:/work/Papers/2017_Liu_RankIQA.pdf)
- **在线原文链接**：[RankIQA: Learning from Rankings for No-Reference Image Quality Assessment](https://arxiv.org/abs/1707.08347)
- **GitHub 代码仓库**：[https://github.com/xialeiliu/RankIQA](https://github.com/xialeiliu/RankIQA)

## 📖 论文核心内容简述
**RankIQA** 提出了一个极具启发性的弱监督数据扩增思路：虽然我们不知道任意一张失真图像的精确人类 MOS 分数，但对同一张干净图像施加不同强度的高斯模糊或 JPEG 压缩（例如压缩率 $Q=10$ 与 $Q=50$），其 **相对质量高低顺序是绝对确定且零标注成本的**！作者先在海量合成退化排序对上用孪生 VGG-16 网络训练成对 Margin Ranking Loss 学习通用失真敏感表征，再提取单分支权重在少量真实 MOS 数据上微调（并提出高效反向传播技巧），开启了 IQA 领域的排序学习热潮。
