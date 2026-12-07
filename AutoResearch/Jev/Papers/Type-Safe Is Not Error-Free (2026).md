---
type: paper
title: "Type-Safe Is Not Error-Free: Typed Decision Models Follow the Option Name, Not the Definition Bound to It"
year: 2026
venue: "arXiv 2026"
category: "偏置、一致性与安全鲁棒性 (Bias, Coherence & Adversarial Robustness)"
tags:
  - Jev
  - paper
  - Jev-Robustness
  - milestone
---

# Type-Safe Is Not Error-Free (2026)

> **论文标题**：*Type-Safe Is Not Error-Free: Typed Decision Models Follow the Option Name, Not the Definition Bound to It*  
> **作者**：Yu Sun (NUS), Junhao Xu (Fudan), Jiajia Shi (Fudan), Zijin Yang (USTC)  
> **发表会议/期刊**：arXiv 2026 (2609.26758)  
> **所属脉络阶段**：偏置、一致性与安全鲁棒性 (Bias, Coherence & Adversarial Robustness)

## 🔗 前置知识
- [[决策偏置、一致性与对抗鲁棒性]] — 首次通过语义压力测试揭示约束决策头的“选项字面名称偏置”根本缺陷
- [[System One 决策模型与类型化原语]] — 指出类型安全仅约束输出格式合法，不能保证决策头真正遵循绑定在选项上的准则（Rubric）
- [[Q-Align (2024)]] — 对 IQA 的直接警示：五档评级词（`bad/poor/fair/good/excellent`）的字面先验可能压过具体质量定义，需做词元替换与重定义消融

## 📎 原论文与代码链接
- **原论文 PDF（本地）**：[2026_Sun_Type-Safe-Is-Not-Error-Free.pdf](file:///E:/work/Papers/2026_Sun_Type-Safe-Is-Not-Error-Free.pdf)
- **在线原文链接**：[Type-Safe Is Not Error-Free: Typed Decision Models Follow the Option Name, Not the Definition Bound to It](https://arxiv.org/abs/2609.26758)
- **官方项目主页 / 代码资源**：[https://arxiv.org/abs/2609.26758](https://arxiv.org/abs/2609.26758)

## 📖 论文核心内容简述
类型安全（Type-Safe）常被误认为高可靠性的代名词。**Type-Safe Is Not Error-Free** 对 Jev 等约束决策模型展开语义压力测试，发现了一个关键漏洞：当选项的**字面名称（Option Name）**与提示词中绑定给该选项的**实际语义定义/准则（Rubric/Definition）**发生偏离或反转时，决策头往往顽固地跟随字面名称的预训练先验，而忽略具体准则定义。在设计 **Jev + IQA** 模型时，这一发现提示我们必须对质量等级词命名（如形容词 vs. 数字标号）与自定义画质准则遵循度进行严格消融检验。
