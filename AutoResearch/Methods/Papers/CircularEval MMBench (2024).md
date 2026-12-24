---
type: paper
title: "MMBench: Is Your Multi-modal Model an All-around Player?"
year: 2024
venue: "ECCV 2024"
category: "多模态评测协议与循环置换检验 (MLLM Evaluation & CircularEval)"
tags:
  - MMBench
  - CircularEval
  - Selection-Bias
  - M3
  - paper
---

# CircularEval MMBench (2024)

> **论文标题**：*MMBench: Is Your Multi-modal Model an All-around Player?*  
> **作者**：Yuan Liu, Haodong Duan, Yuanhan Zhang, Bo Li, Songyang Zhang, Wangbo Zhao, Yike Yuan, Jiaqi Wang, Conghui He, Ziwei Liu, Kai Chen, Dahua Lin  
> **发表会议/期刊**：Computer Vision – ECCV 2024, Springer LNCS, pp. 216–233  
> **标识符**：DOI: 10.1007/978-3-031-72658-3_13 · arXiv:2307.06281  
> **所属模块**：M3（System-1 决策与多模态选项顺序鲁棒性评测）

## 🔗 关联笔记
- [[PriDe Selection Bias (2024)]] — 从词元先验角度剖析与修复多选题选择偏置
- [[Selection Bias in Jev (2026)]] — 在 Jev 决策范式下沿用类似置换一致性协议检验残余偏置
- [[LVLM Selection Bias (2025)]] — 进一步对多模态大模型在难例干扰项下的位置/选项偏置做分层基准测试

## 📎 原论文与代码链接
- **在线原文**：[MMBench (arXiv)](https://arxiv.org/abs/2307.06281) · [Springer ECCV 2024](https://doi.org/10.1007/978-3-031-72658-3_13)
- **代码/主页**：[open-compass/MMBench](https://github.com/open-compass/MMBench) · [VLMEvalKit](https://github.com/open-compass/VLMEvalKit)

## 📖 核心方法与主要发现
- **双语全能力多模态基准**：构建覆盖 20 项细粒度视觉与推理能力的中英双语单选题基准（约 3,000 道题），规避开放式 VQA 字符串匹配的假阴性难题。
- **CircularEval 循环置换评测协议**：针对同一道 $N$ 选项题目，循环轮转 $N$ 种选项排列（使正确答案轮流出现在每个选项槽位），**仅当模型在全部 $N$ 次置换中均选对同一语义答案**才判为通过，从而系统剥离“蒙对/固定偏好 A 选项”带来的虚高分数。
- **VanillaEval vs CircularEval 巨大落差**：
  - 几乎所有主流 MLLM（含 GPT-4V、Qwen-VL-Max）在切换为 CircularEval 后准确率均出现约 **~10% 的显著下降**；
  - 弱模型彻底现形，如 OpenFlamingo v2 从 VanillaEval **36.7%** 暴跌至 CircularEval **2.6%**；
  - 有效拉大模型间真实区分度：LLaVA-7B 与 LLaVA-v1.5-13B 的差距在 VanillaEval 下仅 **2.1%**，而在 CircularEval 下清晰扩大到 **4.7%**。

## 🎯 对 Jev-IQA 的启示、可比口径与边界
- **可借鉴机制 / 证伪依据**：CircularEval 为 Jev-IQA 中的**成对比较（2AFC）正反序互换**及**五档评分正/倒序探针**提供了权威的评测方法论依据；只有通过排列一致性的模型才真正基于图像质量而非选项槽位记忆作答。
- **训练与评测口径**：CircularEval 的“全对才通过”在离散单选题中非常严格，直接放大了模型在边界模糊样本上的脆弱性；在连续 IQA 评估中，对应指标应同时报告正/倒序下的 `ΔSRCC`、`Mean |s_fwd - s_rev|` 以及概率分布的 KL/JS 对称性。
- **与 Jev-IQA（单图零生成）的差异与适配边界**：Jev-IQA 利用全输入双向注意力（或前缀双向注意力）+ 软期望读出（`output_tokens=0`），使多趟置换评测的计算开销远低于自由生成 + LLM Judge（MMBench 原流水线依赖 ChatGPT 解析自由文本输出），可低成本作为每次消融的标配鲁棒性探针。

## 📚 BibTeX
```bibtex
@inproceedings{liu2024mmbench,
  title     = {MMBench: Is Your Multi-modal Model an All-around Player?},
  author    = {Liu, Yuan and Duan, Haodong and Zhang, Yuanhan and Li, Bo and Zhang, Songyang and Zhao, Wangbo and Yuan, Yike and Wang, Jiaqi and He, Conghui and Liu, Ziwei and Chen, Kai and Lin, Dahua},
  booktitle = {Computer Vision -- ECCV 2024},
  pages     = {216--233},
  year      = {2024},
  publisher = {Springer},
  doi       = {10.1007/978-3-031-72658-3_13}
}
```
