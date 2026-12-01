# Bandwidth and Profiling

Why most transformer operations wait on memory, how fusion fixes it, and how to profile without guessing.

![Cover](images/cover.png)

*Level 0: Foundations · Part 8 of 9 · [All parts](../README.md)*

---

## The big idea

Most operations in a transformer do only a few FLOPs per byte, far below the GPU's ridge point. They are limited by memory, not math. The biggest speed-ups come from moving fewer bytes, and a profiler tells you where those bytes go.

---

## Intensity

![The H100's ridge point](images/h100-ridge.png)

Every GPU has a ridge point: its peak math speed divided by its memory speed. For an H100 in FP16 that's about 295 FLOPs per byte.

The H100 SXM can do about 989 TFLOP/s of dense FP16 or BF16 math and move 3.35 TB/s from HBM. Dividing gives about 295. The 1,979 TFLOP/s figure you often see assumes a special sparse format, so for normal training the ridge is closer to 295 than 590.

Any operation that does fewer than about 295 FLOPs per byte it moves is memory-bound on this chip. More math power won't make it faster. [Part 1](../01-the-memory-wall/README.md) did the same sum for the A100 and got 156.

![Working out GELU](images/gelu-worked.png)

Here's the full calculation for one activation function.

A GELU on a tensor of shape [32, 2048, 4096] touches about 268 million elements. At about 10 FLOPs each, that's 2.7 GFLOPs. Each element is read once and written once, 2 bytes each in FP16, so 1.07 GB moves.

Intensity is 2.5 FLOPs per byte. Against a ridge of about 295, the best possible use of the math units is 0.85%. The math is almost free. The memory traffic is the whole cost.

![The roofline for the H100](images/roofline-h100.png)

On a roofline, most transformer operations sit far down the sloped side. Only big matrix multiplies reach the flat roof.

Element-wise operations, GELU, softmax and LayerNorm all do 1 to 5 FLOPs per byte. Their best speed is bandwidth × intensity, a few to about 17 TFLOP/s. Large matrix multiplies do hundreds or thousands of FLOPs per byte and run near the 989 TFLOP/s roof.

So in a transformer, the many small operations between the matmuls often take more time than the matmuls themselves.

---

## Fusion

![Fusing matmul, GELU and dropout](images/fuse-three.png)

The fastest fix for memory-bound operations is to stop sending their results to HBM between steps.

Done separately, y = dropout(GELU(x @ W)) sends the intermediate tensor to HBM five times: the matmul writes it, GELU reads it and writes its result, and dropout reads that and writes again. At 0.54 GB each, that's about 2.7 GB.

Fused into one kernel, the intermediate stays on-chip and only the final result is written. That saves about 2.1 GB per call, around 0.64 ms at full bandwidth, every layer and every step. FlashAttention applies the same idea to attention.

![Reading a 12 ms profile](images/twelve-ms-profile.png)

A profile tells you where to look. The biggest win is usually in the kernels that look the least busy.

In this layer, matmuls take 4 ms at 85% compute use. They are already close to their roof. The other 8 ms are element-wise and normalization kernels at 2% compute use. They are memory-bound.

Fusing those small kernels into the neighbouring matmuls removes most of their memory traffic. If the 8 ms drops to about 1 ms, the layer goes from 12 ms to about 5 ms, roughly 2.4× faster. Making the matmuls faster could save at most a fraction of their 4 ms.

---

## Profiling well

![Profiling without fooling yourself](images/profiling-steps.png)

A short routine keeps you from optimizing the wrong thing.

**1.** Take the slowest kernel in the trace and decide from its intensity whether it should be memory- or compute-bound. **2.** Confirm with hardware counters. Memory-bound kernels show high memory throughput and low math use. **3.** Change data movement first: fuse kernels, fix memory layouts, avoid temporary tensors. **4.** Only then consider changing the algorithm, which can more easily break correctness.

If you can't point to where the bytes move in a profile, you are guessing.

![Three ways to optimize the wrong thing](images/optimize-wrong-thing.png)

Three mistakes make benchmarks lie.

**Faster math for a memory-bound kernel:** adding tensor cores or lower precision to LayerNorm does nothing, because the math wasn't the limit. **Tiny benchmark inputs:** each kernel launch costs about 5-10 µs, which hides any gain at small sizes. Test at real shapes. **Ignoring the L2 cache:** a tensor small enough to fit in the H100's 50 MB L2 moves much faster than one in HBM. A kernel that looks compute-bound in a small test may be memory-bound at real size.

![The bottleneck moves as you scale](images/bottleneck-moves.png)

On one GPU the limit is usually HBM bandwidth. As you add GPUs, the slow link moves outward.

With data parallelism the cost is sending gradients between GPUs, so you overlap that with compute. With tensor parallelism every layer needs an all-reduce, so you need fast links like NVLink. Across many machines the network becomes the limit, and pipeline parallelism helps.

The method stays the same at every scale: find where the bytes move, then move fewer of them. [Part 9](../09-the-debugging-flowchart/README.md) turns this kind of habit into a full debugging routine.

---

## Summary

- H100 ridge ≈ 989 TFLOP/s ÷ 3.35 TB/s ≈ 295 FLOPs per byte.
- GELU, softmax, LayerNorm and element-wise operations do 1-5 FLOPs per byte. They are memory-bound.
- Fusion keeps intermediates on-chip and removes round trips to HBM.
- In a profile, look first at busy-looking time with low compute use.
- Benchmark at real shapes, and remember the L2 cache can flatter small tests.

---

**Previous:** [Part 7: Scaling Laws and μ-Transfer](../07-scaling-laws-and-mu-transfer/README.md) · **Next:** [Part 9: The Debugging Flowchart](../09-the-debugging-flowchart/README.md) · [All parts](../README.md)
