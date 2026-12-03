---
type: experiment-plan
title: Q-Insight 半天极速复现操作方案（8×3090 + 本地 3060 Ti）
date: 2026-12-02
related:
  - "[[Q-Insight (2025)]]"
tags:
  - IQA
  - GRPO
  - reproduction
  - Qwen
status: todo
---

# Q-Insight 半天极速复现操作方案（约 4 小时全流程）

> [!NOTE] 方案定位
> 本方案针对 **本地 RTX 3060 Ti (8GB) + 服务器 8×RTX 3090 (24GB×8)** 硬件环境设计，目标是在 **4 小时左右** 完整走通 **环境配置 → 最小数据集闭环 → Zero-shot 基线评测 → GRPO 强化微调 → 跨域评测与推理对比** 全流程。
>
> 为确保半天内稳定跑通，采用 **“极简单文件 TRL-GRPO 脚本 + Qwen2.5-VL-3B-Instruct + LoRA + DeepSpeed ZeRO-2”** 作为首轮实战主线（彻底绕开多仓库历史依赖冲突与 7B 全参 OOM 风险），同时在末尾保留了无缝切换回 `bytedance/Q-Insight` 官方仓库与 `7B + LoRA` 的升级路径。

---

## 0. 硬件分工与时间总览

### 0.1 硬件分工

| 设备 | 显存 | 承担任务 |
| :--- | :--- | :--- |
| **本地 RTX 3060 Ti** | 8 GB | 写/改脚本、整理或上传数据、查看 WandB/TensorBoard 曲线、阅读 Bad Case 对比结果（**不跑 3B/7B 训练与推理**） |
| **服务器 8×RTX 3090** | 24 GB × 8 | 模型下载、8 卡并行推理评测（Zero-shot & GRPO 后）、8 卡 `ZeRO-2 + LoRA` GRPO 训练 |

### 0.2 四小时实战 Checklist

- [ ] **0:00 – 0:45（45 分钟）**：阶段一 — 服务器环境配置 & 模型下载
- [ ] **0:45 – 1:30（45 分钟）**：阶段二 — 最小数据集准备（KonIQ-10k 抽样 + LIVE-C）与格式转换
- [ ] **1:30 – 2:00（30 分钟）**：阶段三 — Zero-shot 基线评测（验证脚本、数据、指标全通）
- [ ] **2:00 – 3:15（75 分钟）**：阶段四 — 8×3090 极速 GRPO 训练（150~200 steps）
- [ ] **3:15 – 4:00（45 分钟）**：阶段五 — 训练后评测、指标对比 & `<think>` Case 分析

---

## 1. 阶段一：服务器环境搭建与模型拉取（0:00 – 0:45）

### 1.1 创建目录与 Conda 环境

在服务器（Linux）执行以下命令，建立统一工作区：

```bash
mkdir -p ~/qinsight_demo/{data,scripts,outputs,logs}
cd ~/qinsight_demo

conda create -n qinsight python=3.10 -y
conda activate qinsight
```

### 1.2 安装核心依赖（推荐极简主线）

先确认服务器 CUDA 版本（`nvidia-smi`），安装匹配版本的 PyTorch（以下以 CUDA 12.1 / 12.4 为例，按服务器实际驱动调整）：

```bash
# 1. PyTorch（如服务器已有对应 CUDA 的 wheel，可替换 index-url）
pip install torch torchvision --index-url https://download.pytorch.org/whl/cu124

# 2. 多模态大模型与 RL 核心库
pip install -U "transformers>=4.51.0,<4.55.0" "trl>=0.16.0" "peft>=0.14.0" \
    "accelerate>=1.3.0" "datasets>=3.2.0" "deepspeed>=0.15.0" \
    qwen-vl-utils pillow scipy pandas numpy tqdm wandb tensorboard
```

> [!TIP] 关于 `flash-attn` 的避坑原则
> 3090（Ampere 架构）支持 FlashAttention-2，但源码编译常耗时 15–30 分钟甚至因 GCC/CUDA 小版本报错。
> - **先尝试找预编译 `.whl` 安装**（限时 5 分钟）：去 GitHub `Dao-AILab/flash-attention/releases` 对应 Torch/CUDA/Python 版本安装。
> - **超过 5 分钟直接放弃，改用 PyTorch 原生 `sdpa`**：本文后续脚本默认支持 `attn_implementation="sdpa"`，在 3090 上速度同样很快且零编译坑。

### 1.3 下载模型权重（后台静默拉取）

优先使用国内镜像（HF-Mirror 或 ModelScope）下载 **`Qwen/Qwen2.5-VL-3B-Instruct`**（约 6~7 GB，通常 5 分钟内完成）：

```bash
pip install -U huggingface_hub
export HF_ENDPOINT=https://hf-mirror.com

huggingface-cli download Qwen/Qwen2.5-VL-3B-Instruct \
    --local-dir ~/qinsight_demo/models/Qwen2.5-VL-3B-Instruct \
    --local-dir-use-symlinks False
```

