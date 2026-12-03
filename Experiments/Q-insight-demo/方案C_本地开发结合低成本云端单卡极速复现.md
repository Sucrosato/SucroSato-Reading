---
type: experiment-plan
title: "方案C：本地 3060 Ti 开发 + 低成本/免费云端单卡极速复现指南"
date: 2026-12-02
related:
  - "[[Q-Insight (2025)]]"
  - "[[Q-Insight_半天极速复现方案]]"
tags:
  - IQA
  - GRPO
  - cloud-gpu
  - Unsloth
status: todo
---

# 方案 C：本地 3060 Ti 开发 + 低成本/免费云端算力极速复现指南

> [!NOTE] 方案目标与边界
> 将“不吃显存但费时间”的 **代码编写、数据抽样打包、结果可视化** 留在本地 **RTX 3060 Ti** 完成；仅将最吃显存的 **1 ~ 1.5 小时训练与批量评测** 放到外部临时算力上跑完，跑完立即下载权重释放实例。
>
> 提供两条可选子路线：
> - **子路线 C1（最省心推荐｜花费约 ¥4~6）**：按量租用 **1 张 RTX 4090 (24GB)** 约 2 小时，无需改 4-bit，直接跑原汁原味 `Qwen2.5-VL-3B-Instruct (bf16 + LoRA)`。
> - **子路线 C2（完全免费｜¥0）**：利用 **Kaggle (`2×T4` 30GB，每周免费 30h)** 或 **Colab 免费 `T4 (15GB)`** + **Unsloth 4-bit VLM GRPO**。

---

## 1. 阶段一（本地 3060 Ti 完成｜¥0，约 30 分钟）：制作“最小上云压缩包”

不要在租好计费显卡后再去云端下载十几 GB 的原始数据集！先在本地把抽样后的图片和脚本打成一个 **仅约 250 ~ 350 MB** 的精简包，上传只需 1~2 分钟：

