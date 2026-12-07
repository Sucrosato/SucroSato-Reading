---
type: paper
title: "Q-Align: Teaching LMMs for Visual Scoring via Discrete Text-Defined Levels"
year: 2024
venue: "ICML 2024"
category: "多模态大模型评估 (MLLM-based IQA)"
tags:
  - IQA
  - paper
  - MLLM-IQA
  - NR-IQA
  - IAA
  - milestone
---

# Q-Align (2024)

> **论文标题**：*Q-Align: Teaching LMMs for Visual Scoring via Discrete Text-Defined Levels*  
> **作者**：Haoning Wu, Zicheng Zhang, Weixia Zhang, Chaofeng Chen, Liang Liao, Chunyi Li, Yixuan Gao, Annan Wang, Erli Zhang, Wenxiu Sun, Qiong Yan, Xiongkuo Min, Guangtao Zhai, Weisi Lin  
> **发表会议/期刊**：ICML 2024  
> **所属脉络阶段**：多模态大模型评估 (MLLM-based IQA)

## 🔗 前置知识
- [[多模态大语言模型（MLLM）]] — 首个在量化评分精度上全面击败专用视觉回归网络的里程碑多模态大模型
- [[主观质量评估与MOS]] — 严格模拟 ITU 人类主观实验规程：人类先按五档离散文本形容词打分，再统计加权平均
- [[NIMA (2018)]] — 在推理端对五个等级词（excellent/good/fair/poor/bad）的输出概率计算数学期望还原高精度连续分
- [[Q-Bench (2024)]] — 从零样本双词元 Logits 技巧演进为完整的五等级文本指令监督与大一统视觉评分器（OneAlign）
- [[图像美学质量评估（IAA）]] — 首次在单一多模态基础模型权重内大一统图像画质（IQA）、图像美学（IAA）与视频质量（VQA）

## 📎 原论文与代码链接
- **原论文 PDF（本地）**：[2024_Wu_Q-Align.pdf](file:///E:/work/Papers/2024_Wu_Q-Align.pdf)
- **在线原文链接**：[Q-Align: Teaching LMMs for Visual Scoring via Discrete Text-Defined Levels](https://arxiv.org/abs/2312.17090)
- **GitHub 代码仓库**：[https://github.com/Q-Future/Q-Align](https://github.com/Q-Future/Q-Align)

## 📖 论文核心内容简述
直接微调 LLM 输出 `'3.74'` 这样的数字文本在自回归交叉熵下完全丧失数值大小关系。**Q-Align** 回归人类主观打分本质：训练时将连续 MOS 等距映射为 ITU 标准的五档文本等级词（`excellent=5, good=4, fair=3, poor=2, bad=1`）进行标准语言建模训练；推理时提取模型在这 5 个等级词上的闭式 Softmax 概率 $p_i$，计算连续期望得分 $\hat{S} = \sum_{i=1}^5 i \cdot p_i$。这一精妙桥梁使单个 **OneAlign** 模型同时横扫 NR-IQA、IAA 与 VQA 十余个权威榜单！
