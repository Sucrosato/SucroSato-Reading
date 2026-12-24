---
type: concept
title: "Jev-IQA 方法与论文索引"
aliases:
  - Jev-IQA 研究方法速查
  - D6 与 D6-V 论文对照
tags:
  - IQA
  - Jev
  - NR-IQA
  - ViT-IQA
  - calibration
  - literature-map
---

# Jev-IQA 方法与论文索引

关联 [[IQA（图像质量评估）]] · [[Jev（System One 决策模型）]] · [[Jev-IQA_Baseline_Plan]] · [[261218_AConclusion]]

这份索引按问题整理 Jev-IQA 讨论中出现的做法。**论文名链接到原文，双链打开库内笔记。** 各表的中间列写论文实际做了什么，右列写 Jev-IQA 可复用的部分和还缺的证据。括号中的年份沿用库内命名，有些采用预印本年份。已有论文实现过一个组件，不代表整套组合已被验证。

## 按实验找论文

| 现在想回答的问题 | 优先读 | 在本页继续查 |
|---|---|---|
| ViT 中间层还能提供什么？ | MANIQA、Re-IQA、TOPIQ | [[#一 多层视觉特征与融合]] |
| 均值和标准差怎么池化？门控怎么做？ | VSFA、Selective Kernel Networks | [[#一 多层视觉特征与融合]] |
| 应该保留原有五档软标签吗？ | NIMA、UNIQUE、Q-Align、DeQA-Score | [[#二 评分分布与排序监督]] |
| 怎样让模型知道自己会错多少？ | DEUP、ConfidNet、Learning Loss | [[#三 独立预测评分误差]] |
| 不像已知失真，是正常还是未知？ | NIQE、PatchCore、AnomalyCLIP、ViM | [[#四 正常图像与未知失真]] |
| 风险排序好就能输出可信概率吗？ | Guo 等、Ovadia 等、SelectiveNet | [[#五 概率校准与选择性评分]] |
| 如何用合成数据训练，又不虚构 MOS？ | RankIQA、CONTRIQUE、ARNIQA | [[#六 合成失真与多任务先例]] |
| 如何共享视觉前缀、控制微调遗忘？ | Visual Jev、LoRA、WiSE-FT、L2-SP | [[#七 共享推理和微调策略]] |

> [!important] 阅读时先看论文的预测目标
> **评分分布**描述人如何评价图片。**误差风险**描述某个固定评分器偏离记录 MOS 的可能性。**新颖度**描述图片与已知特征的距离。三者可以相关，但监督信号不同。例子是大家都给低分的严重模糊图，评分器仍可能打得很准。

## 一 多层视觉特征与融合

### D6-V 的直接参考

| 方法与论文 | 论文实现 | 在 Jev-IQA 中如何对照 |
|---|---|---|
| [MANIQA · Multi-dimension Attention Network for No-Reference Image Quality Assessment](https://arxiv.org/abs/2204.08958) · [[MANIQA (2022)]] | 拼接 ViT 四层特征，再用通道和空间注意力、局部分数与权重聚合预测画质。 | **V4 对 V5** 检查单层与四层。我们的全局池化省去了空间注意力，不能称为完整复现。 |
| [TReS · No-Reference Image Quality Assessment via Transformers, Relative Ranking, and Self-Consistency](https://arxiv.org/abs/2108.06858) · [[TReS (2022)]] | 聚合 CNN 多阶段特征，用 Transformer 建模关系，并加入相对排序与自一致性。 | 做几何变换前后预测一致性对照。注意 CNN 不同阶段的空间尺度与 ViT 相同网格的不同深度有区别。 |
| [Re-IQA · Unsupervised Learning for Image Quality Assessment in the Wild](https://arxiv.org/abs/2304.00451) · [[Re-IQA (2023)]] | 用两个编码器分别学习高层内容信息和低层画质特征，验证两者互补。 | **V6 对 V0、V6-last**。在单一 Qwen 内用 ViT 与语言隐藏态近似两类信息，需另做验证。 |
| [TOPIQ · A Top-down Approach from Semantics to Distortions for Image Quality Assessment](https://arxiv.org/abs/2308.03060) · [[TOPIQ (2023)]] | 高层语义引导低层特征，通过门控局部池化和跨尺度注意力聚焦重要区域。 | 解释为什么背景虚化和主体失焦应区别处理。若要验证局部注意力，需要保留空间位置或重新前向。 |
| [MUSIQ · Multi-scale Image Quality Transformer](https://arxiv.org/abs/2108.05997) · [[MUSIQ (2021)]] | 使用原始分辨率和多尺度输入，并编码尺度与空间位置。 | 作为改变分辨率的独立对照。固定图像尺寸读四层属于多深度实验，不能把收益归因于多分辨率。 |
| [CONTRIQUE · Image Quality Assessment using Contrastive Learning](https://arxiv.org/abs/2110.13266) · [[CONTRIQUE (2022)]] | 以失真相关的对比学习训练编码器，评测时冻结特征，用线性回归读出质量。 | 支持先缓存再做线性探针。无需一开始就重新训练 Qwen，线性头与 MLP 分开报告。 |

### 可迁移的具体机制

| 方法与论文 | 论文实现 | 迁移边界 |
|---|---|---|
| [VSFA · Quality Assessment of In-the-Wild Videos](https://arxiv.org/abs/1908.00375) | 视频质量评估中，在帧级 CNN 特征上拼接全局空间均值与标准差，随后建模时间信息。 | D6-V 仅借用空间统计。每张图片、每层、每通道分别跨 patch 计算，比较均值与均值加标准差。 |
| [Selective Kernel Networks](https://arxiv.org/abs/1903.06586) | 用输入相关的 softmax 注意力在不同感受野的卷积分支之间选择。 | **V7** 将分支替换成 ViT 层。用等权、全局可学习权重、逐图门控三组对照。 |
| [Shallow-Deep Networks · Understanding and Mitigating Network Overthinking](https://arxiv.org/abs/1810.07052) | 添加内部分类器，用中间与最终预测之间的分歧度量可能的误分类。 | **V8** 将类别分布差异改成四个独立质量头的期望分数标准差。用同层多种子分歧控制训练噪声。 |
| [Deep Ensembles](https://arxiv.org/abs/1612.01474) | 独立训练多个预测模型，利用集成分布估计预测不确定性。 | 同一冻结底座上的多个小头共享表征，相关性更强。作为分歧参照时需说明实际独立训练的范围。 |
| [DeepStack](https://arxiv.org/abs/2406.04334) 与 [Qwen3-VL Technical Report，第 2.2 节、表 12](https://arxiv.org/abs/2511.21631) | 原始工作把多尺度视觉 token 注入语言模型的不同层。Qwen3-VL 进一步提取 ViT 中间层视觉 token 并分层注入。 | 是后续结构改动的先例。本地 Qwen3.5-4B 配置的 `deepstack_visual_indexes` 为空。V5/V6 的外部拼接与 Merger 前残差融合均有别于原论文的注入位置。 |

**复现时最容易混淆的三种比较**

- V5 比 V4 好，支持中间层对视觉读出有增益。还需比较开发集选出的最佳单层。
- V6 比 V6-last 好，支持语言隐藏态和视觉末层之外仍有增量信息。V6 超过原生 A0 才支持提升当前评分精度。
- V8 能识别 A0 的错误，支持分歧用于风险排序。要输出「犯错概率」，还需在独立标签上做概率校准。

## 二 评分分布与排序监督

| 方法与论文 | 论文实现 | 对应实验与限制 |
|---|---|---|
| [NIMA · Neural Image Assessment](https://arxiv.org/abs/1709.05424) · [[NIMA (2018)]] | 学习人类评分直方图，利用基于累计分布的 Earth Mover’s Distance 衡量有序等级偏差。 | D3 的 CDF 距离有直接先例。写报告要注明幂次、是否开根和归一化。由 MOS 和标准差生成的软标签是近似分布。 |
| [UNIQUE · Uncertainty-Aware Blind Image Quality Assessment in the Laboratory and Wild](https://arxiv.org/abs/2005.13983) · [[UNIQUE (2021)]] | 用 Thurstone 模型把质量与不确定度转换为成对偏好概率，通过 fidelity loss 等约束学习多库排序。 | D3 的方差感知排序。这里的不确定度服务于图像对偏好建模，不能直接解释为单图评分器的大误差概率。 |
| [Q-Align · Teaching LMMs for Visual Scoring via Discrete Text-Defined Levels](https://arxiv.org/abs/2312.17090) · [[Q-Align (2024)]] | 将评分转成离散文本等级监督，推理时归一化候选等级概率并计算期望分数。 | Jev-IQA 单步五档读出的直接基线。比较时固定底座、像素预算、训练集和选轮规则。 |
| [DeQA-Score · Teaching Large Language Models to Regress Accurate Image Quality Scores using Score Distribution](https://arxiv.org/abs/2501.11561) · [[DeQA-Score (2025)]] | 将评分分布离散为软标签，加入同库成对的 fidelity 约束，论文图 5 展示由分布计算偏好概率。 | 最接近现有软分布监督。D6 保留此类评分能力，另行拟合评分器自己的样本外误差。 |
| [Norm-in-Norm Loss with Faster Convergence and Better Performance for Image Quality Assessment](https://arxiv.org/abs/2008.03889) | 对预测和真实评分向量分别归一化后度量差异，给出与线性相关性的关系。 | 供 D3 的 PLCC 相关目标参考。提升相关性仍可能留下绝对分数偏差，需同时给原始 MAE。 |

**统一记号**　五档概率 p 按差到好排列，`s = Σ k·pₖ`，k 取 1 至 5。评分方差为 `Σ pₖ(k−s)²`。给定同尺度记录 MOS 为 y，绝对误差为 `e = |s−y|`。只有最后一个量使用了这次预测与真实标签的差。

## 三 独立预测评分误差

| 方法与论文 | 论文实际预测什么 | 对 D6 的启发 |
|---|---|---|
| [DEUP · Direct Epistemic Uncertainty Prediction](https://arxiv.org/abs/2102.08501) | 用误差预测器估计条件泛化误差，并在能估计不可约噪声时研究超额风险。 | **D6-1 / D6-7 首读**。冻结 A0 后，用未参与底座训练的样本拟合误差。仅观测 MOS 残差时，报告总预测误差风险，避免声称分离出了纯认知不确定性。 |
| [Learning Loss for Active Learning](https://arxiv.org/abs/1905.03677) | 从主网络中间特征学习预测训练损失的相对大小，用于主动学习选样。 | 支持多层特征接辅助误差头。排序监督适合筛图，数值本身没有概率语义。 |
| [ConfidNet · Addressing Failure Prediction by Learning Model Confidence](https://arxiv.org/abs/1910.04851) 与 [扩展论文](https://arxiv.org/abs/2012.06508) | 训练辅助网络估计真实类别概率 TCP，以识别主分类器可能的失败。 | 支持直接学习置信度。IQA 连续标签没有唯一正确类别，可定义 `e > 0.5` 为失败事件，再学习其概率。 |
| [Language Models (Mostly) Know What They Know](https://arxiv.org/abs/2207.05221) | 研究语言模型对给定回答正确性的自我评估，包括 P(True) 和 P(IK)。 | 给未来可靠度 token 提供行为层面的参照。原文的回答正确性评估不能直接证明新增一个 token 即可得到可靠的 IQA 误差概率。 |
| [Visual Prompt Tuning](https://arxiv.org/abs/2203.12119) | 冻结视觉 Transformer，把少量可学习提示嵌入输入或多层内部。 | 可借鉴参数高效的内部提示设计。放在缓存外的原型仅用于距离计算，放入 Transformer 的可训练提示则会影响前向和反传。 |

**两种折外预测要分清。** [Stacked Generalization](https://www.sciencedirect.com/science/article/pii/S0893608005800231) 给出了用交叉划分的预测训练下一层模型的先例。D6 当前只在 1,017 张开发图上为风险头生成折外预测，用于拟合概率映射。若要给 7,046 张底座训练图生成底座本身的样本外误差，则需要另训多折评分器。前者成本低，不能替代后者。A0 曾用开发集选轮，最终结论依靠独立测试库。

## 四 正常图像与未知失真

| 方法与论文 | 论文实现 | Jev-IQA 的对应位置 |
|---|---|---|
| [NIQE · Making a Completely Blind Image Quality Analyzer](https://live.ece.utexas.edu/publications/2013/mittal2013.pdf) · [[NIQE (2013)]] | 从高质量自然图像学习自然场景统计模型，用测试图与自然图像统计分布的距离衡量质量。 | D6-3/4 正常参考的 IQA 先例。KonIQ 高分图仅是正常代理，天然风格变化也会引起偏离。 |
| [Prototypical Networks for Few-shot Learning](https://arxiv.org/abs/1703.05175) 与 [SoftTriple Loss](https://arxiv.org/abs/1909.05235) | 前者按支持样本均值构造类别原型，后者为每类引入多个可学习中心。 | D6-2 的已知失真原型和 D6-4 的多个正常中心。比较类均值、聚类中心、可学习中心，避免把三种实现混称为同一种方法。 |
| [AnomalyCLIP · Object-agnostic Prompt Learning](https://arxiv.org/abs/2310.18961) | 学习弱化具体物体语义的正常和异常文本提示，用于零样本异常检测及定位。 | 支持同时建模正常与异常证据。语义提示与外部特征原型采用不同的监督和匹配方式。 |
| [PaDiM](https://arxiv.org/abs/2011.08785) 与 [PatchCore](https://arxiv.org/abs/2106.08265) | PaDiM 按空间位置建模多层正常特征的高斯分布。PatchCore 使用代表性正常 patch 记忆库和近邻距离。 | D6-4 可先试图级的协方差距离和近邻距离。原论文的空间检测需要 patch 特征，现有均值与标准差缓存无法恢复。 |
| [Mahalanobis OOD · A Simple Unified Framework](https://arxiv.org/abs/1807.03888) | 在多个网络层拟合类别条件特征分布，用马氏距离构造分布外检测分数。 | D6-V 可加入欧氏、余弦和带正则的马氏距离对照。样本少于特征维度时先降维或收缩协方差。 |
| [ViM · Out-Of-Distribution with Virtual-logit Matching](https://arxiv.org/abs/2203.10807) | 利用特征偏离主子空间的残差范数构造虚拟类别 logit，并和现有类别 logits 联合计算 OOD 分数。 | D6-6 借用子空间外残差。以同源配对差学习失真方向、先估计正常特征再分解残差，是项目改法。 |

**解释 D6-2 至 D6-7 的判断顺序**

1. 已知失真相似度低时先查正常距离。距正常库近，暂记为无明显额外退化。距正常库远且已知方向解释不足，才记为疑似未知。
2. 轮流留出一种失真，同时隔离原图 ID，分别测未知对正常、未知对已知的 AUROC 和正常误报率。正常图像、轻微退化和跨内容风格是重要反例。
3. 最后固定 A0，用真实 e 检查残差加到隐藏特征后能否提高可靠度。未知失真可能被准确打分，熟悉的失真也可能被错误估计强度。

## 五 概率校准与选择性评分

| 问题与论文 | 已验证的做法 | 本项目的使用方式 |
|---|---|---|
| 后验概率映射 · [Predicting Good Probabilities With Supervised Learning](https://icml.cc/Conferences/2005/proceedings/papers/079_GoodProbabilities_NiculescuMizilCaruana.pdf) | 比较 sigmoid 标定与保序回归等校准方式。 | 用开发集折外误差分数和二元事件拟合一维 logistic 映射。先看正例数量，再决定是否用更灵活的保序回归。 |
| 温度缩放 · [On Calibration of Modern Neural Networks](https://arxiv.org/abs/1706.04599) | 在留出集上用一个标量温度调整分类 logits，结合可靠性图和 ECE 评估置信度。 | 五档 logits 的温度缩放影响等级分布。大误差事件有单独的标签和校准器，不能拿前者的 ECE 代替后者。 |
| 概率质量 · [Brier，Verification of Forecasts Expressed in Terms of Probability](https://journals.ametsoc.org/doi/10.1175/1520-0493%281950%29078%3C0001%3AVOFEIT%3E2.0.CO%3B2) | 用预测概率与事件结果之间的平方误差评价概率预报。 | 使用二元约定 `mean((risk − b)²)`，与恒定源域事件率对照。Brier 同时受区分能力和校准影响。 |
| 分布迁移 · [Can You Trust Your Model’s Uncertainty?](https://arxiv.org/abs/1906.02530) | 系统比较多种不确定性方法在数据分布变化下的表现。 | 报告每个库的事件率、可靠性图、Brier 和 ECE。单库校准好不保证换库仍可信。 |
| 拒答与复核 · [Selective Classification for Deep Neural Networks](https://arxiv.org/abs/1705.08500)、[SelectiveNet](https://arxiv.org/abs/1901.09192) | 前者按置信度选择接受样本，后者联合学习预测和选择机制。 | D4/D6 首先做后处理筛图。保留最低风险的 90% 时，统计其 MAE，并与随机复核 10% 比较。 |
| 选择性评估 · [Overcoming Common Flaws in the Evaluation of Selective Classification Systems](https://arxiv.org/abs/2407.01032) | 讨论风险–覆盖率评估的缺陷，提出广义风险下的替代指标。 | 沿用 AURC 时明确风险是保留集的平均绝对误差，同时列固定覆盖率结果。广义风险曲线与普通 AURC 不能直接混报。 |
| 预测区间 · [Conformal No-Reference Image Quality Assessment With Entropy-Adaptive Prediction Intervals](https://signalprocessingsociety.org/index.php/publications-resources/ieee-signal-processing-letters/2026/10/conformal-no-reference-image-quality-assessment-entropy-adaptive-prediction-intervals) | Han 与 Kim 用空间熵统计调整区间宽度，再用校准样本决定分位数。对可交换样本给出边际覆盖保证。 | 这是与 D6 相邻的 IQA 直接工作。可在固定分数外给 MOS 区间。90% 边际覆盖不代表每张图有 90% 条件覆盖，也不自动适用于任意跨库偏移。 |
| 测试时增强 · [Aleatoric uncertainty estimation with test-time augmentation](https://arxiv.org/abs/1807.07356) | 在医学分割中对变换后输入进行多次预测，用预测差异估计不确定性。 | D4 用多视角分歧评估风险。IQA 中缩放、裁切、压缩都可能改变真实质量，应先验证变换是否保留评价目标。 |
| 置信度级联 · [Accuracy and Robustness of Model Cascades Under Data Perturbations](https://arxiv.org/abs/2608.17711) | 研究置信度路由的多模型级联在输入扰动下的性能与开销。 | D4 将高风险样本交给备用模型。需同时比较同一复核比例的随机路由、始终用备用模型和实际推理成本。 |

**报告怎么读**　Error AUROC 衡量大误差能否排在前面，Brier 和可靠性图检查概率水平，AURC 和固定覆盖率 MAE 衡量复核价值。正例稀少时附上正例数、AUPRC 和常数概率基线。评分的 PLCC、预测分布的方差与上述三个问题分别报告。

## 六 合成失真与多任务先例

| 方法与论文 | 论文实现 | 适用边界 |
|---|---|---|
| [RankIQA · Learning from Rankings for No-reference Image Quality Assessment](https://arxiv.org/abs/1707.08347) · [[RankIQA (2017)]] | 用自动合成的有序退化图对预训练排序网络，再迁移到 IQA。 | D5 的同源同类强度排序有直接先例。物理等级只提供弱顺序，不能直接复制原图 MOS 或跨类对齐强度。 |
| [CONTRIQUE](https://arxiv.org/abs/2110.13266) 和 [ARNIQA · Learning Distortion Manifold for Image Quality Assessment](https://arxiv.org/abs/2310.14918) · [[ARNIQA (2024)]] | 前者利用类型和程度构造辅助对比任务，后者组合连续退化序列学习失真表征。 | D6 可先比较原图与同源合成图，再引入组合失真。要验证未知类别，训练时必须排除被留出的整类变换。 |
| [LIQE · Blind Image Quality Assessment via Vision-Language Correspondence](https://arxiv.org/abs/2303.14968) · [[LIQE (2023)]] | 通过图文匹配联合学习场景、失真类型和质量，显式利用辅助任务。 | D5 多任务的直接对照。它采用联合语义描述，与 Qwen 的多个因果读出位置有结构差异。 |
| [Q-Insight · Understanding Image Quality via Visual Reinforcement Learning](https://arxiv.org/abs/2503.22679) · [[Q-Insight (2025)]] | 在 GRPO 框架下联合优化质量分数回归与退化感知。 | 可对比任务设计、奖励和泛化表现。推理长度、监督量与单步读出成本应分别记录。 |
| [Q-Instruct](https://arxiv.org/abs/2311.06783) · [[Q-Instruct (2024)]]，以及 [DepictQA](https://arxiv.org/abs/2312.08962) · [[DepictQA (2024)]] | 前者构建低层视觉指令数据并开展指令微调，后者面向描述性、比较式画质分析。 | 用于查阅失真词表、诊断和问答训练。不能将描述能力直接等同于 MOS 回归或可靠度校准能力。 |
| [Q-Bench](https://arxiv.org/abs/2309.14181) · [[Q-Bench (2024)]] 和 [Q-Bench+](https://arxiv.org/abs/2402.07116) | 低层视觉能力评测，扩展版从单图扩展到图像对。 | 属于评测基准。低层感知选择题可测闭集辨识，MOS 误差概率仍需逐图评分和真实标签。 |

关联 [[IQA基准数据集体系]]、[[KonIQ-10k (2020)]]。比较真实失真、受控合成和生成图时分别给结果。只用 KonIQ 合成训练可以保持目标库图像未参与训练，但训练中见过某类退化，就不能把该类同时称作未知失真。

## 七 共享推理和微调策略

| 方法与论文 | 已有机制 | Jev-IQA 对应做法 |
|---|---|---|
| [Visual Jev · Accurate and Efficient Decisions from Shared Visual Context](https://arxiv.org/abs/2609.25845) · [[Visual Jev (2026)]] | 利用原生 LM head 读取候选概率，答案监督微调，在共享视觉前缀上独立计算问题分支。 | D5 共享视觉上下文的参考。拼在同一因果序列时，后面位置可见前面位置，不能称为相互独立。缓存复用收益要测端到端时间。 |
| [LoRA · Low-Rank Adaptation of Large Language Models](https://arxiv.org/abs/2106.09685) | 冻结预训练权重，训练低秩增量矩阵。 | D2/D3/D5 的参数高效适配基础。D6 第二阶段另测加入误差监督的 LoRA，冻结权重仍需计算必要的梯度。 |
| [WiSE-FT · Robust Fine-Tuning of Zero-Shot Models](https://arxiv.org/abs/2109.01903) | 插值预训练权重与微调权重，研究分布迁移下的稳健性。 | D1 的权重插值。LoRA 对照应说明缩放的是合并增量，避免同时缩放两个因子导致系数平方。 |
| [L2-SP · Explicit Inductive Bias for Transfer Learning with Convolutional Networks](https://arxiv.org/abs/1802.01483) | 正则化微调参数到预训练起点的距离。 | D1/D3 的参数锚定。报告受约束的参数名，尤其区分真实初值、零向量和已合并权重。 |
| [Learning without Forgetting](https://arxiv.org/abs/1606.09282) 和 [Distilling the Knowledge in a Neural Network](https://arxiv.org/abs/1503.02531) | 用旧模型的软输出为新模型提供约束，减轻旧行为丢失或转移教师知识。 | Anchor-KL 对齐冻结底座与当前模型的候选分布。它与对齐人类五档软标签有不同的目标来源。 |
| [Large Language Models Are Not Robust Multiple Choice Selectors](https://arxiv.org/abs/2309.03882) | 研究选项 ID 偏好，PriDe 通过置换内容估计先验并在推理时校正。 | 支持做顺序偏置诊断。D1 的训练期正反序增强是另一种干预，翻转选项时必须同步翻转监督和读出权重。 |

## 八 哪些结论必须留给 Jev-IQA 实验

| 讨论中的组合 | 已有依据 | 仍需验证的主张 |
|---|---|---|
| 四层 ViT 均值与标准差加 LLM 隐藏态 | MANIQA、VSFA、Re-IQA | 6、12、18、24 层是否合适，是否胜过 L24 加 z 和原生 A0 |
| 正常原型加失真方向加子空间残差 | NIQE、SoftTriple、PatchCore、ViM | 能否区分无明显退化与新型退化，是否还能预测 A0 的真实误差 |
| 软分布评分加独立可靠度头 | DeQA-Score、DEUP、ConfidNet | 在 1–5 分上以 0.5 为大误差阈值能否跨库校准。该阈值是项目设定 |
| 多层分歧驱动复核 | Shallow-Deep Networks、选择性预测 | 是否优于原始评分方差和仅用 z 的误差头，能否减少相同复核预算下的剩余误差 |
| Merger 前零初始化残差门控 | DeepStack、Qwen3-VL 提供多处融合先例 | 具体注入点、训练稳定性、精度和推理开销仍待评估。只存池化结果无法验证逐 patch 融合 |

**建议阅读顺序**　做 D6-V 先读 MANIQA、Re-IQA、Shallow-Deep Networks 和 Qwen3-VL 第 2.2 节。做可靠度先读 DEUP、ConfidNet 和 DeQA-Score，再读校准与跨库评估。做未知失真先读 NIQE、PatchCore 和 ViM，始终把异常检测与实际评分误差分开验证。
