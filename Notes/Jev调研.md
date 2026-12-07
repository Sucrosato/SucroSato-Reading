**Vision 端几乎被自回归多模态大模型（VLM）垄断**，核心底座高度集中在 `Qwen3.8-27B`、`Qwen3.5-0.8B/2B/4B/9B/27B/35B-A3B`、`Qwen3.6-35B-A3B`、`Gemma 4 12B/26B-A4B/31B` 与 `LiquidAI LFM3-VL-2B`


---
Analyzed IQA_Recent_Developments_Survey.md:L1-80
Ran fetch key Vision JEV model READMEs
Analyzed output.txt:L327-430

如果你准备用 **Jev-like（System One 单次前向结构化决策）** 范式做 IQA，这其实非常契合当前 IQA 从“黑盒标量回归”走向 **Q-Align / DeQA-Score（离散等级分布与期望分数）、Compare2Score（成对比较）、VGIQA（失真区域定位）以及生成模型高吞吐 Reward Model** 的趋势——甚至直接回应了近期 *Of Chains and Gains* 对“中小模型是否真需要缓慢 CoT”的反思。

结合 Decision Index Vision 榜各模型的真实架构细节（及其开源代码），最值得重点参考的是以下 **5 类标杆模型**（按参考优先级排序）：

---

### 一、最值得直接借鉴的 5 个（组）Vision JEV 模型

