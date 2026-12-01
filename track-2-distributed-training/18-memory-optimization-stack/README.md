# Memory Optimization Stack

Mixed precision, sharding, checkpointing and offload: what each saves, what it costs, and the order to apply them.

![Cover](images/cover.png)

*Track 2: Distributed Training · Part 18 of 21 · [All parts](../README.md)*

---

## The big idea

Apply memory optimizations cheapest first: mixed precision, then the right ZeRO stage, then activation checkpointing, then offload. Each step saves memory and costs some speed, and some combinations clash. Stop as soon as the model fits.

---

## The stack, in order

![Apply in this order](images/order.png)

Memory optimizations stack, and the order matters. Apply the cheapest ones first.

Mixed precision is nearly free and halves weight and activation memory. Choosing the right ZeRO or FSDP stage shards the training state. Activation checkpointing cuts activation memory a lot for about 30% more compute. Offloading to CPU memory or NVMe comes last, because it can make each step several times slower.

Stop as soon as the model fits with room for a useful batch. Each extra layer of the stack costs speed.

![What a layer stores](images/what-activations-are.png)

To decide what to recompute, look at what each layer stores.

Most tensors grow with batch × sequence × width. The attention scores grow with sequence length squared, so at long context they dominate. The MLP's hidden layer is four times wider than the model, so it's large too.

FlashAttention avoids storing the scores at all, which is why it's part of almost every modern stack.

---

## Checkpointing and offload

![The checkpointing trade](images/checkpoint-math.png)

Full checkpointing keeps only each layer's input and reruns the layer during backward.

If forward costs 1 unit and backward 2, a step costs 3. Rerunning forward during backward adds 1 more, about a third extra. In exchange, stored activations drop from every layer's tensors to just the layer inputs.

Use it when activations are a big share of memory after mixed precision and sharding. Skip it for small models that already fit.

![Why offload is a last resort](images/offload-cost.png)

Offloading moves state to CPU memory, but PCIe is far slower than HBM.

For a 7B model, Adam's state is 84 GB. Moving it to the GPU and back every step is 168 GB over PCIe. At about 64 GB/s that's around 2.6 seconds of transfer per step, before any compute. Running the optimizer on the CPU avoids some transfer but is slow too.

Offload makes sense when the alternative is not training at all, such as fine-tuning a big model on a few GPUs.

![Optimizations that clash](images/conflicts.png)

Some combinations work against each other.

With ZeRO-3, recomputing a layer during backward means gathering its weights again, adding traffic. Offloading with a small batch leaves the GPU waiting on PCIe, because there's too little compute to hide the transfer. And FP16 without loss scaling silently loses small gradients, as Track 0's [Part 2](../../track-0-foundations/02-gradient-flow-under-pressure/README.md) showed.

Measure after each change. If throughput drops more than memory improves, step back.

---

## Summary

- Order: mixed precision → ZeRO/FSDP → checkpointing → offload.
- Attention scores grow with sequence length squared. FlashAttention avoids storing them.
- Full checkpointing: layer inputs only, about 33% more compute.
- Offloading 7B Adam state moves about 168 GB over PCIe per step.
- Some combinations clash. Measure throughput after each change.

---

**Previous:** [Part 17: Megatron-LM Patterns](../17-megatron-lm-patterns/README.md) · **Next:** [Part 19: Fault Tolerance and Elastic Training](../19-fault-tolerance-and-elastic-training/README.md) · [All parts](../README.md)
