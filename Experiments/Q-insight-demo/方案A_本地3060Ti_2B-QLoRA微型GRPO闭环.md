---
type: experiment-plan
title: "方案A：本地 3060 Ti (8GB) 2B-QLoRA 微型 GRPO 全闭环操作指南"
date: 2026-12-02
related:
  - "[[Q-Insight (2025)]]"
  - "[[Q-Insight_半天极速复现方案]]"
tags:
  - IQA
  - GRPO
  - QLoRA
  - local-8GB
status: todo
---

# 方案 A：本地 RTX 3060 Ti (8GB) 微型 GRPO 全闭环操作指南

> [!NOTE] 方案目标与边界
> 在 `8×3090` 暂不可用时，完全依靠本地 **Windows + RTX 3060 Ti (8GB)** 走通 **数据准备 → Zero-shot 评测 → 4-bit QLoRA GRPO 训练 → 训练后评测对比** 的完整代码与算法闭环。
> - **核心价值**：把数据流、奖励函数、指标统计和训练曲线全部在本地跑通验证；待 `8×3090` 恢复后，仅改 4 个参数即可无缝放大到 3B/7B 正式实验。
> - **预期耗时**：约 **2 ~ 2.5 小时**。

---

## 0. 开跑前必做：Windows 显存清理与防卡死设置（5 分钟）

3060 Ti 总显存为 `8192 MiB`，Windows 桌面日常驻留程序会吃掉 `2.5 ~ 3.4 GB`。开跑前必须执行以下两步：

1. **释放后台显存**：
   - 退出 Steam、桌宠（VPet）、微信内置浏览器窗口、多余 Edge 标签页；训练期间尽量最小化硬件加速窗口。
   - 打开 PowerShell 执行 `nvidia-smi`，确认当前显存占用降至 **`≤ 2200 MiB`**（即留出 **`≥ 5.8 GB`** 独立显存）。
2. **禁止溢出到共享系统内存（防假死）**：
   - 打开 **NVIDIA 控制面板 → 管理 3D 设置 → 全局设置 → CUDA - 系统内存回退策略**，改为 **「偏好无系统内存回退」**（或在训练脚本入口加一行 `torch.cuda.set_per_process_memory_fraction(0.82)`）。
   - 作用：超显存时立即报 `CUDA OOM` 便于调参，避免静默借用内存导致单步耗时暴增 10 倍以上。

---

## 1. 阶段一：本地环境与轻量模型准备（约 30 分钟）

### 1.1 建立非系统盘工作目录与环境变量

在 PowerShell 中创建独立实验目录（避免占满 C 盘）：

```powershell
New-Item -ItemType Directory -Force -Path "E:\work\qinsight_local\data\raw", "E:\work\qinsight_local\data\processed", "E:\work\qinsight_local\scripts", "E:\work\qinsight_local\outputs"
$env:HF_HOME = "E:\work\qinsight_local\hf_cache"
$env:HF_ENDPOINT = "https://hf-mirror.com"
```

### 1.2 创建 Windows 单卡 Conda 环境

Windows 单卡无需安装 `deepspeed` 和 `flash-attn`，新版 `bitsandbytes` 已原生支持 Windows：

```powershell
conda create -n qinsight_local python=3.10 -y
conda activate qinsight_local

pip install torch torchvision --index-url https://download.pytorch.org/whl/cu124
pip install -U "transformers>=4.51.0,<4.55.0" "trl>=0.16.0" "peft>=0.14.0" `
    "accelerate>=1.3.0" "datasets>=3.2.0" "bitsandbytes>=0.43.2" `
    qwen-vl-utils pillow scipy pandas numpy tqdm tensorboard
```

- **环境自检**：运行 `python -c "import torch, bitsandbytes; print(torch.cuda.is_available(), bitsandbytes.__version__)"`，确认输出 `True` 且无 DLL 报错。

### 1.3 下载微型多模态基座模型

二选一（优先选 1，与服务器 `Qwen2.5-VL` 代码结构 99% 一致）：

1. **首选：`Qwen/Qwen2-VL-2B-Instruct`**（4-bit 权重仅 ~1.4 GB，支持与 3B/7B 相同的动态分辨率与 Chat Template）：
   ```powershell
   huggingface-cli download Qwen/Qwen2-VL-2B-Instruct --local-dir E:\work\qinsight_local\models\Qwen2-VL-2B-Instruct
   ```
2. **极速备选：`HuggingFaceTB/SmolVLM-500M-Instruct`**（若不想用 4-bit 量化，可直接 `bf16` 运行，总占用仅 ~3 GB）。

---

## 2. 阶段二：切分本地微型数据集（约 15 分钟）

复用 [[Q-Insight_半天极速复现方案]] 中的 `prepare_data.py`，仅缩小抽样规模以匹配单卡速度：

1. 将下载好的 **KonIQ-10k** 与 **LIVE-C** 放入 `E:\work\qinsight_local\data\raw\`。
2. 执行微型切分（**200 张训练 + 100 张域内测试 + 100 张跨域测试**）：
   ```powershell
   python E:\work\qinsight_local\scripts\prepare_data.py `
       --raw_dir E:\work\qinsight_local\data\raw `
       --out_dir E:\work\qinsight_local\data\processed `
       --koniq_train 200 --koniq_test 100 --livec_test 100
   ```
