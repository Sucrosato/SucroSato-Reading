---
type: paper
title: "AgenticIQA: An Agentic Framework for Adaptive and Interpretable Image Quality Assessment"
year: 2026
venue: "ICLR 2026"
category: "视觉强化学习与智能体前沿 (Visual RL & Agentic IQA)"
tags:
  - IQA
  - paper
  - MLLM-IQA
  - RL-Agentic-IQA
---

# AgenticIQA (2026)

> **论文标题**：*AgenticIQA: An Agentic Framework for Adaptive and Interpretable Image Quality Assessment*  
> **作者**：Hanwei Zhu, Yu Tian, Keyan Ding, Baoliang Chen, Bolin Chen, Shiqi Wang, Weisi Lin  
> **发表会议/期刊**：ICLR 2026  
> **所属脉络阶段**：视觉强化学习与智能体前沿 (Visual RL & Agentic IQA)

## 🔗 前置知识
- [[视觉强化学习与推理（RLVR与GRPO）]] — 从单体模型静态前向推理迈向动态任务拆解与专家工具路由的多智能体协作框架
- [[多模态大语言模型（MLLM）]] — 构建由规划器（Planner）、执行器（Executor）、汇总器（Summarizer）与打分器组成的智能体闭环
- [[Compare2Score (2024)]] — 根据用户查询意图与输入图像特性自适应调度最匹配的失真检测与专用评估工具

## 📎 原论文与代码链接
- **原论文 PDF（本地）**：[2026_Zhu_AgenticIQA.pdf](file:///E:/work/Papers/2026_Zhu_AgenticIQA.pdf)
- **在线原文链接**：[AgenticIQA: An Agentic Framework for Adaptive and Interpretable Image Quality Assessment](https://arxiv.org/abs/2509.26006)
- **官方项目主页 / 代码资源**：[https://agenticiqa.github.io/](https://agenticiqa.github.io/)

## 📖 论文核心内容简述
面对开放世界中千差万别的失真组合与多样化的用户询问（单图评分、成对甄别、特定伪影核查），单一固定模型难以兼顾所有专长。**AgenticIQA** 将 IQA 重构为以查询与图像为中心的动态多智能体工作流：**Planner** 解析指令定制检测计划，**Executor** 按需调用底层专用失真分析工具箱收集局部与全局证据，**Summarizer** 综合多源证据输出高可解释诊断报告与精准质量评分，配套提出评测智能体规划与执行能力的 AgenticIQA-Eval 基准。
