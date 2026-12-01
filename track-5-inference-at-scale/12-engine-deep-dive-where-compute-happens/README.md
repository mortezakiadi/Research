# Engine Deep Dive: Where Compute Happens

What happens inside one model step, and the kernel tricks that make it fast.

![Cover](images/cover.png)

*Track 5: Inference at Scale · Part 12 of 24 · [All parts](../README.md)*

---

## The big idea

Each step packs inputs, runs the model with paged fused attention, samples and updates caches. Fused kernels avoid storing the score matrix, and CUDA graphs remove kernel-launch overhead in short decode steps.

---

## Inside one model step

![What happens in one step](images/steps.png)

Each engine step packs the batch into GPU inputs, runs the model, samples tokens and updates the caches.

Decodes and prefill chunks are packed together with their positions and block tables. The forward pass reads each sequence's keys and values through its block table. Then the next tokens are sampled and streamed.

![Attention kernels](images/flash.png)

Serving engines use fused attention kernels that never store the full score matrix.

Tiling and fusion keep the intermediate scores on-chip, which saves memory and time. Paged versions of these kernels follow block tables to read the KV cache.

![Launch overhead](images/cuda-graphs.png)

Decode steps are so short that launching kernels can take a noticeable share of each one.

CUDA graphs record the sequence of kernels once and replay it with a single launch, removing most of that overhead. They work best for fixed batch shapes, so engines capture graphs for a set of common batch sizes.

---

## Summary

- Each step: prepare inputs, forward, sample, update.
- Paged fused attention reads KV through block tables.
- Fused kernels never store the full score matrix.
- CUDA graphs cut launch overhead in decode.

---

**Previous:** [Part 11: The vLLM Scheduler Deep Dive](../11-the-vllm-scheduler-deep-dive/README.md) · **Next:** [Part 13: Speculative Decoding: Trading Draft Compute for Latency](../13-speculative-decoding-trading-draft-compute-for-latency/README.md) · [All parts](../README.md)
