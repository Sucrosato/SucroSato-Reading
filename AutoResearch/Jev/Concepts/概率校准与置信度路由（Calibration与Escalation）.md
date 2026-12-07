---
type: concept
title: "概率校准与置信度路由（Calibration与Escalation）"
tags:
  - Jev
  - concept
  - Jev-Routing
---

# 概率校准与置信度路由（Calibration与Escalation）

## 🔗 前置知识
- [[System One 决策模型与类型化原语]] — 单次前向输出的概率分布是置信度路由的数学前提
- [[视觉强化学习与推理（RLVR与GRPO）]] — 结合校准奖励强化学习（RLCD）与慢思考 System-2 推理形成双系统协作

## 💡 节点含义与核心定义
类 Jev 模型的核心竞争力不仅是准确率，更在于**概率校准（Probability Calibration）**——即模型预测置信度与真实正确率高度一致（通常以 ECE、NLL、Brier Score 与错误区分度 AUROC 衡量）。

### 双系统级联路由机制（Accept When Confident, Escalate When Unsure）
1. **置信度校准**：通过温度缩放（Temperature Scaling）、标量校准或校准导向强化学习（RLCD），消除神经网络常见的过自信（Overconfidence）现象。
2. **动态升级路由（Escalation）**：当 System-1 模型对样本给出高置信度分布（低熵、大概率边界）时直接采纳结果；当分布高熵或落入不确定区间时，自动将样本升级路由给更昂贵的 System-2 推理模型或人工复核（[[JEV-as-a-Judge (2026)]]）。
3. **在 IQA 中的落地价值**：将高速视觉 Jev 作为首层打分与筛查网关，仅对疑难样本或细微失真边界图像触发 [[Tool-IQA (2026)]]、[[IQA-T1 (2026)]] 等工具增强型慢思考诊断，大幅优化精度–延迟帕累托前沿。
