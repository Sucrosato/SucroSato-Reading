---
type: experiment-plan
title: "方案B：本地 3060 Ti (8GB) 4-bit 量化推理体验与数据基建先行指南"
date: 2026-12-02
related:
  - "[[Q-Insight (2025)]]"
  - "[[Q-Insight_半天极速复现方案]]"
tags:
  - IQA
  - Q-Insight
  - quantization-inference
  - data-pipeline
status: todo
---

# 方案 B：本地 3060 Ti 4-bit 量化推理与数据基建先行指南

> [!NOTE] 方案目标与边界
> 不在 8GB 显卡上硬挤耗时的 RL 训练，而是利用本地 **RTX 3060 Ti** 完成两件高确定性的事：
> 1. **直观拆解原版能力**：通过 `bitsandbytes` 4-bit 量化，在本地直接跑通 **`Qwen2.5-VL-3B` Zero-shot 基线** 与 **官方 `ByteDance/Q-Insight (7B)` 成品模型**，亲眼对比 RL 前后的 `<think>` 推理链与 SRCC/PLCC 差距。
> 2. **提前打磨好全部基建**：在本地把数据清洗、相对路径 JSON、评测指标和奖励函数离线单元测试全部跑通；等 `8×3090` 一恢复，上传即训，实现“服务器零调试时间”。
> - **预期耗时**：约 **1.5 ~ 2 小时**。

---

## 1. 阶段一：本地推理环境与跨端目录对齐（约 20 分钟）

### 1.1 采用“相对路径”目录设计（关键工程技巧）

为了后续能将处理好的 JSON 直接复制到 Linux 服务器使用而无需重写路径，本地工作区统一在项目根目录 `E:\work\qinsight_workspace\` 下使用相对路径（如 `./data/raw/...`）：

```powershell
New-Item -ItemType Directory -Force -Path "E:\work\qinsight_workspace\data\raw", "E:\work\qinsight_workspace\data\processed", "E:\work\qinsight_workspace\scripts", "E:\work\qinsight_workspace\outputs"
Set-Location E:\work\qinsight_workspace
$env:HF_HOME = "E:\work\qinsight_workspace\hf_cache"
$env:HF_ENDPOINT = "https://hf-mirror.com"
```

### 1.2 安装轻量 4-bit 推理依赖

仅需推理与数据处理包（无需 `trl`、`deepspeed`）：

```powershell
conda create -n qinsight_eval python=3.10 -y
conda activate qinsight_eval

pip install torch torchvision --index-url https://download.pytorch.org/whl/cu124
pip install -U "transformers>=4.51.0,<4.55.0" "accelerate>=1.3.0" `
    "bitsandbytes>=0.43.2" "peft>=0.14.0" qwen-vl-utils pillow scipy pandas numpy tqdm
```

---

## 2. 阶段二：一次性做好本地与服务器双规格数据集（约 25 分钟）

1. 将下载的 **KonIQ-10k** 与 **LIVE-C** 解压至 `./data/raw/koniq10k` 和 `./data/raw/livec`（如有余力，可顺手加入 **AGIQA-3K** 验证 AIGC 跨域）。
2. 将 [[Q-Insight_半天极速复现方案]] 中 `prepare_data.py` 保存路径的 `.resolve()` 改为保留相对于工作根目录的 POSIX 路径（`Path(...).as_posix()`，即 `"data/raw/koniq10k/..."`，Windows 与 Linux Python 均原生识别正斜杠路径）。
3. 一次性导出两套配置：
   - **本地快速评测版（`mini`）**：`koniq_test=100`、`livec_test=100`（单张 3060 Ti 约 4–6 分钟测完一轮）。
   - **服务器待命版（`server`）**：`koniq_train=1000`、`koniq_test=300`、`livec_test=-1`（全量 1162 张），提前存放在 `./data/processed/server/` 待上传。

---

## 3. 阶段三：4-bit 量化推理评测操作（约 45 分钟）

### 3.1 改造 `eval_iqa.py` 支持 4-bit 推理

在 [[Q-Insight_半天极速复现方案]] 的 `eval_iqa.py` 中增加 `--load_in_4bit` 参数开关：
- 开启时向 `from_pretrained` 传入 `BitsAndBytesConfig(load_in_4bit=True, bnb_4bit_quant_type="nf4", bnb_4bit_compute_dtype=torch.bfloat16, bnb_4bit_use_double_quant=True)`。
- 推理阶段无反向传播激活值开销，显存需求远低于训练。

