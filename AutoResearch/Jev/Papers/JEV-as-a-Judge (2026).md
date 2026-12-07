---
type: paper
title: "JEV-as-a-Judge: Accept When Confident, Escalate When Unsure"
year: 2026
venue: "arXiv 2026"
category: "置信度路由与双系统级联 (Confidence Routing & Dual-System Cascade)"
tags:
  - Jev
  - paper
  - Jev-Routing
  - milestone
---

# JEV-as-a-Judge (2026)

> **论文标题**：*JEV-as-a-Judge: Accept When Confident, Escalate When Unsure*  
> **作者**：Yubo Li, Yidi Miao, Ramayya Krishnan, Rema Padman (Carnegie Mellon University)  
> **发表会议/期刊**：arXiv 2026 (2609.26550)  
> **所属脉络阶段**：置信度路由与双系统级联 (Confidence Routing & Dual-System Cascade)

## 🔗 前置知识
- [[概率校准与置信度路由（Calibration与Escalation）]] — 提出面向自动评测裁判的“高置信直接采纳、低置信升级路由”双系统决策范式
- [[System One 决策模型与类型化原语]] — 利用单次前向输出的校准概率分布替代高成本自回归 LLM-as-a-Judge
- [[Tool-IQA (2026)]] — 在 IQA 场景下可作为首层高速快评估网关，仅将不确定/难例样本升级路由至慢思考工具型模型
- [[IQA-T1 (2026)]] — 与底层视觉算子推理型 IQA 形成天然的 System 1 + System 2 级联协同架构

## 📎 原论文与代码链接
- **原论文 PDF（本地）**：[2026_Li_JEV-as-a-Judge.pdf](file:///E:/work/Papers/2026_Li_JEV-as-a-Judge.pdf)
- **在线原文链接**：[JEV-as-a-Judge: Accept When Confident, Escalate When Unsure](https://arxiv.org/abs/2609.26550)
- **官方项目主页 / 代码资源**：[https://arxiv.org/abs/2609.26550](https://arxiv.org/abs/2609.26550)

## 📖 论文核心内容简述
在自动化评测流水线中，直接用前沿生成式大模型做裁判（LLM-as-a-Judge）既昂贵又缓慢。**JEV-as-a-Judge** 充分利用 System One 模型输出的校准标签概率，构建了极简而高效的分层级联框架：**“有把握时直接采纳，犹豫不决时自动升级（Accept When Confident, Escalate When Unsure）”**——依据置信度阈值将绝大多数简单清晰样本交由低延迟 Jev 直接裁决，仅将少数模糊边界样本路由给昂贵的推理型大模型或人类专家，以极低边际成本逼近前沿模型评测精度。这一路由范式是构建“快慢双系统级联 IQA”的核心理论支点。