|  优先级  | 模型 / 系列                                                                                                                                                                                                                     | 关键指标 (Full / Photos / ECE / 耗时)                                                                | 最值得 IQA 借鉴的核心设计                                                                                                                                                                                                                                                                                                                                                                           |
| :---: | :-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | :--------------------------------------------------------------------------------------------- | :---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **1** | **[Valen-Decision 1.5 系列](https://huggingface.co/Valen-Team/Valen-Decision-1.5-27B)**<br>*(0.8B / 2B / 4B / 9B / 27B)*                                                                                                      | 27B: `73.3` / `58.4` / **`1.3`** / `304 ms`<br>4B/9B/2B 全尺寸覆盖                                  | **与现代 IQA 最同构的架构**：原生支持 `predicate`（是否失真）、`choice`（失真分类/AB 对比）、`score`（2–10 级分布打分），且 **1.5 版新增了 `block-bidirectional attention` + `bbox grounding head`**——**单次前向就能同时出质量分布分数 + 局部伪影/失真定位框**（直接对应 VGIQA 方向），且开源了训练框架 [`Valen-Team/Valen`](https://github.com/Valen-Team/Valen)。                                                                                                            |
| **2** | **[SingVL S1 4B (v2)](https://huggingface.co/inclusionAI/SingVL_S1_4B)**<br>*(Qwen3.5-4B 底座)*                                                                                                                               | **`71.2`** / **`67.8`** / `2.8` / **`175 ms`**                                                 | **自然图像感知 + 有序 `Score` 期望回归的性价比天花板**：在 `Real-world photos` 上拿了 `67.8`（超全榜所有 26B 以下模型，甚至高于 #1 Piccolo 的 `66.2`）；原生 `Score` 接口输出 2–10 级有序概率分布并计算期望分 $\sum i\cdot p_i$（本质就是通用版 Q-Align/DeQA-Score）；支持最多 4 图输入，天然适配 **FR-IQA（参考+失真图）** 与 **Pairwise 比较**，适合做低延迟 IQA 基座或 AIGC Reward Model。                                                                                                     |
| **3** | **[Perplexity Decider v1.2 / v1.3](https://huggingface.co/perplexity-ai/pplx-decider-v1.2)**<br>*(Qwen3.8-27B 底座)*                                                                                                          | v1.2: `71.7` / `59.5` / **`1.1`** / `395 ms`<br>v1.3: `72.8` / `59.6` / **`1.3`** / `391 ms`   | **一图多维度联合打分（Joint Request）范本**：v1.2 把单问改为**整组问题拼在同一序列中，每个问题末尾放专属 marker token 独立读出**。对 IQA 极具启发——一次视觉编码 + 一次前向即可**并行吐出 MOS 总分 + 清晰度/噪点/曝光/美学/AIGC 伪影等多个子维度的校准概率分布**，且各维度间可互相参考，成本几乎等于单问。                                                                                                                                                                                                  |
| **4** | **[WeMM-Decision](https://huggingface.co/Rover00/WeMM-Decision)** & **[peshashaga](https://huggingface.co/plantwaterer/peshashaga) / [peshigigunu](https://huggingface.co/plantwaterer/peshigigunu)**<br>*(Qwen3.8-27B 底座)* | WeMM: **`76.0`** / `67.5` / `3.1` / `341 ms`<br>peshashaga: `74.8` / `59.1` / `3.1` / `410 ms` | **最硬核、最透明的工程与注意力改造教科书**：<br>1. **混合双向注意力**：在 Qwen 的全注意力层去掉因果掩码（仅保留 Gated DeltaNet 循环层为因果），让**图像 token 能看到后面的评分任务/失真选项**；<br>2. **Sandwich Prompt 布局**（`peshashaga`）：把问题与选项放在图片前后各一次，缓解视觉编码阶段不知道该盯哪类失真的问题；<br>3. **独立 FP32 读出头 + LoRA Soup（多 LoRA 加权平均）**：`plantwaterer` 完整开源了训练、读出头拟合、蒸馏与合并脚本（[`plantwaterability/decision-repro`](https://github.com/plantwaterability/decision-repro)）。 |
| **5** | **[Xor 1.2 (35B-A3B)](https://huggingface.co/juspay/xor)** & **[JDI-Decision-V1](https://huggingface.co/stupid-zwl/JDI-Decision-V1)**                                                                                       | Xor: `64.2` / `55.9` / **`1.0`** / `242 ms`<br>JDI: `75.0` / `62.7` / **`1.5`** / `415 ms`     | **概率校准（ECE）与稀疏 MoE 参考**：DeQA-Score / 分布化 IQA 最怕模型过度自信（softmax 塌缩成 one-hot 导致连续期望分退化、方差丢失）。`Xor 1.2`（`Qwen3.6-35B-A3B` MoE LoRA）做到全榜最低 `ECE 1.0`，`JDI-Decision-V1` 在 75 分高位保持 `ECE 1.5`，适合参考其校准与 MoE 部署思路。                                                                                                                                                                                 |

---

### 二、把 Jev-like 迁移到 IQA 的 4 个关键改造思路（以及避坑点）

榜单上的模型是为通用视觉决策设计的，直接做 IQA 必须针对**低层视觉失真**做以下适配：

1. **把“外挂 PaddleOCR”改造成“外挂轻量物理统计/局部取证证据”**
   - 榜单 Top 6 里 5 个靠内置 `PaddleOCR` 提分（把 OCR 文本塞进 `State:`），这对自然图 IQA 基本无用（除非你做文档/图表 IQA）。
   - 但这个 **“轻量前置提取器 → 注入 `State:` → VLM 单步综合决策”** 的架构非常契合 `IQA-T1` / `Tool-IQA` 的思想：可以把 OCR 换成毫秒级客观低层信号（如拉普拉斯清晰度、噪声残差统计、过曝/欠曝直方图比例、BRISQUE/NIQE 特征摘要），在不引入多轮 Agent 延迟的前提下把主观打分锚定在客观物理量上。
2. **打破 `1.6 MP` 下采样陷阱：用“多图输入”喂入原图 + 1:1 局部高频 Crop**
   - 榜单里追求极速的 `RSI-Jev`（1,024 tokens）和 `Shisa DE-2`（280 soft tokens）靠压缩图像分辨率提速，但**下采样会直接抹掉噪点、振铃和压缩块效应**，对 IQA 是致命的。
   - 建议参考 `SingVL S1` / `WeMM-Decision` 支持多图的模式：输入 `[全局缩略图（看构图/语义/曝光） + 1~3 张原分辨率 1:1 局部高频/显著区 Crop（看噪点/锐度/AIGC 纹理伪影）]`，单次前向即可兼顾全局与微米级失真。
   - **避坑**：不要参考 `Shisa DE-2`、`Jev-Omni`、`NeoHorse-Jev-4B` 这类**仅支持单图**的实现（无法支持多 Crop、FR-IQA 或 Pairwise 比较）。
3. **损失函数要从标准交叉熵升级为“保序 + 软分布校准损失”**
   - JEV 的 `Choice` 任务类别间无序，通常用普通交叉熵/RLCD；而 IQA 的 5 级/10 级评分是**严格有序分布**（含人类标注者方差 $\sigma$）。
   - 建议在 `Valen` / `SingVL` 的单次前向线性 Readout 头之上，直接叠加 **DeQA-Score 的软分布 KL 散度 + 保序/EMD 损失**（或成对比较的 **Thurstone / Bradley-Terry 排序损失**），既保留 Jev 的单次前向高速与低 ECE，又避免把离散等级当独立无序分类来训。
4. **System One（Jev）+ System Two（Agentic/CoT IQA）的置信度级联（借鉴 Text 榜 `Duumvir Decider`）**
   - Text 榜 #2 的 **`Duumvir Decider`** 用的是“主决策模型打分 → 仅对**低置信度样本**级联触发更重模型”。
   - 放到 IQA 系统中：**用 4B Jev-like IQA 模型（如 `SingVL S1 4B` / `Valen 1.5 4B` 架构）做 100~175 ms 级高速初评与校准不确定性估计**；当输出分布熵过高（模糊边界/疑难局部伪影）时，再按需触发 `Tool-IQA`（放大镜/伽马校正）或 CoT 深度诊断——这既能解决你调研报告中提到的 Agentic/CoT IQA 延迟过高问题，又能保持顶级的疑难样本精度。

---

### 三、给你的落地起步建议

- **如果偏学术研究（发 IQA 顶会论文）**：
  - 以 **`Qwen3.5-4B` / `Qwen3.8-27B`** 为底座，综合 **`WeMM-Decision` / `peshashaga` 的双向全注意力改造** + **`pplx-decider v1.2` 的 Joint Multi-Question 一次前向多维度读出** + **`Valen-Decision 1.5` 的单步 `bbox` 失真定位头**，再用软分布 KL + 保序损失训练——一条非常清晰且有新意的 **“System-One Unified IQA（单步多维分布打分 + 伪影定位 + 校准不确定性）”** 路线。
- **如果偏工程原型（快速验证/跑实验）**：
  - 先拉 **`inclusionAI/SingVL_S1_4B`** 和 **`Valen-Team/Valen-Decision-1.5-4B`**（含开源训练脚本）直接 zero-shot 测一下 KonIQ-10k / CLIVE / AGIQA 的 `Score` 与成对 `Choice` 相关性（SRCC/PLCC），同时读一遍 **`plantwaterability/decision-repro`** 里关于双向注意力 monkey-patch 和 FP32 读出头拟合的代码，上手成本最低。

如果你已经有明确的目标 IQA 任务（例如 UGC 自然图打分、AIGC 奖励模型、局部伪影定位，还是成对排序），我可以按那个具体任务帮你设计一套 Jev-like IQA 的输入格式、读出头与损失函数方案。