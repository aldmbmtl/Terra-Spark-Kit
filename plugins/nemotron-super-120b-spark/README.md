# nemotron-super-120b-spark

Pre-configured **NVIDIA Nemotron 3.5 Super VL 120B-A12B** (NVFP4) multimodal inference server for the DGX Spark —
a plain **vLLM** StatefulSet running vLLM **latest** with modelopt_mixed quantization, the exact
configuration NVIDIA published for DGX Spark.

## Model Information

- **Hugging Face ID**: `nvidia/NVIDIA-Nemotron-3.5-Super-VL-120B-A12B-NVFP4`
- **Architecture**: NemotronH_Omni_Reasoning_V3 (Mamba-2 hybrid + MoE, 88 layers: 40 mamba + 40 moe + 8 attention)
- **Quantization**: modelopt_mixed (8-bit weights + 4-bit groupwise experts)
- **Total parameters**: ~65.7B effective (mixed precision)
- **License**: `other` (openmdw-1.1) — research-only, not Apache-2.0
- **Pipeline**: image-text-to-text (multimodal; vision as untested in this kit)
- **Gated**: No — HF token not required but available for private repos

## Why vLLM latest (unpinned)

This model uses modelopt_mixed quantization which is compatible with the latest vLLM image.
The `latest` tag allows access to updated parsers and optimizations as vLLM evolves.

## Configuration (locked)

| Setting | Value |
|---------|-------|
| Model | `nvidia/NVIDIA-Nemotron-3.5-Super-VL-120B-A12B-NVFP4` |
| Image | `vllm/vllm-openai:latest` |
| Context | 131072 tokens (locked) |
| Concurrency | 2 sequences (locked — fits 117.5Gi node budget) |
| GPU | 1 × `nvidia.com/gpu`, runtime class `nvidia` |
| Memory limit | 88Gi (container OOM, never host) — footprint ~70GB (weights + KV + overhead) |
| CPU | 2 cores (request = limit, Guaranteed QoS) |

Ingress: `/{{ .Release.Namespace }}/<name>` prefix, routed through an in-pod **nginx sidecar** that strips the prefix
before proxying to vLLM (`:8000`).

Config source: NVIDIA vLLM blog and modelopt quantization documentation.
**Hardware validation pending** — no GB10 in CI.

## Fields

- `gpu_memory_utilization` (default `0.55` — ceiling sized to the ~70GB CUDA footprint containing weights + KV cache + overhead).
- `served_model_name` (default `model`) — the model string clients send in API requests
  (the OpenAI-compatible `model` field). Standardized across all kit workloads.

- **Resources**: `cpu` and `memory` request = limit (Guaranteed QoS). Defaults 2 CPU / 88Gi.
  Guaranteed reserves the full request — 88Gi + 88Gi exceeds 117.5Gi allocatable, so the node
  fits one large model at a time (second pod stays Pending until the first is deleted).
- `hf_token` (optional) — HuggingFace access token (for gated checkpoints or private repos).
- `storage_class` (required) / `storage_size` (default 100Gi) — model cache volume. `local-path` recommended.

## Prerequisites

- `nvidia-gpu-operator` plugin from the official catalog (device plugin + nvidia runtime class), driver ≥ 580.
- First launch downloads the NVFP4 + modelopt checkpoints into the model volume.
- License: This model uses `other` (openmdw-1.1) license — review compliance before use.
