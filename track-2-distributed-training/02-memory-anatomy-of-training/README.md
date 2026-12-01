# Memory Anatomy of Training

What each of the four memory components costs, what it grows with, and which one to attack first.

![Cover](images/cover.png)

*Track 2: Distributed Training · Part 2 of 21 · [All parts](../README.md)*

---

## The big idea

Parameters and gradients grow with model size. Optimizer state grows with model size too, but at 12 bytes per parameter it's usually the largest. Activations grow with batch and sequence length and are the one you can tune. Each needs a different fix.

---

## Four components, four behaviours

![Four components, four ways to grow](images/four-components.png)

Each memory component grows with something different, so each needs a different fix.

Parameters and gradients both grow with model size, 2 bytes each in FP16. Optimizer state also grows with model size, but at 12 bytes per parameter for Adam it's the biggest of the three. Activations are different: they grow with batch size, sequence length, width and depth, so they are the one you can tune.

Knowing which component dominates tells you which kind of parallelism or sharding to reach for.

![Why keep FP32 master weights](images/why-master-weights.png)

Adam keeps a full FP32 copy of every weight. That copy exists because FP16 can't represent tiny changes to a weight.

Near 1.0, the gap between neighbouring FP16 numbers is about 0.001. An update of 1e-6 added to 1.0 in FP16 just gives 1.0 back, so the weight never changes. In FP32 the gap near 1.0 is about 1e-7, so small updates add up over many steps.

Training does its math in FP16 or BF16 for speed, but applies updates to the FP32 master copy. That's 4 of Adam's 12 bytes per parameter.

---

## The optimizer is the big one

![Optimizer bytes per parameter](images/optimizer-bytes.png)

The optimizer choice changes memory more than almost anything else.

For a 70B model, SGD with momentum keeps one FP32 buffer: 280 GB. Adam keeps three (m, v and the master copy): 840 GB. Adafactor stores factored second moments, about 8 bytes in this accounting. 8-bit Adam quantizes m and v, bringing it down to roughly 3-4 bytes.

That single component is larger than ten 80 GB GPUs. That's why the first sharding stage, ZeRO-1, targets the optimizer state.

![A 70B training budget](images/seventy-b-budget.png)

Here is the full bill for a 70B model before any sharding.

Weights are 140 GB and gradients 140 GB. The master copy, momentum and variance are 280 GB each. Activations for a small batch add tens of GB, and buffers and fragmentation add a few percent more. The total is about 1.2 TB.

Even with everything perfectly packed, that's at least 15 GPUs of 80 GB. The next lessons show how the work is split.

---

## Activations in detail

![Activation checkpointing](images/checkpointing-trade.png)

Activations are only needed during backward, so you can throw most of them away and recompute them when needed.

Without checkpointing, every layer's intermediate tensors stay in memory until backward. With full checkpointing, only each layer's input is kept, and the layer is rerun during backward to rebuild the rest. That costs about one extra forward pass, roughly 30% more compute, and can cut activation memory several times over.

Attention scores grow with sequence length squared, which is why long sequences benefit most.

---

## Summary

- Parameters and gradients: 2 bytes each in FP16, growing with model size.
- Adam adds 12 bytes per parameter: FP32 master copy, m and v.
- The FP32 master copy exists because FP16 rounds small updates away.
- A 70B model needs about 1.2 TB before sharding.
- Activation checkpointing trades about 30% more compute for much less activation memory.

---

**Previous:** [Part 1: The Single-GPU Wall](../01-the-single-gpu-wall/README.md) · **Next:** [Part 3: The Parallelism Zoo](../03-the-parallelism-zoo/README.md) · [All parts](../README.md)
