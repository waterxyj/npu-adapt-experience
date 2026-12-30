---
type: Experience
kind: fix
id: qwen3-4b/4b/atlas-900-a3-ascend-910c/inference/npu-side/msprof-foreground-and-manual-export
title: Qwen3-4B msprof 包后台拉起的 vllm 提前退出报 Failed to find profiling data，前台运行加手动导出
summary: A3 上用 start_server.sh 后台拉起 vllm 再包 msprof 时 msprof 随 bash 提前退出报 Failed to find profiling data，且 msprof 靠进程正常退出触发导出 kill -9 后无产物；改 vllm 前台跑在 msprof 下（--task-time=l1 --ai-core=on --ascendcl=off --runtime-api=off --storage-limit=4096MB），收尾 pkill -TERM 并 wait，被强杀时手动 msprof --export=on 后成功采得 die8 29.9 万/die9 31.3 万条算子记录、60 类算子全可见，采集期 P99 287.83 vs 无 profiling 291.90ms 开销 1.4%。
model: qwen3-4b
version: 4b
target: atlas-900-a3-ascend-910c
stage: inference
side: npu-side
category: environment
status: verified
tags: [msprof, profiling, foreground, export, cann, vllm-ascend, qwen3]
stack_npu: Atlas 900 A3 / Ascend 910C 单卡双 die（Ascend910_9392）
stack_os: unknown
stack_python: "3.12.16"
stack_cann: "9.2.1"
stack_driver: "25.2.1"
stack_torch: "2.10.0+cpu"
stack_torch_npu: "2.10.0.post7"
stack_framework: vllm-ascend 0.30.0 + vLLM 0.30.0+empty
updated: 2026-12-30
---

## Context

- 在 A3 上对 Qwen3-4B vllm 服务做算子级 profiling 以定位瓶颈。
- 触发条件：用 `start_server.sh` 后台拉起 vllm，再用 msprof 包住该 bash。msprof 随 bash 提前退出，报 `Failed to find profiling data`；msprof 靠被包进程正常退出触发导出，`kill -9` 后无产物。

## Analysis

- msprof 需要被 profiling 的进程在前台正常退出才会收尾导出；后台拉起使 msprof 父 bash 先退出，采集窗口提前结束。
- 强杀（kill -9）跳过正常退出路径，自动导出不触发，需手动补导出。

## Change

```bash
msprof --task-time=l1 --ai-core=on --ascendcl=off --runtime-api=off --storage-limit=4096MB \
  vllm serve <MODEL_PATH> ...        # vllm 前台跑在 msprof 下
# 收尾：
pkill -TERM -f "vllm [s]erve"; wait
# 被强杀时手动补导出：
msprof --export=on --output=<PROF_DIR>/PROF_* --type=text --summary-format=csv
```

## Verification

- 原始贡献者实测。改后成功采得 die8 29.9 万 / die9 31.3 万条算子记录，60 类算子全可见。
- 采集开销可接受：采集期 P99 E2E 287.83ms vs 无 profiling 291.90ms（开销 1.4%），结论可用。

## Limits

- CANN 9.2.1 msprof 特定，其它版本未验证。
- profiler 绝对值有失真（设备占空比等），算子占比可用于归因，绝对耗时不可尽信。