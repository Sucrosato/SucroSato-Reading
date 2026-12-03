---
type: concept
title: "主观质量评估与MOS"
tags:
  - IQA
  - concept
  - psychophysics
---

# 主观质量评估与MOS

## 🔗 前置知识
- [[IQA（图像质量评估）]] — 主观质量评估是客观 IQA 算法对齐的真值来源与心理物理学基石

## 💡 节点含义与核心定义
**主观质量评估（Subjective IQA）** 通过受控心理物理学实验收集人类观察者对图像的感知判断，汇集为 **平均主观意见分（MOS）** 或 **差分平均主观意见分（DMOS）**，并通过 **Thurstone 比较判断定律** 建立相对偏好的概率模型。

### 1. 主流心理物理学实验协议（ITU-R BT.500 / ITU-T P.910）
- **单刺激法（Single Stimulus / ACR）**：观察者每次仅观看一张图像并按离散等级（如 Bad/Poor/Fair/Good/Excellent，对应 1–5 分）打分，广泛用于真实失真数据集（如 KonIQ-10k、SPAQ）。
- **双刺激法（DSCQS / DSIS）**：同时或交替展示参考图与失真图，计算差分得分 DMOS，广泛用于全参考基准（如 LIVE）。
- **二选一强迫选择法（2AFC / Pairwise Comparison）**：每次让观察者在两张图像中选择质量更优者，显著降低个体尺度偏置与跨数据集量纲歧义（广泛用于 BAPPS、PieAPP、PIPAL、Pick-a-Pic）。

### 2. Thurstone Case V 模型与跨数据集标定
假设图像 $x$ 的真实感知质量服从正态分布 $\mathcal{N}(q(x), \sigma^2)$，则图像 $x$ 优于图像 $y$ 的概率为：
$$P(x \succ y) = \Phi\left(\frac{q(x) - q(y)}{\sqrt{2}\sigma}\right)$$
其中 $\Phi(\cdot)$ 为标准正态累积分布函数（或采用 Bradley-Terry Sigmoid 近似）。这一统计建模贯穿了从早期成对学习（PieAPP、UNIQUE、LIQE）到当代大模型相对比较与强化学习排序（Compare2Score、DeQA-Score、VisualQuality-R1）的演进主线。
