# LLM GPU Sizing Tool

Estimate VRAM, KV cache, and fleet size for LLM inference. Auto-fetches model architecture from HuggingFace.

**Live tool: [gymnatics.github.io/gpu-sizing-tool](https://gymnatics.github.io/gpu-sizing-tool/)**

## Features

- **Auto-fetch** model config from any HuggingFace repo (params, layers, KV heads, head dim, MoE, hybrid architectures)
- **Hybrid architecture support** for models with mixed layer types (full attention, sliding window, linear attention) — e.g. Qwen3.5/3.6
- **MoE support** with total/active param distinction and expert count
- **KV cache sizing** with configurable precision (FP8/FP16), prefix caching, and PagedAttention packing efficiency
- **Bandwidth-limited mode** — realistic estimate accounting for HBM bandwidth, not just memory capacity
- **Context sweep table** showing fleet size across 2K–128K context lengths
- **Step-by-step calculation** with full math breakdown
- **Export** to Markdown or CSV

## Supported GPUs

L4, L40S, A100 (40/80 GB), H100, H200, B200, B300, MI300X, MI325X, or custom VRAM.

## Usage

1. Open the [live tool](https://gymnatics.github.io/gpu-sizing-tool/)
2. Paste a HuggingFace repo (e.g. `Qwen/Qwen3.6-27B`) and click **Fetch**
3. Set GPU type, context window, TP, and target concurrent users
4. Toggle **Realistic (bandwidth-limited)** for production estimates
5. Click **Export Markdown** to save the sizing report

## License

MIT
