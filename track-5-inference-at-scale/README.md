# Track 5: Inference at Scale

Short guides, full of pictures, on serving large language models: why inference is memory-bound, the metrics that matter, PagedAttention and continuous batching, scheduling and vLLM's design, speculative decoding, prefix caching, quantization and KV compression, tensor and pipeline parallelism for serving, load balancing, cost, monitoring and deployment. Each part explains one idea in simple words.

| Part | Topic | What it covers |
|---|---|---|
| [1](01-why-inference-is-different-from-training/README.md) | **Why Inference Is Different from Training** | Arithmetic intensity of decode, how serving differs from training, and the four main levers |
| [2](02-metrics-that-matter/README.md) | **Metrics That Matter** | TTFT, ITL, end-to-end latency and throughput, why p99 matters, and queueing near capacity |
| [3](03-anatomy-of-a-single-request/README.md) | **Anatomy of a Single Request** | Five stages of a request, prefill vs decode by request shape, and simulating capacity |
| [4](04-kv-cache-revisited-serving-perspective/README.md) | **KV Cache Revisited: Serving Perspective** | How much reserving for the max wastes, how memory fragments, and allocating on demand |
| [5](05-pagedattention-virtual-memory-for-attention/README.md) | **PagedAttention: Virtual Memory for Attention** | Logical-to-physical block tables, memory efficiency vs reservation, and copy-on-write sharing |
| [6](06-memory-management-os-concepts-for-llm-serving/README.md) | **Memory Management: OS Concepts for LLM Serving** | The OS-to-serving mapping, freeing memory by swapping or recomputing, and why utilization can mislead |
| [7](07-continuous-batching-the-key-to-throughput/README.md) | **Continuous Batching: The Key to Throughput** | The static batching timeline, the continuous batching timeline, and why decode steps allow it |
| [8](08-scheduling-strategies/README.md) | **Scheduling Strategies** | FCFS, SJF, priority and fair share, a worked waiting-time example, and aging |
| [9](09-iteration-level-batching-the-vllm-insight/README.md) | **Iteration-Level Batching: The vLLM Insight** | How a big prefill blocks decoding, a worked token budget, and choosing chunk size |
| [10](10-vllm-architecture-overview/README.md) | **vLLM Architecture Overview** | API server, engine, scheduler, block manager and workers, why async, and the settings that matter |
| [11](11-the-vllm-scheduler-deep-dive/README.md) | **The vLLM Scheduler Deep Dive** | Running, preempt, resume and admit, slot and token limits, and one worked scheduling step |
| [12](12-engine-deep-dive-where-compute-happens/README.md) | **Engine Deep Dive: Where Compute Happens** | Preparing inputs, forward, sampling and update, fused vs naive attention, and launch overhead |
| [13](13-speculative-decoding-trading-draft-compute-for-latency/README.md) | **Speculative Decoding: Trading Draft Compute for Latency** | The draft-verify-accept loop, acceptance rate math, and conditions for a speed-up |
| [14](14-prefix-caching-shared-prompts-shared-compute/README.md) | **Prefix Caching: Shared Prompts, Shared Compute** | The cost of repeated system prompts, chained block hashes, and pitfalls |
| [15](15-quantization-for-serving-memory-vs-quality/README.md) | **Quantization for Serving: Memory vs Quality** | Weight memory by precision, decode speed from fewer bytes, and FP8, INT8, GPTQ/AWQ and GGUF |
| [16](16-kv-cache-compression-squeezing-more-sequences/README.md) | **KV Cache Compression: Squeezing More Sequences** | Doubling concurrency with INT8 KV, four compression methods, and per-tensor vs per-channel scales |
| [17](17-tensor-parallelism-for-inference/README.md) | **Tensor Parallelism for Inference** | Fitting and speeding up decode, per-token AllReduces, and TP degree vs speed-up |
| [18](18-pipeline-serving-when-tp-doesnt-scale/README.md) | **Pipeline Serving: When TP Doesn't Scale** | Comparing TP and PP between nodes, idle share vs requests in flight, and TP-inside/PP-across layouts |
| [19](19-load-balancing-multi-instance-serving/README.md) | **Load Balancing: Multi-Instance Serving** | Round robin, least-loaded and prefix-aware routing, consistent hashing, and bounded affinity |
| [20](20-cost-modeling-the-business-of-serving/README.md) | **Cost Modeling: The Business of Serving** | Three illustrative serving setups, compute vs other costs, and five cost levers |
| [21](21-monitoring-and-debugging-finding-the-bottleneck/README.md) | **Monitoring and Debugging: Finding the Bottleneck** | Reading slow TTFT, ITL, queues and p99 spikes, a five-step routine, and alert design |
| [22](22-deployment-patterns-architectures-for-production/README.md) | **Deployment Patterns: Architectures for Production** | Routing by difficulty, staged rollouts with rollback rules, and sharing one base across adapters |
| [23](23-capstone-part-a-design-inference-system/README.md) | **Capstone Part A: Design an Inference System** | Targets and constraints, weights and KV per request, and choosing TP and replica count |
| [24](24-capstone-part-b-optimize-and-benchmark/README.md) | **Capstone Part B: Optimize and Benchmark** | End-to-end latency and Little's law, four benchmark mistakes, and one-lever-at-a-time optimization |

All diagrams are original and live in each part's `images/` folder, with editable SVG versions in `images/src/`.

[Back to the series](../README.md)