> 若服务器网络用 ModelScope 更快，可改为：
> ```bash
> pip install modelscope
> modelscope download --model Qwen/Qwen2.5-VL-3B-Instruct \
>     --local_dir ~/qinsight_demo/models/Qwen2.5-VL-3B-Instruct
> ```

### 1.4 （可选）顺手克隆官方仓库作参考

下载模型的空隙，可以把官方仓库拉下来对照其 Prompt、Reward 和评测细节：

```bash
cd ~/qinsight_demo
git clone https://github.com/bytedance/Q-Insight.git
```

---

## 2. 阶段二：最小数据集准备与格式转换（0:45 – 1:30）

### 2.1 最小数据闭环设计

半天复现不追求下载全量数据，只准备两个最经典的自然图像质量数据集：

1. **KonIQ-10k**（域内训练 + 域内测试）
   - 官方发布页：`database.mmsp-kn.de/koniq-10k-database.html`（或 Hugging Face / 学术镜像搜 `koniq10k`）。
   - 我们只从官网划分的训练集中抽 **1,000 张** 作为 `train_koniq_1k.json`，从测试集中抽 **300 张** 作为 `test_koniq_300.json`。
   - 注：KonIQ 原始分数 `MOS` 范围为 `[1.0, 5.0]`（部分版本有 `MOS_zscore` 范围为 `0~100`，预处理脚本会自动兼容）。
2. **LIVE-C / CLIVE**（跨域 Zero-shot 测试）
   - 总共仅 1,162 张真实拍摄失真图，压缩包仅数百 MB。
   - 预处理脚本会抽取 **300 张**（或设 `--livec_num -1` 使用全量 1,162 张）生成 `test_livec.json`，并将其 `[0, 100]` 标尺线性映射到 `[1.0, 5.0]`：
     $$\text{MOS}_{[1,5]} = 1.0 + 4.0 \times \frac{\text{MOS}_{[0,100]}}{100.0}$$
     （线性映射不改变 SRCC/PLCC，但能与模型训练时的 `[1, 5]` 评分标尺对齐。）

假设原始数据放在服务器上如下目录（若先下载到本地，可用 `scp` 或 SFTP 传到服务器）：

```text
~/qinsight_demo/data/raw/
├── koniq10k/
│   ├── 1024x768/               # 或 images/，存放 *.jpg
│   └── koniq10k_scores_and_distributions.csv
└── livec/
    ├── Images/                 # *.jpg / *.bmp
    └── livec_scores.csv        # 包含 image_name 与 mos（从官方 .mat 导出或镜像 csv）
```

> [!TIP] 如果 LIVE-C 官方包里只有 `.mat` 标注文件（`AllImages_release.mat` 和 `AllMOS_release.mat`）
> 用下面的 8 行 Python 即可在服务器上直接转成 `livec_scores.csv`：
> ```python
> import scipy.io as sio, pandas as pd
> imgs = sio.loadmat("Data/AllImages_release.mat")["AllImages_release"].squeeze()
> mos = sio.loadmat("Data/AllMOS_release.mat")["AllMOS_release"].squeeze()
> # 前 7 张通常是训练练习图，CLIVE 正式评测一般取 imgs[7:]（共 1162 张）
> df = pd.DataFrame({"image": [str(x[0]) for x in imgs[7:]], "mos": mos[7:].astype(float)})
> df.to_csv("livec_scores.csv", index=False)
> ```

### 2.2 数据预处理脚本 `prepare_data.py`

在服务器上创建 `~/qinsight_demo/scripts/prepare_data.py`：

