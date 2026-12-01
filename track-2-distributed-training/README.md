# Track 2: Distributed Training

Short guides, full of pictures, on training models that don't fit on one GPU: where memory goes, how AllReduce and its cousins work, data parallelism and sharding, tensor and pipeline parallelism, 3D layouts, Megatron and ZeRO, fault tolerance and debugging. Each part explains one idea in simple words.

| Part | Topic | What it covers |
|---|---|---|
| [1](01-the-single-gpu-wall/README.md) | **The Single-GPU Wall** | The four memory pools, 16 bytes per parameter, sizes vs GPU count, activation growth, reading an OOM, and why single-GPU tricks aren't enough |
| [2](02-memory-anatomy-of-training/README.md) | **Memory Anatomy of Training** | The four components, why FP32 master weights exist, optimizer bytes by method, a 70B budget, and activation checkpointing |
| [3](03-the-parallelism-zoo/README.md) | **The Parallelism Zoo** | The three strategies, choosing between them, a comparison table, and ways to lay out 70B on 64 GPUs |
| [4](04-allreduce-deep-dive/README.md) | **AllReduce Deep Dive** | What AllReduce does, naive vs ring, the two ring phases, the 2(N−1)/N cost, ring vs tree, and hierarchical AllReduce |
| [5](05-allgather-and-reducescatter/README.md) | **AllGather and ReduceScatter** | AllGather and ReduceScatter, AllReduce as their sum, cost per GPU, and how FSDP uses them per layer |
| [6](06-bandwidth-vs-latency/README.md) | **Bandwidth vs Latency** | The two costs of a message, NVLink vs PCIe vs InfiniBand, why buckets help, and flat vs hierarchical rings |
| [7](07-communication-overlap/README.md) | **Communication Overlap** | Sequential vs overlapped backward, compute and communication streams, bucket size, FSDP prefetch, and skipping syncs during accumulation |
| [8](08-ddp-from-scratch/README.md) | **DDP from Scratch** | DDP's phases, why copies stay identical, naive vs bucketed sync, hooks, and three failure modes |
| [9](09-gradient-synchronization/README.md) | **Gradient Synchronization** | Synchronous vs asynchronous SGD, local SGD, gradient compression, the unused-parameter hang, and syncing in mixed precision |
| [10](10-fsdp-sharding-everything/README.md) | **FSDP: Sharding Everything** | DDP vs FSDP for 70B, one FSDP step, the four sharding strategies, communication cost, and common pitfalls |
| [11](11-tensor-parallelism-basics/README.md) | **Tensor Parallelism Basics** | Column vs row splitting, the column-then-row pattern, communication per block, and why TP stays in one node |
| [12](12-tp-for-attention/README.md) | **TP for Attention** | Heads split across GPUs, one AllReduce per attention block, the head divisibility rule, and GQA with tensor parallelism |
| [13](13-pipeline-parallelism/README.md) | **Pipeline Parallelism** | Layers as stages, the one-batch bubble, filling the pipe with micro-batches, the bubble curve, and common pitfalls |
| [14](14-the-pipeline-bubble/README.md) | **The Pipeline Bubble** | GPipe, 1F1B, interleaved 1F1B, a comparison table, and the GPU-days a bubble costs |
| [15](15-3d-parallelism-design/README.md) | **3D Parallelism Design** | Matching parallelism to links, a TP 8 × PP 4 × DP 2 layout, the hard rules, memory per GPU, and trading one dial against another |
| [16](16-deepspeed-zero-stages/README.md) | **DeepSpeed ZeRO Stages** | What each ZeRO stage shards, memory per GPU for a 7.5B model on 64 GPUs, communication cost, and choosing a stage |
| [17](17-megatron-lm-patterns/README.md) | **Megatron-LM Patterns** | The column-row block, sequence parallelism, context (ring) parallelism, and selective activation recomputation |
| [18](18-memory-optimization-stack/README.md) | **Memory Optimization Stack** | Applying optimizations in order, what each layer stores, checkpointing trade-offs, the cost of offloading, and clashing combinations |
| [19](19-fault-tolerance-and-elastic-training/README.md) | **Fault Tolerance and Elastic Training** | The odds of failure at scale, choosing a checkpoint interval, what to save, how failures are detected, and elastic training |
| [20](20-debugging-distributed-hell/README.md) | **Debugging Distributed Hell** | Three kinds of distributed bug, finding a hang, catching desync with checksums, and diagnosing poor scaling |
| [21](21-capstone-simulate-7b-training/README.md) | **Capstone: Simulate 7B Training** | The brief, which ZeRO stage fits, gradient traffic, training time with 6ND, and a pre-launch checklist |

All diagrams are original and live in each part's `images/` folder, with editable SVG versions in `images/src/`.

[Back to the series](../README.md)
