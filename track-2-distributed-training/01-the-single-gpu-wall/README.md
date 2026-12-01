# The Single-GPU Wall

Why training needs about 16 bytes per parameter, and the model size where one GPU stops being enough.

![Cover](images/cover.png)

*Track 2: Distributed Training · Part 1 of 21 · [All parts](../README.md)*

---

## The big idea

Training keeps weights, gradients, optimizer state and activations in GPU memory at the same time. With Adam in mixed precision that's 16 bytes per parameter before activations, so even a 7B model doesn't fit on one 80 GB GPU.

---

## What one GPU must hold

![Four memory pools at once](images/four-pools.png)

Training keeps four kinds of data in GPU memory, and at the moment the optimizer runs, they all have to fit together.

Parameters and optimizer state live for the whole run. Activations are created during the forward pass and kept until backward uses them. Gradients appear during backward and stay until the optimizer step. There is no quiet moment where one of them can be moved out of the way.

That moment of overlap is what sets the memory needed, and why training needs so much more than inference.

![Sixteen bytes per parameter](images/sixteen-bytes.png)

Count the bytes per weight and the problem is obvious. Mixed precision with Adam needs 16 bytes for every parameter.

The FP16 weights and gradients take 2 bytes each. Adam then keeps three FP32 numbers per weight: a master copy of the weight, the momentum m and the variance v. That's 12 more bytes, six times the FP16 weights.

For a 7B model: 14 GB of weights, 14 GB of gradients and 84 GB of optimizer state, 112 GB in total. That doesn't fit on an 80 GB GPU even before a single activation is stored.

---

## Where the wall is

![Training memory by model size](images/sizes-vs-gpus.png)

Multiply 16 bytes by the model size and you see how quickly one GPU stops being enough.

A 7B model needs 112 GB, at least 2 GPUs. 13B needs 208 GB, 30B needs 480 GB, 70B needs 1.1 TB and 175B needs 2.8 TB. Those are only the minimum counts to hold the state.

Real runs use far more GPUs than the minimum, for activations, larger batches, communication buffers and speed. A 70B model needs at least 14 GPUs just to store its state, but is usually trained on hundreds or thousands.

![Activations grow with batch and length](images/activations-grow.png)

Activations are the one pool you can tune, because they grow with batch size and sequence length.

Using a simple lower bound, a 7B model at 2,048 tokens stores about 1.1 GB of activations at batch 1, 8.6 GB at batch 8 and 34 GB at batch 32. More careful counts, like Megatron's, come out several times higher, because attention and the feed-forward block keep many intermediate tensors.

That makes batch size the first thing people shrink. For big models it isn't enough, because the 16 bytes per parameter doesn't change.

![Misreading the OOM](images/misread-oom.png)

When a large model runs out of memory, the instinct is to lower the batch size. That usually targets the smallest pool.

Check the optimizer state first. If params × 12 bytes is already larger than the GPU, nothing about the batch matters. Then check weights plus gradients at 4 bytes per parameter. Only after that look at activations.

The out-of-memory error often appears when the optimizer creates its state, not when the weights load. That's a strong hint about which pool is at fault.

---

## What single-GPU tricks can't do

![Tricks that don't remove the wall](images/single-gpu-tricks.png)

Single-GPU tricks can stretch your reach by about one model size. Beyond that, you have to spread the state across GPUs.

Shrinking the batch, checkpointing activations and using lower precision all cut activation memory, but leave the 16 bytes per parameter alone. Offloading to CPU memory does move the optimizer state, but PCIe is so much slower than HBM that each step slows down a lot.

The rest of this track covers the ways to split training across GPUs: data, tensor and pipeline parallelism, and sharding.

---

## Summary

- Weights, gradients, optimizer state and activations all coexist during the optimizer step.
- Mixed precision with Adam costs 16 bytes per parameter before activations.
- A 7B model needs 112 GB of state: more than one 80 GB GPU.
- For big models, check optimizer state before blaming the batch size.
- Single-GPU tricks stretch reach by about one model size. After that you must distribute.

---

**Previous:** [Level 1, Part 11: Capstone: Design a 120M LLM](../../track-1-modern-llm-training/11-capstone-design-a-120m-llm/README.md) · **Next:** [Part 2: Memory Anatomy of Training](../02-memory-anatomy-of-training/README.md) · [All parts](../README.md)
