---
type: paper
title: "VisualJevBench: A Benchmark and Black-Box Attacks for Visual Typed Decision Models"
year: 2026
venue: "arXiv 2026"
category: "偏置、一致性与安全鲁棒性 (Bias, Coherence & Adversarial Robustness)"
tags:
  - Jev
  - paper
  - Jev-Multimodal
  - Jev-Robustness
---

# VisualJevBench (2026)

> **论文标题**：*VisualJevBench: A Benchmark and Black-Box Attacks for Visual Typed Decision Models*  
> **作者**：Li Zeng, Yeqi Zeng, Hengkai Liang, Shiguo Wang, Meng Xie, Zeyu Ye, Jinheng Zhang, Xianlong Wang, Ziqi Zhou, Hangtao Zhang  
> **发表会议/期刊**：arXiv 2026 (2611.25435)  
> **所属脉络阶段**：偏置、一致性与安全鲁棒性 (Bias, Coherence & Adversarial Robustness)

## 🔗 前置知识
- [[决策偏置、一致性与对抗鲁棒性]] — 首个面向视觉类型化决策模型（Visual TDM）的系统安全基准与黑盒对抗攻击框架
- [[Visual Jev (2026)]] — 直接针对 Visual Jev 类视觉决策模型暴露四类视觉攻击面上的脆弱性
- [[PixelJev (2026)]] — 检验原生像素输入决策头在排版干扰、视觉证据伪造与几何变换下的稳健边界

## 📎 原论文与代码链接
- **原论文 PDF（本地）**：[2026_Zeng_VisualJevBench.pdf](file:///E:/work/Papers/2026_Zeng_VisualJevBench.pdf)
- **在线原文链接**：[VisualJevBench: A Benchmark and Black-Box Attacks for Visual Typed Decision Models](https://arxiv.org/abs/2611.25435)
- **官方项目主页 / 代码资源**：[https://arxiv.org/abs/2611.25435](https://arxiv.org/abs/2611.25435)

## 📖 论文核心内容简述
将类型化决策模型拓展至视觉输入后，攻击者可以同时操纵像素与概率反馈。**VisualJevBench** 构建了涵盖 8 个场景、800 张图像与 3,200 个问题的安全评测基准，覆盖排版操纵（typographic manipulation）、视觉证据欺骗、目标选择干扰与几何变换四大攻击面；论文进一步提出轻量级**自适应黑盒参数搜索（ABPS）**框架，仅利用视觉 Jev 返回的类型化概率反馈即可构造高迁移性的单图与通用对抗样本。对于把 Visual-Jev 引入 IQA 评分系统的研究，该工作提供了现成的对抗鲁棒性压力测试思路。
