---
type: Experience
kind: fix
id: qwen3-4b/4b/atlas-900-a3-ascend-910c/inference/npu-side/hbm-residual-process-cleanup
title: Qwen3-4B 残留 vllm 进程占 HBM 致 Engine core initialization failed 被误判配置错误，实验前清进程归零
summary: A3 双 die 上 Qwen3-4B 异常退出后残留 vllm 进程持有 HBM，容器 PID1 为 sleep infinity 不回收孤儿，再启动报 Engine core initialization failed 易误判为配置不支持；实验前置 kill_npu.sh 按名 pkill 并用 npu-smi info -t proc-mem 取占卡 PID 逐个 kill 直至两 die HBM 占用归零、确认 No process in device 后启动正常，后续实验未再复现该错误。
model: qwen3-4b
version: 4b
target: atlas-900-a3-ascend-910c
stage: inference
side: npu-side
category: environment
status: verified
tags: [hbm, residual-process, zombie, npu-smi, proc-mem, init-failed, vllm-ascend, qwen3]
stack_npu: Atlas 900 A3 / Ascend 910C 单卡双 die（Ascend910_939x）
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

- Qwen3-4B 在 A3 单卡双 die 容器内反复起停做调优实验。
- 触发条件：上一次实验异常退出，残留 vllm 进程仍持有设备 HBM。再启动报 `Engine core initialization failed`，容易被误判为“配置不支持/初始化失败”。

## Analysis

- 容器 PID 1 为 `sleep infinity`，不回收孤儿/僵尸进程；残留进程持有的 HBM 不释放，新引擎初始化申请设备内存失败。
- 已排除假设：草稿权重损坏、k 值过大、真 HBM 不足（清进程后即恢复）、--disable-log-requests 干扰（移除后仍复现）。

## Change

- 实验前置清理脚本 `kill_npu.sh`：按进程名 pkill，循环 `npu-smi info -t proc-mem -i <card> -c <die>` 取占卡 PID 逐个 kill，直至两 die HBM 占用归零；收尾确认 `No process in device` 再启动。

```bash
npu-smi info -t proc-mem -i 4 -c 0   # 取占卡进程
npu-smi info -t proc-mem -i 4 -c 1
# 逐个 kill 占卡 PID 后复查，直至 HBM 归零、No process in device
```

## Verification

- 原始贡献者实测。清进程后后续实验未再出现 Engine core initialization failed；收尾 HBM 归零、`No process in device`。
- 正确性：不涉及权重/输出，无精度风险。

## Limits

- kill 不 reap 僵尸，长期运行僵尸仍累积（不影响设备），需改 PID1 或重启容器根治。
- 卡索引/die 号与 HBM 阈值是环境特化参数，须参数化；清理范围限定指定 die，勿动他人服务。容器形态特定。