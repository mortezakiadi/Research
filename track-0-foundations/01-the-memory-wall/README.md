# The Memory Wall

Will it fit, and can memory keep up? Two questions to answer before any run, shown with pictures.

![Cover](images/cover.png)

*Track 0: Foundations · Part 1 of 9 · [All parts](../README.md)*

---

## The big idea

A run can fail in two ways before any learning happens. It can run out of memory, or it can fit but spend most of its time waiting for memory. Both can be worked out on paper first.

---

## Two questions

![Two questions before every run](images/two-questions.png)

Before you train or serve a model, answer two questions. Will the numbers fit in GPU memory? And can memory feed the math units fast enough?

The left box is about **capacity**. You add up every tensor the run needs and compare it with the memory on the card. If the total is too big, the run crashes with an out-of-memory error, often called OOM.

The right box is about **bandwidth**. A GPU can only do math on numbers that have arrived from memory. If memory can't deliver them fast enough, the math units wait. The run is slow, but nothing tells you why. This part gives you a way to answer both questions on paper, before you spend any GPU time.

---

## The memory ladder

![The memory ladder](images/memory-ladder.png)

GPU memory is a ladder. The rungs near the math units are fast but tiny. The big rung at the bottom, HBM, is where your tensors live, and it is the slowest.

From top to bottom: registers and on-chip SRAM (tens of MB across the whole chip, over 100 TB/s), the L2 cache (tens of MB, over 10 TB/s), and HBM (tens of GB, about 2 to 3 TB/s). These are rough orders of size, not exact specs. Each step down is about ten times slower and a thousand times bigger.

Because the big tensors only fit in HBM, almost every speed trick is about touching HBM less often.

![Fewer trips to HBM](images/fewer-trips.png)

If three small steps each read the tensor from HBM and write it back, you pay for three round trips. Doing all three in one pass pays for one.

On the left, add, ReLU and dropout run as three separate steps. Each one reads the whole tensor from HBM and writes the whole result back. On the right, one fused step reads once, does all three bits of math while the numbers sit close to the chip, and writes once.

The math is the same. The traffic drops to about a third. Combining steps like this is called **fusion**. The other two big tricks follow the same idea: reuse data while it is already in cache, and avoid building giant temporary tensors at all.

---

## The roofline

![The roofline model for an A100](images/roofline.png)

The roofline tells you the best speed an operation can reach. It depends on one number: how much math the operation does for each byte it loads.

The x-axis is **arithmetic intensity**: FLOPs done divided by bytes moved. The y-axis is speed. On the left the line slopes up, because speed is limited by memory: 2 TB/s times the intensity. On the right it goes flat at 312 TFLOP/s, the most the A100's tensor cores can do in FP16. The bend is called the **ridge point**.

ReLU does about 1 FLOP per byte, so at best it runs at 2 TFLOP/s, under 1% of peak. LayerNorm, at about 5, reaches 10 TFLOP/s. A big matrix multiply does about 2,000 FLOPs per byte and sits on the flat roof. Buying faster math does nothing for the first two.

![Intensity and ridge point](images/two-numbers.png)

You only ever compare two numbers: the operation's intensity and the GPU's ridge point.

The ridge point is peak FLOP/s divided by memory bandwidth. For the A100 that's 312 ÷ 2.0 = 156 FLOPs per byte. Any operation below 156 is **memory-bound**: it waits on HBM. Any operation above it is **compute-bound**: it waits on the math units.

Element-wise steps (add, ReLU, dropout) and reductions (LayerNorm, softmax) are almost always memory-bound. Large matrix multiplies are compute-bound once the batch is big enough. Which side you are on tells you which kind of fix can help.

---

## Where the memory goes

![Five places memory goes](images/five-buckets.png)

To predict OOM, add up five buckets. Training fills four of them. Serving adds the KV cache.

The first three buckets grow with the number of parameters. Weights are always there. Gradients and optimizer state appear only when you train, and Adam keeps two extra numbers for every weight.