```python
import argparse
import json
import os
import random
from pathlib import Path
import pandas as pd


def find_image(img_dir: Path, name: str) -> str | None:
    p = img_dir / name
    if p.exists():
        return str(p.resolve())
    stem = Path(name).stem
    for ext in [".jpg", ".jpeg", ".png", ".bmp", ".JPG"]:
        cand = img_dir / f"{stem}{ext}"
        if cand.exists():
            return str(cand.resolve())
    return None


def normalize_mos_to_1_5(series: pd.Series) -> pd.Series:
    vmin, vmax = float(series.min()), float(series.max())
    if vmax > 5.5:
        # 默认视为 0~100 标尺
        return 1.0 + 4.0 * (series.astype(float) / 100.0)
    return series.astype(float)


def prepare_koniq(koniq_dir: Path, out_dir: Path, train_n: int, test_n: int, seed: int):
    csv_candidates = list(koniq_dir.glob("*.csv"))
    assert csv_candidates, f"未在 {koniq_dir} 找到 csv 标注文件"
    df = pd.read_csv(csv_candidates[0])

    # 兼容常见列名
    name_col = next(c for c in ["image_name", "image", "filename", "img"] if c in df.columns)
    mos_col = next(c for c in ["MOS", "mos", "MOS_zscore"] if c in df.columns)

    img_dir = koniq_dir / "1024x768"
    if not img_dir.exists():
        img_dir = koniq_dir / "images"
    assert img_dir.exists(), f"未找到 KonIQ 图像目录: {koniq_dir}/1024x768 或 images"

    df["norm_mos"] = normalize_mos_to_1_5(df[mos_col])

    # 若有官方 split 列则优先沿用，否则按 8:2 随机划分
    if "set" in df.columns:
        train_df = df[df["set"].astype(str).str.lower().isin(["training", "train"])]
        test_df = df[df["set"].astype(str).str.lower().isin(["test", "testing"])]
    else:
        df = df.sample(frac=1.0, random_state=seed).reset_index(drop=True)
        cut = int(len(df) * 0.8)
        train_df, test_df = df.iloc[:cut], df.iloc[cut:]

    def build_records(sub_df, limit):
        records = []
        for _, row in sub_df.iterrows():
            img_path = find_image(img_dir, str(row[name_col]))
            if img_path is None:
                continue
            records.append({
                "image_path": img_path,
                "mos": round(float(row["norm_mos"]), 4),
                "dataset": "KonIQ-10k",
            })
        random.Random(seed).shuffle(records)
        return records[:limit] if limit > 0 else records

    train_records = build_records(train_df, train_n)
    test_records = build_records(test_df, test_n)

    with open(out_dir / "train_koniq_1k.json", "w", encoding="utf-8") as f:
        json.dump(train_records, f, indent=2, ensure_ascii=False)
    with open(out_dir / "test_koniq_300.json", "w", encoding="utf-8") as f:
        json.dump(test_records, f, indent=2, ensure_ascii=False)

    print(f"[KonIQ-10k] train={len(train_records)}, test={len(test_records)}")


def prepare_livec(livec_dir: Path, out_dir: Path, test_n: int, seed: int):
    csv_candidates = list(livec_dir.glob("*.csv"))
    assert csv_candidates, f"未在 {livec_dir} 找到 livec_scores.csv"
    df = pd.read_csv(csv_candidates[0])

    name_col = next(c for c in ["image", "image_name", "filename", "img"] if c in df.columns)
    mos_col = next(c for c in ["mos", "MOS"] if c in df.columns)

    img_dir = livec_dir / "Images"
    if not img_dir.exists():
        img_dir = livec_dir / "images"
    assert img_dir.exists(), f"未找到 LIVE-C 图像目录: {livec_dir}/Images"

    df["norm_mos"] = normalize_mos_to_1_5(df[mos_col])

    records = []
    for _, row in df.iterrows():
        img_path = find_image(img_dir, str(row[name_col]))
        if img_path is None:
            continue
        records.append({
            "image_path": img_path,
            "mos": round(float(row["norm_mos"]), 4),
            "dataset": "LIVE-C",
        })

    random.Random(seed).shuffle(records)
    if test_n > 0:
        records = records[:test_n]

    with open(out_dir / "test_livec.json", "w", encoding="utf-8") as f:
        json.dump(records, f, indent=2, ensure_ascii=False)
    print(f"[LIVE-C] test={len(records)}")


if __name__ == "__main__":
    parser = argparse.ArgumentParser()
    parser.add_argument("--raw_dir", type=str, default=os.path.expanduser("~/qinsight_demo/data/raw"))
    parser.add_argument("--out_dir", type=str, default=os.path.expanduser("~/qinsight_demo/data/processed"))
    parser.add_argument("--koniq_train", type=int, default=1000)
    parser.add_argument("--koniq_test", type=int, default=300)
    parser.add_argument("--livec_test", type=int, default=300, help="-1 表示使用全部 1162 张")
    parser.add_argument("--seed", type=int, default=42)
    args = parser.parse_args()

    out_dir = Path(args.out_dir)
    out_dir.mkdir(parents=True, exist_ok=True)
    raw_dir = Path(args.raw_dir)

    prepare_koniq(raw_dir / "koniq10k", out_dir, args.koniq_train, args.koniq_test, args.seed)
    prepare_livec(raw_dir / "livec", out_dir, args.livec_test, args.seed)
```

运行数据预处理并抽查 1 条样本：

```bash
python ~/qinsight_demo/scripts/prepare_data.py
head -n 10 ~/qinsight_demo/data/processed/train_koniq_1k.json
```

---

## 3. 阶段三：Zero-shot 基线评测与指标闭环（1:30 – 2:00）

在开始训练前，先用原始 `Qwen2.5-VL-3B-Instruct` 跑通评测脚本，确保 **数据读取、Prompt 格式、正则解析、8 卡并行推理、SRCC/PLCC 计算** 全部正常。

### 3.1 统一 Prompt 模板与评测脚本 `eval_iqa.py`

