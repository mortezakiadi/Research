# Tensor Parallelism for Inference

How splitting layers across GPUs fits bigger models and speeds up decode, and where it stops paying.

![Cover](images/cover.png)

*Track 5: Inference at Scale · Part 17 of 24 · [All parts](../README.md)*

---

## The big idea

TP lets each GPU read a slice of the weights, so big models fit and decode gets faster. Each layer needs two small AllReduces per token, so TP stays inside one NVLink node and has diminishing returns.

---

## Splitting a model for serving

![Why tensor parallelism for serving](images/why-tp.png)

Tensor parallelism splits each layer across GPUs, which both fits bigger models and speeds up decode.

With TP of 4, each GPU reads a quarter of the weights per token, so a memory-bound decode step can be close to 4× faster, minus communication.

![The communication cost](images/comm.png)

Tensor parallelism adds two AllReduces per layer, every token.

In decode those messages are tiny, so their fixed delay matters more than bandwidth. Over NVLink that's affordable. Across nodes, the delays add up to a large share of each step, so serving keeps TP within a node.

![Diminishing returns](images/efficiency.png)

Each doubling of TP gives less than double the speed.

Communication grows with the number of GPUs while each GPU's share of work shrinks. Pick the smallest TP that fits the model with enough KV room and meets the latency target; use extra GPUs for more replicas instead.

---

## Summary

- TP fits large models and speeds up memory-bound decode.
- Two AllReduces per layer, every token.
- Small messages: latency dominates. Keep TP on NVLink.
- Use the smallest TP that meets the target; add replicas.

---

**Previous:** [Part 16: KV Cache Compression: Squeezing More Sequences](../16-kv-cache-compression-squeezing-more-sequences/README.md) · **Next:** [Part 18: Pipeline Serving: When TP Doesn't Scale](../18-pipeline-serving-when-tp-doesnt-scale/README.md) · [All parts](../README.md)
