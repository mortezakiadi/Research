# Why Inference Is Different from Training

Why decoding leaves most of the GPU idle, and what serving systems do about it.

![Cover](images/cover.png)

*Track 5: Inference at Scale · Part 1 of 24 · [All parts](../README.md)*

---

## The big idea

Decoding does about 1-2 FLOPs per byte read, while an H100 can do about 295. So serving is limited by memory, not math. Batching, KV memory management, quantization and caching are the main levers.

---

## A different workload

![Decode is far below the ridge](images/ridge.png)

Inference, and decoding in particular, does very little math per byte it reads.

An H100 can do about 295 FLOPs for every byte it loads from HBM. Generating one token at batch size 1 does only about 1-2 FLOPs per byte of weights read. So during decode, well under 1% of the math units are busy. This is a property of the workload, not a software bug.

![Training vs serving](images/training-vs-serving.png)

Serving has different goals and different bottlenecks from training.

Training cares about total throughput and can use big, steady batches. Serving cares about each user's latency and the cost per request, with batches that change every step. The KV cache, not optimizer state, competes with the weights for memory.

![The levers](images/levers.png)

Because decode is limited by memory, the levers are about memory and batching.

Batch more requests so each weight read serves more tokens. Waste less KV cache memory so more requests fit. Read fewer bytes per token with quantization. And avoid recomputing work that's shared or predictable.

---

## Summary

- Decode does about 1-2 FLOPs per byte; the H100 ridge is about 295.
- Serving optimizes latency per user and cost per request.
- The KV cache competes with weights for memory.
- Batch more, waste less memory, read fewer bytes, skip repeated work.

---

**Previous:** [Level 4, Part 24: Capstone Part 2: Evaluate and Iterate](../../track-4-post-training-and-alignment/24-capstone-part-2-evaluate-and-iterate/README.md) · **Next:** [Part 2: Metrics That Matter](../02-metrics-that-matter/README.md) · [All parts](../README.md)