在服务器上创建 `~/qinsight_demo/scripts/eval_iqa.py`（支持基座模型、LoRA 权重加载，以及 `--num_shards / --shard_id` 8 卡数据并行）：

```python
import argparse
import json
import os
import re
from pathlib import Path

import numpy as np
import torch
from PIL import Image
from peft import PeftModel
from scipy.stats import pearsonr, spearmanr
from tqdm import tqdm
from transformers import AutoProcessor, Qwen2_5_VLForConditionalGeneration

IQA_PROMPT = (
    "You are an expert in image quality assessment. "
    "Carefully inspect the perceptual quality of this image, including sharpness, "
    "noise, exposure, compression artifacts, color fidelity, and overall aesthetics. "
    "First, write your step-by-step visual analysis inside <think>...</think> tags. "
    "Then, output a single numerical quality score between 1.0 (worst) and 5.0 (best) "
    "inside <answer>...</answer> tags.\n"
    "Format strictly:\n<think>your analysis</think>\n<answer>score</answer>"
)


def parse_score(text: str) -> float | None:
    m = re.search(r"<answer>\s*([0-9]+(?:\.[0-9]+)?)\s*</answer>", text, re.IGNORECASE | re.DOTALL)
    if not m:
        return None
    val = float(m.group(1))
    if 0.0 <= val <= 10.0:
        return val
    return None


def main():
    parser = argparse.ArgumentParser()
    parser.add_argument("--base_model", type=str, required=True)
    parser.add_argument("--lora_path", type=str, default=None)
    parser.add_argument("--data_json", type=str, required=True)
    parser.add_argument("--output_jsonl", type=str, required=True)
    parser.add_argument("--max_pixels", type=int, default=512 * 512)
    parser.add_argument("--max_new_tokens", type=int, default=256)
    parser.add_argument("--shard_id", type=int, default=0)
    parser.add_argument("--num_shards", type=int, default=1)
    parser.add_argument("--merge_only", action="store_true")
    args = parser.parse_args()

    if args.merge_only:
        all_rows = []
        for sid in range(args.num_shards):
            part_file = f"{args.output_jsonl}.part{sid}"
            if os.path.exists(part_file):
                with open(part_file, "r", encoding="utf-8") as f:
                    for line in f:
                        all_rows.append(json.loads(line))
        with open(args.output_jsonl, "w", encoding="utf-8") as f:
            for r in all_rows:
                f.write(json.dumps(r, ensure_ascii=False) + "\n")

        valid = [r for r in all_rows if r["pred"] is not None]
        fmt_rate = len(valid) / max(len(all_rows), 1)
        preds = np.array([r["pred"] for r in valid])
        gts = np.array([r["mos"] for r in valid])
        srcc = spearmanr(preds, gts).statistic if len(valid) >= 2 else 0.0
        plcc = pearsonr(preds, gts).statistic if len(valid) >= 2 else 0.0
        mae = float(np.mean(np.abs(preds - gts))) if len(valid) >= 1 else 999.0
        print(
            f"=== Eval Summary ({Path(args.data_json).name}) ===\n"
            f"Total: {len(all_rows)} | Valid: {len(valid)} ({fmt_rate:.2%})\n"
            f"SRCC: {srcc:.4f} | PLCC: {plcc:.4f} | MAE: {mae:.4f}"
        )
        return

    with open(args.data_json, "r", encoding="utf-8") as f:
        records = json.load(f)

    shard_records = records[args.shard_id :: args.num_shards]
    processor = AutoProcessor.from_pretrained(
        args.base_model, min_pixels=128 * 128, max_pixels=args.max_pixels
    )
    model = Qwen2_5_VLForConditionalGeneration.from_pretrained(
        args.base_model,
        torch_dtype=torch.bfloat16,
        attn_implementation="sdpa",
        device_map="auto",
    )
    if args.lora_path:
        model = PeftModel.from_pretrained(model, args.lora_path)
    model.eval()

    out_path = f"{args.output_jsonl}.part{args.shard_id}" if args.num_shards > 1 else args.output_jsonl
    os.makedirs(os.path.dirname(out_path), exist_ok=True)

    results = []
    with torch.inference_mode():
        for item in tqdm(shard_records, desc=f"Shard {args.shard_id}/{args.num_shards}"):
            img = Image.open(item["image_path"]).convert("RGB")
            messages = [
                {
                    "role": "user",
                    "content": [
                        {"type": "image", "image": img},
                        {"type": "text", "text": IQA_PROMPT},
                    ],
                }
            ]
            text = processor.apply_chat_template(
                messages, tokenize=False, add_generation_prompt=True
            )
            inputs = processor(
                text=[text], images=[img], padding=True, return_tensors="pt"
            ).to(model.device)
            gen_ids = model.generate(
                **inputs,
                max_new_tokens=args.max_new_tokens,
                do_sample=False,
            )
            trimmed = gen_ids[:, inputs.input_ids.shape[1] :]
            output_text = processor.batch_decode(
                trimmed, skip_special_tokens=True, clean_up_tokenization_spaces=False
            )[0]

            pred = parse_score(output_text)
            results.append({
                "image_path": item["image_path"],
                "mos": item["mos"],
                "pred": pred,
                "response": output_text,
            })

    with open(out_path, "w", encoding="utf-8") as f:
        for r in results:
            f.write(json.dumps(r, ensure_ascii=False) + "\n")


if __name__ == "__main__":
    main()
```