The last two grow with tokens: batch size times sequence length times model width times layers. That's why doubling the context or the batch can push a run that fit yesterday over the edge today. Nothing about the weights changed.

![Mixed precision bytes per weight](images/mixed-precision-bytes.png)

Switching to BF16 makes the math faster. It does not always make training much smaller.

A common mixed-precision setup keeps the weights in BF16 (2 bytes) but stores gradients in FP32 (4 bytes), a full-precision master copy of the weights (4 bytes), and Adam's two running averages in FP32 (4 bytes each). That's 18 bytes for every weight.

For a 7B model that's 126 GB before any activations, far more than the 14 GB the BF16 weights suggest. To really shrink this you split the optimizer state and gradients across GPUs (sharding) or move some of them to CPU memory (offloading).

![The KV cache grows with context](images/kv-cache-grows.png)

When you serve a model, the KV cache can outgrow the weights. Every token in the context adds a fixed slice.

The model here has 32 layers and a width of 4,096 and uses BF16. Each token stores a key and a value at every layer: 2 × 4,096 × 32 × 2 bytes, which is about 0.52 MB. At 2K tokens the cache is about 1.1 GB, small next to the 14 GB of weights. At 32K it's 17 GB. At 128K it's 67 GB, almost five times the weights.

Batch size multiplies all of these. Eight users at 32K need about 137 GB of cache. [Track 1, Part 2](../../track-1-modern-llm-training/02-the-kv-cache-trap/README.md) looks at this trap in detail.

---

## When the estimate is wrong

![Why backward runs out of memory](images/backward-needs-more.png)

A common mistake is to count only the forward pass. The backward pass keeps those tensors and adds gradients of the same size.

This single wide layer takes a 32 × 4,096 × 16,384 input in FP32. The input and output are 8.6 GB each, and the weights are 1.1 GB. Forward, that's 18.3 GB, which fits on a 40 GB card.

During backward, all of that is still in memory, plus a gradient for the output, one for the input, and one for the weights. That's 36.5 GB of tensors. Add about 20% for allocator gaps and scratch buffers and the peak is about 43.8 GB. The run crashes on the first backward call, even though the forward pass looked fine.

![Fixing an out-of-memory error](images/oom-fix-ladder.png)

When a run runs out of memory, treat it as a systems problem first. Work down this list, cheapest first.

A smaller micro-batch cuts activations and KV cache at once. Gradient checkpointing throws activations away and recomputes them during backward, trading extra compute for memory. Lower precision is often a speed win and sometimes a memory win. Sharding spreads gradients and optimizer state across GPUs. Offloading moves some state to CPU memory or disk. It's slow, but it fits.

Only the last step changes the model itself. Most memory incidents are solved before you get there. To check your estimate on a real GPU, reset the peak-memory counter, run one full step, and read the peak back.

---

## Scale

![From 7B to 700B parameters](images/seven-to-seven-hundred.png)

As models grow, the weights alone soon need many GPUs. The real number is always higher than the simple division.

In FP16 a 7B model is 14 GB and fits on one 80 GB GPU with room for cache. 70B is 140 GB: at least 2 GPUs, and about 4 in practice once you split it with tensor parallelism. 175B is 350 GB: at least 5, in practice 8 or more. 700B is 1.4 TB: at least 18, in practice 32 or more, usually with pipeline parallelism too.

The gap between the minimum and the real need comes from the KV cache and activations, memory that gets fragmented, buffers for talking between GPUs, and spare copies kept for fault tolerance.

---

## Summary

- Ask two questions before a run: does it fit, and can memory keep the math busy?
- Arithmetic intensity below the ridge point means memory-bound. The A100's ridge is 156 FLOPs per byte.
- Training memory is weights + gradients + optimizer state + activations. Serving adds the KV cache.
- Mixed precision speeds up the math, but FP32 gradients and optimizer state can keep memory high.
- Fix OOM cheapest first: smaller micro-batch, checkpointing, precision, sharding, offloading, then the model.

---

**Next:** [Part 2: Gradient Flow Under Pressure](../02-gradient-flow-under-pressure/README.md) · [All parts](../README.md)
