# Prefill vs Decode

LLM inference is two workloads on one GPU. One is limited by compute, the other by memory.

![Cover](images/cover.png)

*Level 1: Modern LLM Training · Part 3 of 11 · [All parts](../README.md)*

---

## The big idea

Prefill reads the whole prompt at once and is limited by compute. Decode writes one token at a time, rereading all the weights and cache each time, so it's limited by memory bandwidth. Good serving systems schedule the two so neither blocks the other.

---

## Two workloads in one

![Prefill and decode](images/two-phases.png)

Serving a language model is two jobs sharing one GPU, and they want opposite things from it.

**Prefill** reads the whole prompt in one pass. It runs big matrix multiplies and writes the KV cache for every prompt token. It's compute-bound and likes large batches. **Decode** then writes the reply one token at a time. Each token needs a full pass that rereads all the weights and the whole KV cache. It's bandwidth-bound.

Making one faster often makes the other worse, so you first need to know which one your traffic spends its time in.

![Math per byte, decode vs prefill](images/math-per-byte.png)

The difference comes down to arithmetic intensity.

For a 70B model in FP16, one decode token does about 2 × 70B = 140 GFLOPs and must read 140 GB of weights. That's about 1 FLOP per byte. A 4K-token prefill reads the same 140 GB once but does 4,096 times the math, about 4,096 FLOPs per byte.

The A100's ridge point is 156. Decode sits far to the left of it, prefill far to the right. Prefill spreads the cost of reading the weights across every prompt token. Decode can't.

---

## Why decode is slow

![Why decode leaves the GPU idle](images/decode-idle.png)

In decode, the math finishes almost at once. The GPU spends the rest of the step waiting for memory.

With 300 TFLOP/s, the 140 GFLOPs for one token take about 0.47 ms. Streaming 140 GB of weights at 2 TB/s takes about 70 ms. So the math units are busy for well under 1% of each step.

No faster kernel fixes that, because the kernel isn't the limit. Moving fewer bytes, or using each byte for more work, does.

![Batching decode across users](images/batch-decode.png)

The main way to use the GPU better during decode is to serve many users in the same pass.

The weights are read once per step no matter how many sequences share it. With 32 sequences, the math grows to about 15 ms while the 70 ms of weight reading stays the same, so the GPU goes from under 1% busy to about 21%. Each sequence also reads its own KV cache, which this simple sum leaves out.

That's why servers like vLLM batch decode steps across many requests continuously.

![Time to first token and tokens per second](images/ttft-and-tps.png)

Users feel two numbers. Each phase sets one of them.

Time to first token is how long before the answer starts. Prefill sets it, so it depends on compute and prompt length. Tokens per second is how fast the answer streams. Decode sets it, so it depends on memory bandwidth.

A chatbot with short prompts and long answers lives on tokens per second. A document Q&A tool with long prompts and short answers lives on time to first token. If 80% of your answers are under 50 tokens, focus on time to first token and keep prefills from blocking each other.

---

## Scheduling both

![Chunked prefill](images/chunked-prefill.png)

A long prompt can block everyone else. Chunked prefill splits it into pieces and lets other users' decode steps run in between.

In the top row, an 8K prompt is prefilled in one 80 ms block, and every other user's stream stalls until it's done. In the bottom row, the same prompt is split into four 2K chunks of about 20 ms each. Between chunks, the purple slots let other requests keep generating.

The scheduler decides how many prefill and decode tokens to put in each step. Too much prefill starves the streams. Too much decode makes new requests wait.

![Batching strategies](images/batching-strategies.png)

Four ways to batch, each with its own trade-off.

Static batching is simple and fine for offline jobs, but short requests wait for long ones. Continuous batching adds and removes requests every step, which suits live serving. Prefill-heavy batching groups many prompts, which suits retrieval-heavy workloads. Most production servers, such as vLLM and TensorRT-LLM, use continuous batching with chunked prefill.

![How large deployments split the work](images/production-patterns.png)

Large deployments use a few more tricks, all built on the same split.

**Separate pools:** some GPUs only prefill and hand the cache to others that only decode. **Speculative decoding:** a small draft model proposes a few tokens and the big model checks them all in one pass, which is cheap because decode is bandwidth-bound. **Prompt caching:** a shared system prompt is prefilled once and its cache reused. **Lower precision for decode:** INT8 or INT4 weights halve or quarter the bytes read per token.

If a system shows 95% GPU use in prefill and 5% in decode, the two biggest levers are bigger decode batches and fewer bytes per token.

---

## Summary

- Prefill is compute-bound. Decode is memory-bandwidth-bound.
- A 70B decode step does about 1 FLOP per byte. A 4K prefill does about 4,096.
- Batching many sequences is the main way to keep the GPU busy during decode.
- Prefill sets time to first token. Decode sets tokens per second.
- Chunked prefill with continuous batching keeps long prompts from blocking everyone else.

---

**Previous:** [Part 2: The KV Cache Trap](../02-the-kv-cache-trap/README.md) · **Next:** [Part 4: Long Context Pathologies](../04-long-context-pathologies/README.md) · [All parts](../README.md)