### 3.2 8 卡并行评测启动脚本 `run_eval_8gpu.sh`

创建 `~/qinsight_demo/scripts/run_eval_8gpu.sh`：

```bash
#!/bin/bash
set -e

BASE_MODEL=${1:? "用法: bash run_eval_8gpu.sh <base_model> <data_json> <output_jsonl> [lora_path]"}
DATA_JSON=${2:?}
OUT_JSONL=${3:?}
LORA_PATH=${4:-""}

NUM_GPUS=8
PIDS=()

for GPU_ID in $(seq 0 $((NUM_GPUS - 1))); do
    CMD="CUDA_VISIBLE_DEVICES=$GPU_ID python ~/qinsight_demo/scripts/eval_iqa.py \
        --base_model $BASE_MODEL \
        --data_json $DATA_JSON \
        --output_jsonl $OUT_JSONL \
        --shard_id $GPU_ID \
        --num_shards $NUM_GPUS"
    if [ -n "$LORA_PATH" ]; then
        CMD="$CMD --lora_path $LORA_PATH"
    fi
    eval "$CMD" &
    PIDS+=($!)
done

for PID in "${PIDS[@]}"; do
    wait "$PID"
done

python ~/qinsight_demo/scripts/eval_iqa.py \
    --base_model "$BASE_MODEL" \
    --data_json "$DATA_JSON" \
    --output_jsonl "$OUT_JSONL" \
    --num_shards "$NUM_GPUS" \
    --merge_only
```

### 3.3 跑通 Zero-shot 基线

300 张图分到 8 张 3090，每卡仅 ~38 张，**约 1~2 分钟出结果**：

```bash
chmod +x ~/qinsight_demo/scripts/run_eval_8gpu.sh

# 域内基线: KonIQ-300
bash ~/qinsight_demo/scripts/run_eval_8gpu.sh \
    ~/qinsight_demo/models/Qwen2.5-VL-3B-Instruct \
    ~/qinsight_demo/data/processed/test_koniq_300.json \
    ~/qinsight_demo/outputs/zeroshot_koniq.jsonl

# 跨域基线: LIVE-C
bash ~/qinsight_demo/scripts/run_eval_8gpu.sh \
    ~/qinsight_demo/models/Qwen2.5-VL-3B-Instruct \
    ~/qinsight_demo/data/processed/test_livec.json \
    ~/qinsight_demo/outputs/zeroshot_livec.jsonl
```

记下输出的 **Valid 比例、SRCC、PLCC、MAE**。

---

## 4. 阶段四：8×3090 极速 GRPO 训练（2:00 – 3:15）

### 4.1 关键设计说明（对应 Q-Insight 论文核心）

1. **跳过文本 SFT**：不人工编写或蒸馏思考过程文本，直接用 GRPO 让模型在 `<think>...</think>` 中自主涌现高质量推理。
2. **双可验证奖励函数（Verifiable Rewards）**：
   - **格式奖励 `format_reward`**：严格匹配 `<think>...</think>` + `<answer>分数</answer>`，合法得 `1.0`，否则 `0.0`。
   - **分数阈值奖励 `score_reward`**：对齐 Q-Insight 论文的 $\epsilon$-容差阈值策略——当 $|\hat{s} - s_{\text{MOS}}| \le \epsilon$（默认 $\epsilon = 0.35$，在 `[1, 5]` 标尺上约相当于不到 9% 误差）时得 `1.0`，否则 `0.0`。
3. **显存与速度优化**：
   - 使用 **`LoRA (r=16, alpha=32)`**，GRPO 计算 KL 时复用冻结基座，不额外加载第二份模型。
   - `max_pixels = 384 * 384`（加速 rollout 约 2 倍，24GB 单卡极稳不 OOM）。
   - `per_device_train_batch_size=1`、`gradient_accumulation_steps=2`、`num_generations=4`，8 卡每步等效采样 $8 \times 1 \times 2 \times 4 = 64$ 条 rollout。
   - 训练 **150–200 steps**（大约需要 **30–45 分钟**）。

### 4.2 DeepSpeed ZeRO-2 配置 `ds_zero2.json`

创建 `~/qinsight_demo/scripts/ds_zero2.json`：

