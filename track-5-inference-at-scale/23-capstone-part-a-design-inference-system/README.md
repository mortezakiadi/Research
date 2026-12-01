# Capstone Part A: Design an Inference System

Size memory, KV cache and replicas for a real serving target, from first principles.

![Cover](images/cover.png)

*Track 5: Inference at Scale · Part 23 of 24 · [All parts](../README.md)*

---

## The big idea

For a 34B model on 8 H100s: 68 GB of weights, about 0.2 MB of KV per token and about 190 MB per request. TP 2 fits with room for KV, so 4 replicas behind a prefix-aware router is a sound start.

---

## Design from first principles

![The brief](images/brief.png)

The capstone designs a serving backend for a coding assistant from first principles.

The targets are a p99 time to first token under 500 ms, over 1,000 requests a minute, and under $0.002 per request, on one node of 8 H100s.

![The memory budget](images/memory.png)

Start with weights and KV cache per request.

The weights are 68 GB in FP16, so a replica needs at least 2 GPUs. Each token's KV cache is 2 × 48 × 8 × 128 × 2 bytes ≈ 0.20 MB, so a typical 950-token request needs about 187 MB. With TP 2, each GPU has about 40 GB left for cache, enough for a few hundred requests per replica.

![The layout](images/layout.png)

Use the smallest TP that fits, and spend the remaining GPUs on replicas.

TP 2 fits the model with plenty of KV room. Four replicas, behind a prefix-aware router, give throughput and headroom. Quantizing to FP8 would allow TP 1 and eight replicas, if quality holds.

---

## Summary

- Weights: 34B × 2 = 68 GB.
- KV per token = 2 × layers × KV heads × head dim × bytes.
- Use the smallest TP that fits with KV room.
- Spend remaining GPUs on replicas.

---

**Previous:** [Part 22: Deployment Patterns: Architectures for Production](../22-deployment-patterns-architectures-for-production/README.md) · **Next:** [Part 24: Capstone Part B: Optimize and Benchmark](../24-capstone-part-b-optimize-and-benchmark/README.md) · [All parts](../README.md)
