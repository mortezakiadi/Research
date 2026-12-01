# The KV Cache Trap

Why the KV cache, not the weights, often decides how many users a model can serve, and why that's set at training time.

![Cover](images/cover.png)

*Level 1: Modern LLM Training · Part 2 of 11 · [All parts](../README.md)*

---

## The big idea

Every generated token has to read the keys and values of every earlier token, so they are cached. The cache grows with batch, context, layers and KV heads. The last two are fixed when training starts, so serving costs are partly locked in before the model exists.

---

## The formula

![The KV cache formula](images/kv-formula.png)

During generation, the model keeps the keys and values of every earlier token so it doesn't have to recompute them. That store is the KV cache, and its size is one multiplication.

KV memory = batch × sequence length × layers × 2 × KV heads × head dimension × bytes per number. The 2 is there because both keys and values are stored.

The orange terms can change at deploy time: how many users, how long a context, what precision. The purple terms are part of the architecture. Once training starts they're fixed. Pick them badly and no serving trick can fully save you.

![Llama 2 7B, worked through](images/llama-7b-walk.png)

Here is the formula for a real model, one line at a time.

Llama 2 7B has 32 layers and 32 KV heads of size 128, stored in FP16. For one sequence of 4,096 tokens, the keys for one layer take 4,096 × 32 × 128 × 2 bytes ≈ 33.6 MB, and the values take the same. That's about 67 MB per layer, and about 2.15 GB across all 32 layers.

Every term scales it in a straight line. Double the context, double the cache. Double the batch, double it again. Cut the KV heads by 4 with GQA, and it shrinks by 4.

---

## What it costs you

![How many users fit](images/how-many-users.png)

The KV cache decides how many requests a GPU can serve at once.

On a 40 GB A100, the 7B model's FP16 weights take 14 GB, leaving 26 GB. With 32 KV heads each 4K sequence needs 2.15 GB, so about 12 fit (ignoring activations and overhead). With 8 KV heads it's 0.54 GB each, and about 48 fit.

Same model size, same GPU, four times the users. That's why the number of KV heads is really a business decision.

![Where the 80 GB goes](images/where-80gb-goes.png)

On an 80 GB card, the weights are fixed. Everything left over is room for the KV cache.

For one 4K sequence, the 7B model uses 14 GB for weights, about 2.15 GB for the cache and about 0.5 GB for the current token's activations. Roughly 63 GB is free.

Every extra user and every extra token takes a slice of that free space. When it runs out, the server must turn requests away or crash.

![Long context is a memory problem](images/long-context-memory.png)

Attention's quadratic compute gets most of the attention. For serving, the KV cache's straight-line memory growth is often the real limit.

For one sequence, the 7B model with 32 KV heads needs about 2.1 GB at 4K, 17 GB at 32K, 69 GB at 128K and 550 GB at 1M tokens. A 70B model with only 8 KV heads and 80 layers needs about 0.62× as much: 1.3 GB, 10.7 GB, 43 GB and 344 GB.

The bigger model needs a smaller cache, because of GQA. [Part 9](../09-grouped-query-attention/README.md) explains how that works.

---

## Managing it

![Four ways to manage the cache](images/manage-the-cache.png)

When the cache won't fit, production systems reach for one of four tools.

**Sliding window:** keep only the last N tokens, so memory stays bounded, but the model can't see further back. Mistral 7B uses this. **Attention sinks:** always keep the first few tokens as well as the recent ones, because models lean heavily on them. **INT8 cache:** store keys and values in 1 byte instead of 2, which halves the cache with little quality loss if calibrated per layer. **PagedAttention:** split the cache into fixed blocks, like an operating system's virtual memory, so little space is wasted. vLLM introduced it.

![Diagnose an OOM at batch 16](images/diagnose-oom.png)

A worked diagnosis. A model runs at batch 8 on an 80 GB GPU but runs out of memory at batch 16.

Each sequence's KV cache is 4 GB. At batch 8 that's 32 GB plus 14 GB of weights, 46 GB in total. At batch 16 it's 64 GB plus 14, 78 GB, and activations and memory fragmentation take the last few GB.

The first fix is to cap the batch around 12. If you need more users, quantize the cache to INT8 to bring each sequence to about 2 GB. Longer term, a model with fewer KV heads changes the math.

![Static vs continuous batching](images/continuous-batching.png)

Requests finish at different times. How you refill the batch decides how much of the GPU you actually use.

With static batching, the batch runs until its longest request finishes. Short requests leave their slots idle, the red dashed bars. With continuous batching, a slot that finishes takes a new request straight away. The green bars are new requests moving into freed slots.

Other everyday tricks: prompt caching shares the KV cache of a common prefix, like a system prompt, across requests. Speculative decoding drafts several tokens and checks them in one pass.

---

## Summary

- KV memory = batch × seq × layers × 2 × KV heads × head dim × bytes.
- Llama 2 7B at 4K tokens: about 2.15 GB per sequence in FP16.
- Layers, KV heads and head size are fixed at training time. Batch, context and precision aren't.
- Long context is mostly a memory problem: the cache grows in a straight line with tokens.
- Sliding windows, sinks, INT8 caches and paging manage the cache. GQA shrinks it at the source.

---

**Previous:** [Part 1: Attention as Routing](../01-attention-as-routing/README.md) · **Next:** [Part 3: Prefill vs Decode](../03-prefill-vs-decode/README.md) · [All parts](../README.md)