### 3.2 实验组 1：评测 `Qwen2.5-VL-3B-Instruct` 基座（显存占用 ~2.4 GB）

1. 拉取模型：`huggingface-cli download Qwen/Qwen2.5-VL-3B-Instruct --local-dir ./models/Qwen2.5-VL-3B-Instruct`
2. 单卡开启 `--load_in_4bit --max_pixels $((384*384))`，依次跑 `test_koniq_100.json` 与 `test_livec_100.json`，输出 `outputs/base3b_koniq.jsonl` 与 `outputs/base3b_livec.jsonl`。
3. **重点观察现象**：
   - 未经 RL 微调的基座模型是否有“打分趋中偏置”（例如大量样本扎堆打 `3.5 ~ 4.2` 分，导致 MAE 看似尚可但 SRCC 偏低）？
   - 输出格式是否有漏写 `<answer>` 标签或附带多余解释文字的情况？

### 3.3 实验组 2：体验官方 `ByteDance/Q-Insight` (7B) 权重（显存占用 ~4.8 GB）

1. **腾显存**：关闭浏览器多余标签、Steam、桌宠等后台程序，运行 `nvidia-smi` 确保空闲独立显存 **`≥ 5.6 GB`**。
2. 拉取官方评分模型权重（参考官方 Hugging Face 仓库 `ByteDance/Q-Insight` 下的 score 模型目录）。
3. **对齐官方 Prompt**：查阅克隆下来的 `Q-Insight` 官方仓库 README / 评测代码中的精确 Prompt 与输出标签格式（注意核对官方权重使用的是 `<answer>` 还是特定格式标签，调整 `eval_iqa.py` 中的正则以匹配官方输出）。
4. 使用 `--load_in_4bit --max_pixels $((384*384))` 跑同一批 `test_koniq_100.json` 和 `test_livec_100.json`（每 100 张约 6–10 分钟），保存为 `outputs/official7b_koniq.jsonl` 与 `outputs/official7b_livec.jsonl`。

---

## 4. 阶段四：深度拆解与奖励函数离线单测（约 25 分钟）

### 4.1 拆解官方模型的 `<think>` 推理模式
运行 `compare_cases.py` 对比 `base3b_livec.jsonl` 与 `official7b_livec.jsonl`，重点记录 3 个问题到实验笔记中：
1. 官方 Q-Insight 的 `<think>` 推理平均长度是多少词？通常按什么顺序组织语言（先讲主体内容 → 再讲锐度/模糊/噪点/曝光 → 最后权衡综合观感）？
2. 面对严重运动模糊或过曝样本时，基座模型与 Q-Insight 给分的果断程度（低分下探幅度）有何区别？
3. 4-bit 量化下的 SRCC/PLCC 与原论文 `bf16` 报告值差距有多大（通常 NF4 量化对 SRCC 影响小于 `0.01~0.02`）？

### 4.2 零 GPU 成本：离线单元测试 Reward 函数
在服务器上盲跑 RL 最怕 **“训了 1 小时才发现正则写歪了导致 Reward 恒为 0”**。趁现在在本地直接用刚生成的 `.jsonl` 做离线验证：
1. 读取 `base3b_koniq.jsonl` 和 `official7b_koniq.jsonl` 里的 `response` 与 `mos`。
2. 直接把它们喂给训练脚本里的 `format_reward_func` 和 `score_reward_func(epsilon=0.35)`。
3. **验收标准**：官方模型输出的平均 `format_reward` 应接近 `1.0`，平均 `score_reward` 应显著高于 3B Zero-shot 基座。验证通过即证明奖励函数无逻辑 Bug。

---

## 5. `8×3090` 恢复后的 10 分钟极速启动清单

当服务器恢复可用时，你已完成前期 60% 的工作，直接执行以下 3 步即可进入训练：
1. 将本地 `./scripts/` 与 `./data/processed/server/`（若服务器已有原始图像，仅传几 MB 的 JSON 和脚本；若无，仅打包抽样出的 2,462 张图片上传）`scp` 到服务器 `~/qinsight_demo/`。
2. 在服务器配好环境并拉取 `Qwen2.5-VL-3B-Instruct`（或 `7B`）。
3. **直接跳过前 3 阶段调试**，运行 [[Q-Insight_半天极速复现方案]] 阶段四的 `accelerate launch` 命令开始 GRPO 训练。
