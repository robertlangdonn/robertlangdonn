### Prasad Khake

I build systems that run on real hardware, from ESP32 boards to LLM inference, and measure whether they work.

I take full-time roles and consulting work in AI systems, embedded hardware and full-stack products. Write to me at [prasadkhake@gmail.com](mailto:prasadkhake@gmail.com).

**Highlights**

- **Cut LLM serving cost by 64%.** Llama 3.1 8B on a rented NVIDIA L4 went from $1.00 to $0.36 per million output tokens at full load. [How I did it](https://prasadkhake.com/blog/inference-audit-8b-rag)
- **Designed and shipped [paperd.ink](https://www.paperd.ink),** an open-source ESP32 e-paper board used by makers in more than 20 countries.
- **Won a $1,000 [Vesuvius Challenge](https://scrollprize.org) prize** for repairing the Python library that reads scans of the Herculaneum scrolls. [What was broken](https://prasadkhake.com/blog/vesuvius-zarr-progress-prize)
- **Built [vcfkit](https://github.com/robertlangdonn/vcfkit),** a Rust tool that filters genome data about 4 times faster than bcftools, the standard tool.

**Bugs I've fixed**

- **Qdrant:** a point stored at the north pole vanished from search results. [#12400](https://github.com/qdrant/qdrant/pull/12400)
- **Apache Arrow:** a check approved data conversions that then failed. [#12951](https://github.com/apache/arrow-rs/pull/12951)
- **Apple MLX LM:** Gemma 4 unified models would not load. [#1349](https://github.com/ml-explore/mlx-lm/pull/1349)
- **vLLM's LLM Compressor:** SmoothQuant silently skipped the attention layers in GLM-4.7-Flash. [#3072](https://github.com/vllm-project/llm-compressor/pull/3072)

[See every merged pull request](https://github.com/search?q=is%3Apr+author%3Arobertlangdonn+is%3Amerged+-user%3Arobertlangdonn&type=pullrequests)

**What I found when I measured**

- [Compressing the KV cache made my Mac 4 times slower and an NVIDIA L4 up to 28% faster.](https://prasadkhake.com/blog/kv-quantization-m3-vs-l4)
- [I capped a model's memory to save 36%. It forgot all five facts I had given it.](https://prasadkhake.com/blog/kv-cache-eviction-tax)
- [My own benchmark had three bugs. One marked 7! = 5040 as wrong.](https://prasadkhake.com/blog/benchmark-bugs-that-inflated-my-scores)

[prasadkhake.com](https://prasadkhake.com) · [LinkedIn](https://linkedin.com/in/prasadkhake)
