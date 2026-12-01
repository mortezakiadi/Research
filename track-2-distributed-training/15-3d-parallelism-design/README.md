# 3D Parallelism Design

How to combine data, tensor and pipeline parallelism, and map each to the right part of the hardware.

![Cover](images/cover.png)

*Track 2: Distributed Training · Part 15 of 21 · [All parts](../README.md)*

---

## The big idea

Big runs use tensor parallelism inside each node, pipeline parallelism across nodes, and data parallelism over the rest. The three degrees must multiply to the GPU count, fit the head counts and fit in memory. After that it's a trade between bubble, memory and throughput.

---

## Map parallelism to the hardware

![Each kind of traffic on its link](images/topology-rule.png)

3D parallelism combines all three, and the main rule is to put each kind of traffic on the link that can carry it.

Tensor parallelism talks every layer, so it goes on NVLink inside a node. Pipeline parallelism only sends activations between stages, so it can cross InfiniBand. Data parallelism syncs once per step and can overlap with backward, so it takes whatever links remain.

Getting this placement wrong, for example spreading a TP group across two nodes, can cost a large share of throughput.

![A 64-GPU layout](images/layout-64.png)

Here is TP 8 × PP 4 × DP 2 laid out on 8 nodes.

Each node's 8 GPUs form one tensor-parallel group and hold one pipeline stage. Four nodes in a column form one full pipeline, a complete copy of the model. The second set of four nodes is a second copy, and the two copies average gradients as a data-parallel pair.

Every GPU belongs to three groups at once: its TP group, its pipeline, and its DP group. Frameworks build all three before training starts.

---

## Choosing the numbers

![The hard rules](images/constraints.png)

A few hard rules narrow the choices quickly.

The three degrees must multiply to the GPU count. TP should not exceed the number of GPUs in a node. TP must divide the number of attention heads, and the KV heads if the model uses GQA. And the memory per GPU must fit, with room left for activations.

After that, it's a trade between the pipeline bubble, tensor-parallel efficiency, and data-parallel throughput.

![Memory per GPU, worked out](images/memory-per-gpu.png)

Work out the memory per GPU before picking a layout.

TP 8 and PP 4 split the 70B parameters 32 ways, about 2.19B per GPU. At 16 bytes per parameter that's about 35 GB of training state. Sharding the optimizer state across the two data-parallel copies with ZeRO-1 brings it to about 22 GB.

That leaves room on an 80 GB GPU for activations, which the pipeline schedule and checkpointing control.

![Moving one dial](images/trade-offs.png)

Once the hard rules are met, each choice moves memory, idle time and throughput against each other.

More pipeline stages lower memory per GPU but grow the bubble and leave fewer data-parallel copies. More data-parallel copies raise throughput but need more memory per GPU. Pushing tensor parallelism past one node lowers memory but sends per-layer traffic over the slow network.

In practice teams start with TP = GPUs per node, the smallest PP that fits, and DP for the rest, then measure.

---

## Summary

- TP on NVLink, PP across nodes, DP over whatever is left.
- TP × PP × DP must equal the GPU count.
- TP ≤ GPUs per node, and TP must divide the head count.
- 70B with TP 8 × PP 4: about 2.2B parameters per GPU, about 22 GB with ZeRO-1 over DP 2.
- Start with TP = node size, the smallest PP that fits, and DP for the rest.

---

**Previous:** [Part 14: The Pipeline Bubble](../14-the-pipeline-bubble/README.md) · **Next:** [Part 16: DeepSpeed ZeRO Stages](../16-deepspeed-zero-stages/README.md) · [All parts](../README.md)
