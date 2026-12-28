### Prasad Khake

I build systems that run on real hardware, from ESP32 boards to LLM inference, and measure whether they actually work. I designed and shipped [paperd.ink](https://www.paperd.ink), contribute to vLLM, Apple MLX, Qdrant and Apache Arrow, and build production LLM pipelines and healthcare software.

**KV Cache Reality Lab** — [kv-cache-tax](https://github.com/robertlangdonn/kv-cache-tax): one model, one harness, M3 versus NVIDIA L4.

- [The KV-cache tax](https://prasadkhake.com/blog/kv-cache-tax-m3-vs-l4) — the cost of long context, including measured thermal throttling on fanless Apple Silicon.
- [The eviction tax](https://prasadkhake.com/blog/kv-cache-eviction-tax) — a rotating KV window saved 36% of memory, but recall fell from 5/5 to 0/5 when context crossed the window.
- [KV quantization: 4× slower on my Mac, 28% faster on an L4](https://prasadkhake.com/blog/kv-quantization-m3-vs-l4) — the same setting produced opposite results on different hardware and implementations.
- Results use medians of interleaved passes. Raw data and rental runbooks are in the repository.

**Inference cost engineering**

- [A measured audit of Llama-3.1-8B on a rented L4](https://prasadkhake.com/blog/inference-audit-8b-rag) — FP8 reduced cost from $1.00 to $0.36 per million output tokens. The other tested changes added nothing on top.

**Open source** (as robertlangdonn)

Nine merged pull requests:

- **apache/arrow-rs:** [#12951](https://github.com/apache/arrow-rs/pull/12951) — `can_cast_types` no longer approves struct casts that `cast` can't do when the fields are in a different order.
- **qdrant/qdrant:** [#12400](https://github.com/qdrant/qdrant/pull/12400) — geo searches no longer miss stored points at the north pole.
- **vllm-project/llm-compressor:** [#2938](https://github.com/vllm-project/llm-compressor/pull/2938) — Cohere2MoE AWQ and SmoothQuant mappings, plus DeepseekV2 AWQ; [#3072](https://github.com/vllm-project/llm-compressor/pull/3072) — Glm4MoeLite SmoothQuant mapping; [#3073](https://github.com/vllm-project/llm-compressor/pull/3073) — Nanbeige SmoothQuant mapping.
- **ScrollPrize/villa:** [#1177](https://github.com/ScrollPrize/villa/pull/1177) — zarr 3 multiscale read fix; [#1373](https://github.com/ScrollPrize/villa/pull/1373) — opt-in chunk cache. This work won a $1,000 [Vesuvius Challenge](https://scrollprize.org) Progress Prize.
- **ml-explore/mlx-lm:** [#1349](https://github.com/ml-explore/mlx-lm/pull/1349) — Gemma 4 unified checkpoint loading.
- **vllm-project/vllm-metal:** [#382](https://github.com/vllm-project/vllm-metal/pull/382).

In review:

- [vllm #49050](https://github.com/vllm-project/vllm/pull/49050) — measured FP8 KV-cache performance documentation backed by the KV Cache Reality Lab data.
- [vllm #53299](https://github.com/vllm-project/vllm/pull/53299) — documentation for roughly 15 previously undocumented `kv_cache_dtype` values, including TurboQuant, per-token-head, NVFP4 and MXFP4 MLA formats.
- [mlx-lm #1329](https://github.com/ml-explore/mlx-lm/pull/1329) — approved tekken-v13 detokenizer root-cause fix; [writeup](https://prasadkhake.com/blog/mlx-tekken-detokenizer).
- [mlx-lm #1552](https://github.com/ml-explore/mlx-lm/pull/1552) — fixes attention-sink eviction in the DeepSeek-V3.2 and GLM sparse-attention decode indexer and sparse-prefill path; independently confirmed on GLM-5.2 by another user.
- [llm-compressor #3074](https://github.com/vllm-project/llm-compressor/pull/3074) — Whisper AWQ mapping.

**Latest writing:** [DeepSeek-V3.2's sparse attention forgets its attention sinks — and the fix broke once already](https://prasadkhake.com/blog/deepseek-sparse-attention-sinks)

**From scratch, honestly benchmarked**

- [mlx-metal-kernels](https://github.com/robertlangdonn/mlx-metal-kernels) — GPU kernels for LLM inference written from scratch in Metal on an M3; five verified rungs.
- [ondevice-bench](https://github.com/robertlangdonn/ondevice-bench) — execution-checked local-LLM benchmarks, including [three bugs in my own benchmark](https://prasadkhake.com/blog/benchmark-bugs-that-inflated-my-scores).
- [lora-toolcalls](https://github.com/robertlangdonn/lora-toolcalls) — LoRA tool-calling fine-tuning on a MacBook, with the adapter’s inference cost measured.

Professionally: production LLM pipelines (output quality gates, hallucination catching, idempotent webhook-driven retries) and end-to-end automation architecture. Previously: [paperd.ink](https://www.paperd.ink), an open-source ESP32 e-paper board used by makers across 20+ countries, and [vcfkit](https://vcfkit.dev), a Rust genomics CLI 4× faster than bcftools.

Writing at **[prasadkhake.com](https://prasadkhake.com)** · **[On Device](https://ondevice.substack.com)**

📫 prasadkhake@gmail.com · [LinkedIn](https://linkedin.com/in/prasadkhake)