```json
{
  "bf16": { "enabled": true },
  "zero_optimization": {
    "stage": 2,
    "overlap_comm": true,
    "contiguous_gradients": true,
    "reduce_bucket_size": 2e8,
    "allgather_bucket_size": 2e8
  },
  "gradient_accumulation_steps": "auto",
  "gradient_clipping": 1.0,
  "train_batch_size": "auto",
  "train_micro_batch_size_per_gpu": "auto"
}
```

### 4.3 单文件训练脚本 `train_grpo_demo.py`

创建 `~/qinsight_demo/scripts/train_grpo_demo.py`：

```python
import argparse
import json
import os
import re

import torch
from datasets import Dataset, Image as HFImage
from peft import LoraConfig
from transformers import AutoProcessor, Qwen2_5_VLForConditionalGeneration
from trl import GRPOConfig, GRPOTrainer

IQA_PROMPT = (
    "You are an expert in image quality assessment. "
    "Carefully inspect the perceptual quality of this image, including sharpness, "
    "noise, exposure, compression artifacts, color fidelity, and overall aesthetics. "
    "First, write your step-by-step visual analysis inside <think>...</think> tags. "
    "Then, output a single numerical quality score between 1.0 (worst) and 5.0 (best) "
    "inside <answer>...</answer> tags.\n"
    "Format strictly:\n<think>your analysis</think>\n<answer>score</answer>"
)


def extract_text(completion) -> str:
    """兼容不同版本 TRL 返回的 string 或 conversational list 格式"""
    if isinstance(completion, str):
        return completion
    if isinstance(completion, list) and len(completion) > 0:
        first = completion[0]
        if isinstance(first, dict) and "content" in first:
            content = first["content"]
            if isinstance(content, str):
                return content
            if isinstance(content, list):
                return " ".join(c.get("text", "") for c in content if isinstance(c, dict))
    return str(completion)


def format_reward_func(completions, **kwargs):
    pattern = re.compile(
        r"^\s*<think>.+?</think>\s*<answer>\s*[1-5](?:\.\d+)?\s*</answer>\s*$",
        re.DOTALL | re.IGNORECASE,
    )
    rewards = []
    for comp in completions:
        text = extract_text(comp)
        rewards.append(1.0 if pattern.match(text) else 0.0)
    return rewards


def make_score_reward_func(epsilon: float):
    def score_reward_func(completions, mos, **kwargs):
        rewards = []
        for comp, gt in zip(completions, mos):
            text = extract_text(comp)
            m = re.search(
                r"<answer>\s*([0-9]+(?:\.[0-9]+)?)\s*</answer>",
                text,
                re.IGNORECASE | re.DOTALL,
            )
            if not m:
                rewards.append(0.0)
                continue
            pred = float(m.group(1))
            if not (1.0 <= pred <= 5.0):
                rewards.append(0.0)
                continue
            rewards.append(1.0 if abs(pred - float(gt)) <= epsilon else 0.0)
        return rewards

    return score_reward_func


def build_dataset(json_path: str, processor) -> Dataset:
    with open(json_path, "r", encoding="utf-8") as f:
        raw = json.load(f)

    rows = []
    for item in raw:
        conv = [
            {
                "role": "user",
                "content": [
                    {"type": "image"},
                    {"type": "text", "text": IQA_PROMPT},
                ],
            }
        ]
        prompt_str = processor.apply_chat_template(
            conv, tokenize=False, add_generation_prompt=True
        )
        rows.append({
            "prompt": prompt_str,
            "image": item["image_path"],
            "mos": float(item["mos"]),
        })

    ds = Dataset.from_list(rows)
    ds = ds.cast_column("image", HFImage())
    return ds


def main():
    parser = argparse.ArgumentParser()
    parser.add_argument("--model_path", type=str, required=True)
    parser.add_argument("--train_json", type=str, required=True)
    parser.add_argument("--output_dir", type=str, required=True)
    parser.add_argument("--ds_config", type=str, default=None)
    parser.add_argument("--max_steps", type=int, default=180)
    parser.add_argument("--num_generations", type=int, default=4)
    parser.add_argument("--max_pixels", type=int, default=384 * 384)
    parser.add_argument("--epsilon", type=float, default=0.35)
    parser.add_argument("--lr", type=float, default=1e-5)
    parser.add_argument("--report_to", type=str, default="tensorboard")
    args = parser.parse_args()

    processor = AutoProcessor.from_pretrained(
        args.model_path, min_pixels=128 * 128, max_pixels=args.max_pixels
    )
    train_dataset = build_dataset(args.train_json, processor)

    model = Qwen2_5_VLForConditionalGeneration.from_pretrained(
        args.model_path,
        torch_dtype=torch.bfloat16,
        attn_implementation="sdpa",
    )

    peft_config = LoraConfig(
        r=16,
        lora_alpha=32,
        target_modules=["q_proj", "k_proj", "v_proj", "o_proj", "gate_proj", "up_proj", "down_proj"],
        lora_dropout=0.05,
        bias="none",
        task_type="CAUSAL_LM",
    )

    grpo_config = GRPOConfig(
        output_dir=args.output_dir,
        learning_rate=args.lr,
        lr_scheduler_type="cosine",
        warmup_ratio=0.05,
        max_steps=args.max_steps,
        per_device_train_batch_size=1,
        gradient_accumulation_steps=2,
        num_generations=args.num_generations,
        max_prompt_length=1024,
        max_completion_length=256,
        temperature=0.9,
        beta=0.04,
        bf16=True,
        gradient_checkpointing=True,
        gradient_checkpointing_kwargs={"use_reentrant": False},
        logging_steps=5,
        save_steps=60,
        save_total_limit=3,
        deepspeed=args.ds_config,
        report_to=args.report_to,
        logging_dir=os.path.join(args.output_dir, "tb_logs"),
        remove_unused_columns=False,
    )

    trainer = GRPOTrainer(
        model=model,
        processing_class=processor,
        reward_funcs=[format_reward_func, make_score_reward_func(args.epsilon)],
        args=grpo_config,
        train_dataset=train_dataset,
        peft_config=peft_config,
    )

    trainer.train()
    trainer.save_model(args.output_dir)
    processor.save_pretrained(args.output_dir)
    print(f"训练完成，LoRA 权重已保存至: {args.output_dir}")


if __name__ == "__main__":
    main()
```