1. **本地执行抽样**：在本地运行 `prepare_data.py`，生成 `train_koniq_1k.json`（1,000 张）、`test_koniq_300.json`（300 张）、`test_livec_300.json`（300 张）。
2. **拷贝被抽中的 1,600 张图片**：
   - 写一个 10 行小脚本（或 PowerShell 循环），仅把上述 3 个 JSON 中涉及的 **1,600 张图片** 复制到 `E:\work\cloud_pack\images\{koniq,livec}\`，并将 JSON 中的 `image_path` 统一改写为相对路径 `"images/koniq/xxx.jpg"` 和 `"images/livec/xxx.jpg"`。
3. **连同脚本打包压缩**：
   - 将 `scripts/`（含 `eval_iqa.py`、`train_grpo_demo.py`、`compare_cases.py`，本地先执行 `python -m py_compile scripts/*.py` 确保零语法错误）放入 `E:\work\cloud_pack\`。
   - 打包：`tar -czf qinsight_mini_pack.tar.gz -C E:\work\cloud_pack .`（确认体积在 `~300 MB` 左右）。

---

## 2A. 子路线 C1 操作流：按量单卡 RTX 4090 (24GB)（约 1.5 小时，¥4~6）

适用于 AutoDL / Featurize 等按小时计费平台：

### Step 1：创建实例与环境准备（15 分钟）
1. **选镜像**：选择 **单卡 RTX 4090 (24GB)**，基础镜像选 `PyTorch 2.4 / 2.5 + Python 3.10 + CUDA 12.4`。
2. **传数据**：通过网页文件管理 / SFTP 上传 `qinsight_mini_pack.tar.gz` 到数据盘 `/root/autodl-tmp/` 并解压：
   ```bash
   mkdir -p /root/autodl-tmp/qinsight && tar -xzf qinsight_mini_pack.tar.gz -C /root/autodl-tmp/qinsight
   cd /root/autodl-tmp/qinsight
   ```
3. **装依赖 & 下模型**（开启平台学术加速或 `export HF_ENDPOINT=https://hf-mirror.com`）：
   - 安装 `transformers>=4.51.0`、`trl>=0.16.0`、`peft`、`accelerate`、`datasets`、`qwen-vl-utils`、`scipy`（单卡无需装 `deepspeed`）。
   - 下载 `Qwen/Qwen2.5-VL-3B-Instruct` 到 `/root/autodl-tmp/models/Qwen2.5-VL-3B-Instruct`（4090 带宽下约 2–3 分钟完成）。

### Step 2：单卡 4090 参数配置与运行（70 分钟）
相对 [[Q-Insight_半天极速复现方案]] 的 8 卡配置，单卡 4090 仅做如下调整：
- **无需 `accelerate` 多卡与 `ds_zero2.json`**：直接 `python scripts/train_grpo_demo.py` 启动。
- **关键参数**：
  - `bf16=True`、`attn_implementation="sdpa"`（如镜像已预装匹配 `flash-attn` 可改 `flash_attention_2`）
  - `--max_pixels $((384*384))`（24GB 显存稳跑不爆）
  - `per_device_train_batch_size=1`、`gradient_accumulation_steps=8`、`num_generations=4`（每步等效采样 $1 \times 8 \times 4 = 32$ 条 rollout）
  - `--max_steps 150`
- **执行顺序**：
  1. 跑 Zero-shot 评测（KonIQ-300 + LIVE-C-300，单张 4090 约 4 分钟）。
  2. 跑 3 步冒烟测试确认显存（预期约 14–17 GB / 24 GB）。
  3. 跑正式 150 步训练（单卡 4090 约 **45–55 分钟**）。
  4. 跑训练后 LoRA 评测（约 4 分钟）。

### Step 3：回收成果并关机止损（5 分钟）
1. 将 `/root/autodl-tmp/qinsight/outputs/`（含 LoRA 权重与 4 个 `.jsonl` 结果文件，总体积仅 ~80 MB）打包下载回本地电脑：
   ```bash
   tar -czf qinsight_results.tar.gz outputs/
   ```
2. **确认本地解压无误后，立即在控制台关机并释放/销毁实例**，停止计费。

---

## 2B. 子路线 C2 操作流：Kaggle / Colab 免费 T4 + Unsloth（约 2 小时，¥0）

如果你想零成本完成训练，推荐使用 **Kaggle Notebook（挂载 GPU T4×2 或 P100）** 或 **Google Colab（T4 15GB）**：

### Step 1：数据集持久化挂载（10 分钟）
- 在 Kaggle「Datasets」页面点击 `New Dataset`，上传本地打好的 `qinsight_mini_pack.tar.gz`（设为 Private）。Kaggle 会自动解压挂载在 `/kaggle/input/qinsight-mini-pack/`，后续重开环境无需重复上传。

### Step 2：T4 架构关键避坑与 Unsloth 改造（20 分钟）

> [!WARNING] T4 显卡必改精度项（硬件限制）
> NVIDIA Tesla T4 属于 Turing 架构（SM 7.5），**硬件不支持原生 `bf16`**！在 T4 上必须设置 **`fp16=True, bf16=False`**，且 4-bit 计算精度设为 `torch.float16`，否则会报错或退化为极慢的软件模拟。

1. 在 Notebook 第一个单元格安装 Unsloth 与 TRL：
   ```bash
   pip install -q unsloth qwen-vl-utils scipy
   ```
2. 将训练脚本的模型加载部分替换为 Unsloth 的 `FastVisionModel`（相比原生 HF 节省约 60%~70% 激活显存，使 15GB T4 也能流畅跑 3B 甚至 7B 模型的 GRPO）：
   - 模型名直接填预量化仓库 `"unsloth/Qwen2.5-VL-3B-Instruct-bnb-4bit"`，`load_in_4bit=True`。
   - 使用 `FastVisionModel.get_peft_model(model, finetune_vision_layers=False, finetune_language_layers=True, r=16, lora_alpha=16)` 生成适配器，不再向 `GRPOTrainer` 重复传 `peft_config`。
3. 训练参数设 `per_device_train_batch_size=1`、`gradient_accumulation_steps=8`、`num_generations=4`、`max_pixels=384*384`、`fp16=True`、`bf16=False`、`max_steps=120`。

### Step 3：运行并导出到 `/kaggle/working/`（90 分钟）
- 依次在 Notebook Cell 中运行 Zero-shot 评测 → 120 步 GRPO 训练 → LoRA 评测。
- 将 `/kaggle/working/outputs/` 打包并在右侧 Output 面板下载回本地。

---

## 3. 阶段三（回本地 3060 Ti 完成｜¥0）：本地归档与交互式验证

拿到云端下载回来的 `qinsight_results.tar.gz` 后，解压到本地 `E:\work\SucroSato-Reading\Experiments\Q-insight-demo\results\`：

1. **定性与定量复盘**：在本地运行 `compare_cases.py`，将 SRCC / PLCC 提升幅度与 Top-5 改进样本直接填入实验记录笔记。
2. **本地挂载云端 LoRA 随时推理**：本地 3060 Ti 完全可以用 `bitsandbytes` 4-bit 加载 `Qwen2.5-VL-3B-Instruct` 基座 + 云端训好的 LoRA 适配器（总显存仅占 ~2.5 GB），随时对任意新图片（如你手头其他论文或合成测试图）做本地交互式质量推理测试。