3. 检查 `E:\work\qinsight_local\data\processed\` 下生成的 3 个 JSON 文件，确认 `image_path` 为本地有效路径、`mos` 落在 `[1.0, 5.0]`。

---

## 3. 阶段三：相对服务器脚本的 3 处改造要点（约 15 分钟）

以 [[Q-Insight_半天极速复现方案]] 中的 `eval_iqa.py` 和 `train_grpo_demo.py` 为蓝本，做以下 3 处最小修改即可适配 Windows 3060 Ti：

### 改动 1：模型加载改为通用类 + 4-bit NF4 量化
- 将 `Qwen2_5_VLForConditionalGeneration` 替换为通用的 `AutoModelForImageTextToText`（同时兼容 `Qwen2-VL-2B`、`Qwen2.5-VL-3B` 与 `SmolVLM`）。
- 传入 `BitsAndBytesConfig` 开启 4-bit 加载：
  ```python
  from transformers import AutoModelForImageTextToText, BitsAndBytesConfig
  bnb_config = BitsAndBytesConfig(
      load_in_4bit=True,
      bnb_4bit_quant_type="nf4",
      bnb_4bit_compute_dtype=torch.bfloat16,
      bnb_4bit_use_double_quant=True,
  )
  ```

### 改动 2：收敛 LoRA 挂载范围（省显存且防视觉塔破坏）
- `LoraConfig` 的 `target_modules` 仅保留注意力投影层 `["q_proj", "k_proj", "v_proj", "o_proj"]`，`r=8, lora_alpha=16`，保持视觉编码器完全冻结。

### 改动 3：应用 3060 Ti 单卡安全超参

| 参数项 | 8×3090 原值 | 3060 Ti 本地值 | 原因说明 |
| :--- | :---: | :---: | :--- |
| `deepspeed` | `ds_zero2.json` | `None`（移除） | Windows 单卡直接单进程运行 |
| `max_pixels` | `384 * 384` | **`256 * 256`** | 控制视觉 token 数在 ~80 以内，防 KV Cache 爆显存 |
| `num_generations` | `4` | **`2`**（显存余量够可试 `3`） | GRPO 组内相对比较的最小合法组大小 |
| `per_device_train_batch_size` | `1` | **`1`** | 单卡最小 micro-batch |
| `gradient_accumulation_steps` | `2` | **`4`** | 单卡累积 4 步更新一次权重 |
| `max_completion_length` | `256` | **`160`** | 足够容纳简明视觉分析 + `<answer>` 分数 |
| `max_steps` | `180` | **`60 ~ 80`** | 约 35–45 分钟跑完，足够观察奖励爬升 |

---

## 4. 阶段四：单卡执行全闭环操作步骤（约 60–75 分钟）

### Step 1：跑 Zero-shot 基线评测（约 5–8 分钟）
无需多卡分片脚本，直接单进程运行 `eval_iqa.py`（默认 `--num_shards 1`）：
- 依次评测 `test_koniq_100.json` 与 `test_livec_100.json`，输出保存至 `outputs\zeroshot_koniq.jsonl` 和 `outputs\zeroshot_livec.jsonl`。
- **检查点**：记录初始格式合法率与 SRCC / PLCC。

### Step 2：3 步冒烟测试（约 2 分钟）
用 `--max_steps 3` 启动 `python train_grpo_demo.py`：
- 另开一个终端盯紧 `nvidia-smi -l 2`：确认峰值总显存稳定在 **`7400 MiB` 以下**，且单步耗时在 **20–40 秒** 量级（若单步超过 3 分钟，说明掉进了共享显存，需把 `max_pixels` 降到 `224*224`）。

### Step 3：正式跑完 70 步微型 GRPO 训练（约 40 分钟）
冒烟通过后，改为 `--max_steps 70 --output_dir E:\work\qinsight_local\outputs\qinsight_2b_qlora` 正式运行，同时启动 TensorBoard 观察曲线：
```powershell
tensorboard --logdir E:\work\qinsight_local\outputs\qinsight_2b_qlora\tb_logs
```
- **达标判据**：`format_reward` 在 20–30 步内升至 `> 0.85`；`score_reward` 呈现上升趋势且 `kl` 未失控发散。

### Step 4：训练后评测与 Case 对比（约 10 分钟）
1. 给 `eval_iqa.py` 加上 `--lora_path E:\work\qinsight_local\outputs\qinsight_2b_qlora`，重测 KonIQ-100 与 LIVE-C-100。
2. 运行 `compare_cases.py` 对比训练前后 `<think>` 输出差异，完成本地闭环验收。

---

## 5. 待 `8×3090` 恢复后的无缝迁移清单

本地跑通后，代码逻辑已 100% 验证完毕。迁回服务器时只需改回 4 项配置：
1. 模型路径切回 `Qwen/Qwen2.5-VL-3B-Instruct`（或 `7B`），关闭 4-bit 量化（直接用 `bf16` + LoRA）。
2. 数据切回 `train_koniq_1k.json` / `test_koniq_300.json`。
3. 恢复 `--max_pixels $((384*384))`、`--num_generations 4`、`--max_steps 180`。
4. 启动命令加回 `accelerate launch --num_processes 8 ... --ds_config ds_zero2.json`。