### 4.4 启动 8 卡 GRPO 训练

先做 5 步快速冒烟测试（确认不报错、不 OOM，约 1 分钟），再跑正式 180 steps：

```bash
# 1) 5 步冒烟测试
accelerate launch --num_processes 8 \
    ~/qinsight_demo/scripts/train_grpo_demo.py \
    --model_path ~/qinsight_demo/models/Qwen2.5-VL-3B-Instruct \
    --train_json ~/qinsight_demo/data/processed/train_koniq_1k.json \
    --output_dir ~/qinsight_demo/outputs/grpo_smoke \
    --ds_config ~/qinsight_demo/scripts/ds_zero2.json \
    --max_steps 5

# 2) 冒烟通过后，启动正式 180 steps 训练（用 nohup/tmux 防止断网中断）
nohup accelerate launch --num_processes 8 \
    ~/qinsight_demo/scripts/train_grpo_demo.py \
    --model_path ~/qinsight_demo/models/Qwen2.5-VL-3B-Instruct \
    --train_json ~/qinsight_demo/data/processed/train_koniq_1k.json \
    --output_dir ~/qinsight_demo/outputs/qinsight_3b_lora_180steps \
    --ds_config ~/qinsight_demo/scripts/ds_zero2.json \
    --max_steps 180 \
    > ~/qinsight_demo/logs/train_grpo.log 2>&1 &

# 实时查看日志与显卡显存
tail -f ~/qinsight_demo/logs/train_grpo.log
watch -n 2 nvidia-smi
```

### 4.5 训练过程必看 4 条指标曲线

| 指标 | 正常预期走势 | 异常排查方向 |
| :--- | :--- | :--- |
| `rewards/format_reward_func` | 前 20–40 步迅速升至 `0.95 ~ 1.0` | 若一直低于 0.5，检查 Prompt 格式或调低 `temperature` 至 `0.7` |
| `rewards/score_reward_func` | 随步数从 ~0.2 震荡上升到 ~0.4–0.6+ | 若一直为 0，放宽 `--epsilon` 到 `0.5` 或检查 MOS 范围是否映射到了 `[1, 5]` |
| `completion_length` | 稳定在 `80 ~ 180` tokens 之间 | 若突然掉到 `<20` tokens，说明发生长度坍缩，可检查正则与奖励平衡 |
| `kl` | 缓慢温和上升（`< 0.1`） | 若飙升（`> 0.5`），调大 `beta`（如 `0.08`）或调小 `--lr` 到 `5e-6` |

---

## 5. 阶段五：训练后评测、对照与 Case 分析（3:15 – 4:00）

### 5.1 运行 LoRA 训练后评测

```bash
# 域内评测: KonIQ-300
bash ~/qinsight_demo/scripts/run_eval_8gpu.sh \
    ~/qinsight_demo/models/Qwen2.5-VL-3B-Instruct \
    ~/qinsight_demo/data/processed/test_koniq_300.json \
    ~/qinsight_demo/outputs/grpo_koniq.jsonl \
    ~/qinsight_demo/outputs/qinsight_3b_lora_180steps

# 跨域评测: LIVE-C
bash ~/qinsight_demo/scripts/run_eval_8gpu.sh \
    ~/qinsight_demo/models/Qwen2.5-VL-3B-Instruct \
    ~/qinsight_demo/data/processed/test_livec.json \
    ~/qinsight_demo/outputs/grpo_livec.jsonl \
    ~/qinsight_demo/outputs/qinsight_3b_lora_180steps
```

