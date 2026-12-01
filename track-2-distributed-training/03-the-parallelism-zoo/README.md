# The Parallelism Zoo

Data, tensor and pipeline parallelism: what each one splits, what it costs, and when to use it.

![Cover](images/cover.png)

*Track 2: Distributed Training · Part 3 of 21 · [All parts](../README.md)*

---

## The big idea

Data parallelism copies the model and splits the batch. Tensor parallelism splits each layer. Pipeline parallelism splits the stack of layers. Each one costs a different kind of communication, so each belongs on a different level of the network.

---

## Three ways to split

![Three ways to split training](images/three-strategies.png)

There are three basic ways to split training across GPUs. They solve different problems, and big models use all three.

**Data parallelism** gives every GPU a full copy of the model and a different slice of the batch, then averages the gradients. It speeds training up but doesn't save memory. **Tensor parallelism** splits each layer's weight matrices across GPUs, saving memory but needing communication inside every layer. **Pipeline parallelism** gives each GPU a block of layers. It saves memory but leaves some GPUs idle while the pipeline fills and drains.

![Choosing a strategy](images/decision-tree.png)

Pick the simplest option that fits, then add more only when you have to.

If the model fits on one GPU, use data parallelism. If it almost fits, shard the optimizer state and gradients with ZeRO or FSDP. If it needs a whole node, add tensor parallelism inside the node, where links are fast. If it needs several nodes, add pipeline parallelism across them.

Every extra kind of parallelism adds communication and complexity. Only add it when memory or speed demands it.

---

## How they compare

![Comparing the three](images/compare-table.png)

The table shows why each strategy lives at a particular level of the hardware.

Tensor parallelism talks inside every layer, so it only works well over very fast links like NVLink inside one machine. Pipeline parallelism only sends activations at the boundaries between stages, so it tolerates the slower network between machines. Data parallelism syncs gradients once per step and works almost anywhere.

That gives the usual layout: tensor parallel inside a node, pipeline parallel across nodes, data parallel over everything.

![70B on 64 GPUs](images/seventy-b-options.png)

The same 64 GPUs can be arranged in very different ways.

Data parallelism alone puts all 140 GB of weights on every GPU, which doesn't fit. Tensor parallelism over all 64 GPUs crosses the slow network in every layer. Pipeline parallelism over 64 stages leaves most GPUs idle much of the time.

Mixing them, with tensor parallel 8 inside each node, pipeline parallel 4 across nodes and data parallel 2, puts 4.4 GB of weights on each GPU and keeps each kind of traffic on the link it suits. [Part 15](../15-3d-parallelism-design/README.md) works this out in full.

---

## Summary

- Data parallel: full copies, split the batch, average gradients.
- Tensor parallel: split each layer's matrices. Needs NVLink-class links.
- Pipeline parallel: split layers into stages. Costs idle bubble time.
- Use the simplest strategy that fits. Add more only when forced.
- Typical layout: TP inside a node, PP across nodes, DP over everything.

---

**Previous:** [Part 2: Memory Anatomy of Training](../02-memory-anatomy-of-training/README.md) · **Next:** [Part 4: AllReduce Deep Dive](../04-allreduce-deep-dive/README.md) · [All parts](../README.md)
