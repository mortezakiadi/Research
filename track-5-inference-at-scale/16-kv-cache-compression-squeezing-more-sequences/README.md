# KV Cache Compression: Squeezing More Sequences

How quantizing, sharing, windowing or evicting KV entries fits more requests in memory.

![Cover](images/cover.png)

*Track 5: Inference at Scale · Part 16 of 24 · [All parts](../README.md)*

---

## The big idea

INT8 KV cache roughly doubles how many sequences fit with little quality loss, especially with per-channel scales. GQA, sliding windows and eviction shrink it further, each with its own cost.

---

## Smaller caches

![INT8 KV cache](images/int8-kv.png)

Storing keys and values in 8 bits halves the KV cache, so about twice as many requests fit.

Quality loss is usually small, especially if scales are chosen per head or per channel rather than one scale for the whole tensor, because a few channels can have much larger values than the rest.

![Ways to shrink the cache](images/options.png)

There are several ways to shrink the KV cache, and they stack.

Quantizing the cache is the easiest. Grouped-query attention cuts it by the group size but has to be part of the model from training. Sliding windows bound it but lose distant context. Eviction methods like H2O keep the tokens that attract the most attention and drop the rest.

![Scale granularity](images/granularity.png)

How finely you choose quantization scales matters more for the KV cache than for weights.

Keys in particular tend to have a few channels with much larger values. Giving each channel or head its own scale keeps precision for the rest.

---

## Summary

- INT8 KV cache: about 2× more sequences.
- GQA, sliding windows and eviction shrink it further.
- Methods stack.
- Use per-head or per-channel scales for keys.

---

**Previous:** [Part 15: Quantization for Serving: Memory vs Quality](../15-quantization-for-serving-memory-vs-quality/README.md) · **Next:** [Part 17: Tensor Parallelism for Inference](../17-tensor-parallelism-for-inference/README.md) · [All parts](../README.md)