### 5.2 填写实验对比记录表

| 实验组 | 训练数据 | KonIQ-300 (域内) SRCC / PLCC / MAE | LIVE-C (跨域) SRCC / PLCC / MAE | 格式合法率 |
| :--- | :---: | :---: | :---: | :---: |
| `Qwen2.5-VL-3B` (Zero-shot) | 无 | | | |
| `Qwen2.5-VL-3B + GRPO` (180 steps) | KonIQ-1K | | | |

### 5.3 `<think>` 推理变化定性分析脚本 `compare_cases.py`

创建 `~/qinsight_demo/scripts/compare_cases.py`，自动找出 **Zero-shot 误差大、GRPO 明显纠偏** 的样本并打印前后推理过程：

```python
import json
import sys

def load_map(path):
    data = {}
    with open(path, "r", encoding="utf-8") as f:
        for line in f:
            row = json.loads(line)
            data[row["image_path"]] = row
    return data

zs = load_map(sys.argv[1])
grpo = load_map(sys.argv[2])

diffs = []
for k, g_row in grpo.items():
    z_row = zs.get(k)
    if not z_row or z_row["pred"] is None or g_row["pred"] is None:
        continue
    gt = g_row["mos"]
    err_z = abs(z_row["pred"] - gt)
    err_g = abs(g_row["pred"] - gt)
    diffs.append((err_z - err_g, k, gt, z_row, g_row))

diffs.sort(reverse=True, key=lambda x: x[0])

for i, (gain, path, gt, z_row, g_row) in enumerate(diffs[:5], 1):
    print("=" * 80)
    print(f"[Case {i}] {path}")
    print(f"GT MOS: {gt:.3f} | Zero-shot: {z_row['pred']:.3f} | GRPO: {g_row['pred']:.3f} | Gain: +{gain:.3f}")
    print("--- Zero-shot 输出 ---")
    print(z_row["response"].strip())
    print("--- GRPO 输出 ---")
    print(g_row["response"].strip())
```

运行查看 Top-5 改进样本（尤其推荐看跨域集 `LIVE-C`）：

```bash
python ~/qinsight_demo/scripts/compare_cases.py \
    ~/qinsight_demo/outputs/zeroshot_livec.jsonl \
    ~/qinsight_demo/outputs/grpo_livec.jsonl
```

---

## 6. 常见报错急救手册

| 报错 / 现象 | 原因 | 1 分钟解决方式 |
| :--- | :--- | :--- |
| `CUDA out of memory` | 图像分辨率或采样数超出 24GB | 依次调小 `--max_pixels $((256*256))`、改 `--num_generations 2`、确认 `gradient_checkpointing=True` |
| `GRPOTrainer.__init__() got unexpected keyword argument 'processing_class'` | `trl` 版本偏旧（`<0.14`） | 执行 `pip install -U "trl>=0.16.0"` |
| `ValueError: reward_funcs ...` 或 `mos` 未传入奖励函数 | 旧版 TRL 未透传额外列 | 升级 `trl>=0.16.0`，确保 `GRPOConfig(..., remove_unused_columns=False)` |
| `flash_attn` 导入报错 / ABI 不匹配 | 编译环境与 Torch 不一致 | 保持脚本中的 `attn_implementation="sdpa"`，不要切到 `flash_attention_2` |
| 训练前 50 步 `score_reward` 全 0 | 标准差/组内优势全 0 导致梯度为 0 | 检查 `train_koniq_1k.json` 的 `mos` 是否在 `[1, 5]`；暂时放宽 `--epsilon 0.5` |

---

## 7. 半天跑通后的下一步升级路线

当你拿到上述对照表和 Case 输出、对 RL-IQA 建立清晰手感后，可以按以下顺序无缝深化：

1. **升级到论文原版基座与全量数据**：将 `--model_path` 换为 `Qwen/Qwen2.5-VL-7B-Instruct`（继续用 `LoRA + ZeRO-2` 在 8×3090 上完全能跑，只需把 `max_pixels` 保持 `384*384` 或 `512*512`），训练集扩至全量 KonIQ / Data-DeQA-Score。
2. **补全多任务奖励（对标 `bytedance/Q-Insight` 源码）**：
   - 将训练脚本接入官方仓库 `~/qinsight_demo/Q-Insight/src/open-r1-multimodal`；
   - 加入 **失真感知任务（Degradation Perception）** 与 **多图成对比较（Zero-shot Comparison）**，观察多任务协同对跨域泛化的提升。
3. **对比 SFT 基线**：用同一批 `train_koniq_1k.json` 做纯数值/等级 SFT（如 Q-Align 范式），在 LIVE-C / SPAQ / AGIQA-3K 上亲手验证 **“RL 推理 vs SFT 记忆”** 在跨域泛化上的差距。
