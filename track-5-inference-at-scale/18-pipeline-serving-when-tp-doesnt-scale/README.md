# Pipeline Serving: When TP Doesn't Scale

Why pipeline parallelism takes over across nodes, and how load fills its bubble.

![Cover](images/cover.png)

*Track 5: Inference at Scale · Part 18 of 24 · [All parts](../README.md)*

---

## The big idea

TP's per-layer traffic is too slow across nodes, so multi-node serving adds pipeline stages. A pipeline only stays busy with many requests in flight. TP inside nodes and PP across them is the usual layout.

---

## When one node isn't enough

![TP vs PP across nodes](images/tp-vs-pp.png)

When a model needs more than one node, pipeline parallelism is used between nodes.

Pipeline parallelism only sends activations at stage boundaries, so it tolerates the slower network. A common setup is TP inside each node and PP across nodes.

![The serving bubble](images/bubble.png)

Pipelines need many requests in flight to stay busy.

With one request, a 4-stage pipeline is 75% idle. With 16 requests flowing through, it's about 16% idle. In serving, the batch comes from concurrent users, so pipelines work best under heavy load.

![A hybrid layout](images/hybrid.png)

For very large models, combine TP inside each node with PP across nodes.

That keeps the chatty per-layer traffic on NVLink and only sends one handoff per token across the network. Latency per token goes up a little; capacity goes up a lot.

---

## Summary

- Across nodes, use PP; keep TP inside nodes.
- Idle share = (P − 1) ÷ (P − 1 + M).
- Pipelines need many concurrent requests.
- TP 8 inside, PP across, for models bigger than a node.

---

**Previous:** [Part 17: Tensor Parallelism for Inference](../17-tensor-parallelism-for-inference/README.md) · **Next:** [Part 19: Load Balancing: Multi-Instance Serving](../19-load-balancing-multi-instance-serving/README.md) · [All parts](../README.md)
