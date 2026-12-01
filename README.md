# My AI Research

Short guides, full of pictures, about the ideas research engineers use to train and serve large language models. Each part explains one idea in simple words, with the numbers worked out.

| Level | Topic | Parts |
|---|---|---|
| [0](track-0-foundations/README.md) | **Level 0: Foundations** | Memory, precision, optimizers, backprop, initialization, scaling laws, bandwidth, debugging |
| [1](track-1-modern-llm-training/README.md) | **Level 1: Modern LLM Training** | Attention, KV cache, prefill vs decode, long context, RoPE, tokenization, BPE, data, GQA, MoE, capstone |
| [2](track-2-distributed-training/README.md) | **Track 2: Distributed Training** | Memory, collectives, overlap, DDP, FSDP, tensor and pipeline parallelism, 3D layouts, ZeRO, Megatron, fault tolerance, debugging |
| [3](track-3-scaling-laws-and-compute/README.md) | **Track 3: Scaling Laws and Compute** | Power laws, uncertainty, Kaplan vs Chinchilla, 6ND, cost, data limits, inference cost, test-time compute, quantization, emergence |
| [4](track-4-post-training-and-alignment/README.md) | **Track 4: Post-Training and Alignment** | SFT, data quality, LoRA, reward models, policy gradients, PPO, GAE, KL, DPO, CAI, RLAIF, oversight, evaluation, deployment |
| [5](track-5-inference-at-scale/README.md) | **Track 5: Inference at Scale** | Metrics, KV memory, PagedAttention, batching, scheduling, vLLM, speculation, prefix caching, quantization, parallelism, routing, cost, monitoring |
| [6](track-6-mechanistic-interpretability/README.md) | **Track 6: Mechanistic Interpretability** | Hooks, TransformerLens, probes, attention, QK/OV, residual stream, features, superposition, SAEs, patching, ablation, induction, IOI, validation |

## Level 0: Foundations

| Part | Topic | What it covers |
|---|---|---|
| [1](track-0-foundations/01-the-memory-wall/README.md) | **The Memory Wall** | The memory ladder, the roofline and ridge point, the five memory buckets, KV cache growth, why backward OOMs, and an ordered list of fixes |
| [2](track-0-foundations/02-gradient-flow-under-pressure/README.md) | **Gradient Flow Under Pressure** | The three float formats, range vs precision, why gradients underflow with depth, static and dynamic loss scaling, and choosing BF16 |
| [3](track-0-foundations/03-sgd-and-momentum/README.md) | **SGD and Momentum** | Sharp vs wide valleys, the noise rule, plain SGD vs momentum, the 1/(1−β) multiplier, Nesterov, three failure modes, and optimizer memory |
| [4](track-0-foundations/04-adam-warmup-and-scheduling/README.md) | **Adam, Warmup and Scheduling** | Per-weight step sizes, the five lines of Adam, bias correction, AdamW, warmup and cosine decay, the linear scaling rule, and a common recipe |
| [5](track-0-foundations/05-backprop-as-graph-transformation/README.md) | **Backprop as Graph Transformation** | Forward builds a graph, backward walks it in reverse, why gradients add up, detach, a not-learning checklist, gradient checks, and checkpointing |
| [6](track-0-foundations/06-initialization-and-residual-connections/README.md) | **Initialization and Residual Connections** | Why variance compounds, std 1.0 blowing up, Xavier and He, ReLU halving, residual highways, pre-norm vs post-norm, and residual scaling |
| [7](track-0-foundations/07-scaling-laws-and-mu-transfer/README.md) | **Scaling Laws and μ-Transfer** | The Chinchilla law, 6ND compute, 20 tokens per parameter, splitting a budget, over-training for serving, and μ-Transfer rules |
| [8](track-0-foundations/08-bandwidth-and-profiling/README.md) | **Bandwidth and Profiling** | The H100 ridge point, arithmetic intensity worked out for GELU, the roofline, kernel fusion, reading a profile, and how the bottleneck moves with scale |
| [9](track-0-foundations/09-the-debugging-flowchart/README.md) | **The Debugging Flowchart** | The master flowchart, four loss-curve shapes, divergence, plateau and instability worked through, a quick reference card, and monitoring |

## Level 1: Modern LLM Training

| Part | Topic | What it covers |
|---|---|---|
| [1](track-1-modern-llm-training/01-attention-as-routing/README.md) | **Attention as Routing** | Attention as learned routing, the five steps, the softmax budget, the causal matrix, quadratic memory, decode reads, heads, and production tricks |
| [2](track-1-modern-llm-training/02-the-kv-cache-trap/README.md) | **The KV Cache Trap** | The KV cache formula, Llama 2 7B worked through, users per GPU, long-context memory, four ways to manage the cache, an OOM diagnosis, and continuous batching |
| [3](track-1-modern-llm-training/03-prefill-vs-decode/README.md) | **Prefill vs Decode** | The two phases, arithmetic intensity of each, why decode idles the GPU, batching decode, TTFT vs TPS, chunked prefill, and production patterns |
| [4](track-1-modern-llm-training/04-long-context-pathologies/README.md) | **Long Context Pathologies** | Lost in the middle, three causes, the score-matrix wall, sliding windows, four position fixes, needle-in-a-haystack tests, and production patterns |
| [5](track-1-modern-llm-training/05-rotary-position-embeddings/README.md) | **Rotary Position Embeddings** | Rotating pairs, the relative-position property, absolute vs relative, the frequency spectrum, what training sees, position interpolation, NTK and YaRN |
| [6](track-1-modern-llm-training/06-tokenization-tradeoffs/README.md) | **Tokenization Trade-offs** | Three ways to cut text, embedding memory, vocab share by model size, the multilingual tax, byte fallback, common failures, and choosing a vocabulary size |
| [7](track-1-modern-llm-training/07-bpe-vocab-sizing/README.md) | **BPE Vocab Sizing** | The BPE loop, a worked tiny example, compression ratio, the compression curve, cost vs benefit, domain mismatch, language costs, and diagnosing blow-ups |
| [8](track-1-modern-llm-training/08-data-mixtures-and-contamination/README.md) | **Data Mixtures and Contamination** | Mixture weights, zero-sum trade-offs, the cleaning funnel, MinHash and LSH, dedup ROI, filtering failures, contamination types and checks, and the data wall |
| [9](track-1-modern-llm-training/09-grouped-query-attention/README.md) | **Grouped Query Attention** | MHA vs GQA vs MQA, the Llama 2 70B numbers, smaller projections, how GQA runs, tensor-parallel fit, working back from memory, and failure modes |
| [10](track-1-modern-llm-training/10-mixture-of-experts/README.md) | **Mixture of Experts** | The MoE layer, total vs active parameters, routing strategies, expert collapse, the balancing loss, capacity and dropped tokens, all-to-all, and when MoE pays off |
| [11](track-1-modern-llm-training/11-capstone-design-a-120m-llm/README.md) | **Capstone: Design a 120M LLM** | The brief, the architecture, counting parameters, vocab share, KV cache, the 6ND training time, training memory, pre-run checks, a NaN diagnosis, and size vs data |

## Track 2: Distributed Training

| Part | Topic | What it covers |
|---|---|---|
| [1](track-2-distributed-training/01-the-single-gpu-wall/README.md) | **The Single-GPU Wall** | The four memory pools, 16 bytes per parameter, sizes vs GPU count, activation growth, reading an OOM, and why single-GPU tricks aren't enough |
| [2](track-2-distributed-training/02-memory-anatomy-of-training/README.md) | **Memory Anatomy of Training** | The four components, why FP32 master weights exist, optimizer bytes by method, a 70B budget, and activation checkpointing |
| [3](track-2-distributed-training/03-the-parallelism-zoo/README.md) | **The Parallelism Zoo** | The three strategies, choosing between them, a comparison table, and ways to lay out 70B on 64 GPUs |
| [4](track-2-distributed-training/04-allreduce-deep-dive/README.md) | **AllReduce Deep Dive** | What AllReduce does, naive vs ring, the two ring phases, the 2(N−1)/N cost, ring vs tree, and hierarchical AllReduce |
| [5](track-2-distributed-training/05-allgather-and-reducescatter/README.md) | **AllGather and ReduceScatter** | AllGather and ReduceScatter, AllReduce as their sum, cost per GPU, and how FSDP uses them per layer |
| [6](track-2-distributed-training/06-bandwidth-vs-latency/README.md) | **Bandwidth vs Latency** | The two costs of a message, NVLink vs PCIe vs InfiniBand, why buckets help, and flat vs hierarchical rings |
| [7](track-2-distributed-training/07-communication-overlap/README.md) | **Communication Overlap** | Sequential vs overlapped backward, compute and communication streams, bucket size, FSDP prefetch, and skipping syncs during accumulation |
| [8](track-2-distributed-training/08-ddp-from-scratch/README.md) | **DDP from Scratch** | DDP's phases, why copies stay identical, naive vs bucketed sync, hooks, and three failure modes |
| [9](track-2-distributed-training/09-gradient-synchronization/README.md) | **Gradient Synchronization** | Synchronous vs asynchronous SGD, local SGD, gradient compression, the unused-parameter hang, and syncing in mixed precision |
| [10](track-2-distributed-training/10-fsdp-sharding-everything/README.md) | **FSDP: Sharding Everything** | DDP vs FSDP for 70B, one FSDP step, the four sharding strategies, communication cost, and common pitfalls |
| [11](track-2-distributed-training/11-tensor-parallelism-basics/README.md) | **Tensor Parallelism Basics** | Column vs row splitting, the column-then-row pattern, communication per block, and why TP stays in one node |
| [12](track-2-distributed-training/12-tp-for-attention/README.md) | **TP for Attention** | Heads split across GPUs, one AllReduce per attention block, the head divisibility rule, and GQA with tensor parallelism |
| [13](track-2-distributed-training/13-pipeline-parallelism/README.md) | **Pipeline Parallelism** | Layers as stages, the one-batch bubble, filling the pipe with micro-batches, the bubble curve, and common pitfalls |
| [14](track-2-distributed-training/14-the-pipeline-bubble/README.md) | **The Pipeline Bubble** | GPipe, 1F1B, interleaved 1F1B, a comparison table, and the GPU-days a bubble costs |
| [15](track-2-distributed-training/15-3d-parallelism-design/README.md) | **3D Parallelism Design** | Matching parallelism to links, a TP 8 × PP 4 × DP 2 layout, the hard rules, memory per GPU, and trading one dial against another |
| [16](track-2-distributed-training/16-deepspeed-zero-stages/README.md) | **DeepSpeed ZeRO Stages** | What each ZeRO stage shards, memory per GPU for a 7.5B model on 64 GPUs, communication cost, and choosing a stage |
| [17](track-2-distributed-training/17-megatron-lm-patterns/README.md) | **Megatron-LM Patterns** | The column-row block, sequence parallelism, context (ring) parallelism, and selective activation recomputation |
| [18](track-2-distributed-training/18-memory-optimization-stack/README.md) | **Memory Optimization Stack** | Applying optimizations in order, what each layer stores, checkpointing trade-offs, the cost of offloading, and clashing combinations |
| [19](track-2-distributed-training/19-fault-tolerance-and-elastic-training/README.md) | **Fault Tolerance and Elastic Training** | The odds of failure at scale, choosing a checkpoint interval, what to save, how failures are detected, and elastic training |
| [20](track-2-distributed-training/20-debugging-distributed-hell/README.md) | **Debugging Distributed Hell** | Three kinds of distributed bug, finding a hang, catching desync with checksums, and diagnosing poor scaling |
| [21](track-2-distributed-training/21-capstone-simulate-7b-training/README.md) | **Capstone: Simulate 7B Training** | The brief, which ZeRO stage fits, gradient traffic, training time with 6ND, and a pre-launch checklist |

## Track 3: Scaling Laws and Compute

| Part | Topic | What it covers |
|---|---|---|
| [1](track-3-scaling-laws-and-compute/01-the-scaling-hypothesis/README.md) | **The Scaling Hypothesis** | Before and after scaling laws, the smooth loss curve, and the compute equation |
| [2](track-3-scaling-laws-and-compute/02-fitting-power-laws-from-data/README.md) | **Fitting Power Laws from Data** | Why log-log, uncertainty in α, and how to spread pilots |
| [3](track-3-scaling-laws-and-compute/03-uncertainty-and-prediction-intervals/README.md) | **Uncertainty and Prediction Intervals** | Confidence vs prediction intervals, the 10× extrapolation rule, and validating during the main run |
| [4](track-3-scaling-laws-and-compute/04-kaplan-et-al-the-original-scaling-laws/README.md) | **Kaplan et al.: The Original Scaling Laws** | Kaplan's N ∝ C^0.73 split, the fitted exponents, and the setup that shaped the result |
| [5](track-3-scaling-laws-and-compute/05-hoffmann-chinchilla-the-revision/README.md) | **Hoffmann / Chinchilla: The Revision** | N and D both ∝ √C, the IsoFLOP method, and GPT-3, Gopher and Chinchilla compared |
| [6](track-3-scaling-laws-and-compute/06-kaplan-vs-hoffmann-the-full-comparison/README.md) | **Kaplan vs Hoffmann: The Full Comparison** | Kaplan vs Hoffmann compared, and four situations where neither split is right |
| [7](track-3-scaling-laws-and-compute/07-flops-estimation-the-6nd-rule/README.md) | **FLOPs Estimation: The 6ND Rule** | Deriving 6ND, converting to GPU-hours, and three corrections |
| [8](track-3-scaling-laws-and-compute/08-cost-modeling-from-flops-to-dollars/README.md) | **Cost Modeling: From FLOPs to Dollars** | From GPU-hours to dollars, costs beyond the final run, and cloud vs on-premises |
| [9](track-3-scaling-laws-and-compute/09-budget-planning-allocating-limited-compute/README.md) | **Budget Planning: Allocating Limited Compute** | Pilot, tuning, main and reserve shares, early-stopping checks, and compute-optimal size from a budget |
| [10](track-3-scaling-laws-and-compute/10-data-constrained-scaling/README.md) | **Data-Constrained Scaling** | Two regimes, the value of repeated epochs, and what to do when data is short |
| [11](track-3-scaling-laws-and-compute/11-epoch-degradation-the-cost-of-repetition/README.md) | **Epoch Degradation: The Cost of Repetition** | How the value of each epoch falls, reporting unique tokens, and a planning check |
| [12](track-3-scaling-laws-and-compute/12-data-quality-vs-quantity/README.md) | **Data Quality vs Quantity** | Why quality wins, a deduplication and filtering pipeline, and where data work pays off |
| [13](track-3-scaling-laws-and-compute/13-training-vs-inference-cost/README.md) | **Training vs Inference Cost** | Training vs inference cost, when serving overtakes training, and the inputs that matter |
| [14](track-3-scaling-laws-and-compute/14-inference-optimal-training/README.md) | **Inference-Optimal Training** | Inference-optimal objectives, tokens per parameter in Llama models, and the limits of shrinking |
| [15](track-3-scaling-laws-and-compute/15-test-time-compute-inference-scaling-laws/README.md) | **Test-Time Compute: Inference Scaling Laws** | Two places to spend compute, best-of-N with a verifier, and choosing between them |
| [16](track-3-scaling-laws-and-compute/16-quantization-scaling-laws/README.md) | **Quantization Scaling Laws** | Weight memory by precision, the quality knee near 4 bits, and choosing model size under a memory budget |
| [17](track-3-scaling-laws-and-compute/17-emergent-capabilities-the-claim/README.md) | **Emergent Capabilities: The Claim** | The emergence claim, the classic plot, and the measurement choices that made it persuasive |
| [18](track-3-scaling-laws-and-compute/18-debunking-emergence-the-reality/README.md) | **Debunking Emergence: The Reality** | Why multi-step tasks look sudden, re-scoring with continuous metrics, and checking a claim |
| [19](track-3-scaling-laws-and-compute/19-multimodal-scaling-laws/README.md) | **Multimodal Scaling Laws** | Text vs image scaling, three ways to build a vision-language model, and what transfers |
| [20](track-3-scaling-laws-and-compute/20-beyond-text-scaling-new-domains/README.md) | **Beyond Text: Scaling New Domains** | Exponents by domain, fitting a law for a new domain, and splitting tokens across domains |
| [21](track-3-scaling-laws-and-compute/21-capstone-part-1-design-a-training-plan/README.md) | **Capstone Part 1: Design a Training Plan** | The planning flow, three ways to split one budget, and planned responses to problems |
| [22](track-3-scaling-laws-and-compute/22-capstone-part-2-analyze-a-real-paper/README.md) | **Capstone Part 2: Analyze a Real Paper** | Classifying scaling papers and a five-question critical-reading checklist |
| [23](track-3-scaling-laws-and-compute/23-capstone-part-3-build-a-cost-estimator/README.md) | **Capstone Part 3: Build a Cost Estimator** | The estimator chain, three worked runs, and which inputs move the answer most |

## Track 4: Post-Training and Alignment

| Part | Topic | What it covers |
|---|---|---|
| [1](track-4-post-training-and-alignment/01-why-post-training/README.md) | **Why Post-Training: The Gap Between Capable and Useful** | How base models fail, the SFT → reward model → RL pipeline, and the InstructGPT result |
| [2](track-4-post-training-and-alignment/02-data-formats-and-collection/README.md) | **Data Formats and Collection** | Three kinds of data, chat templates and their pitfalls, and loss masking |
| [3](track-4-post-training-and-alignment/03-sft-fundamentals/README.md) | **SFT Fundamentals** | What SFT optimizes, SFT vs pretraining settings, and three failure modes |
| [4](track-4-post-training-and-alignment/04-catastrophic-forgetting/README.md) | **Catastrophic Forgetting** | Causes of forgetting, lower LR, replay, EWC and LoRA, and before-and-after evals |
| [5](track-4-post-training-and-alignment/05-data-quality-for-sft/README.md) | **Data Quality for SFT** | The LIMA result, why inconsistent examples hurt, and filtering methods and their risks |
| [6](track-4-post-training-and-alignment/06-efficient-fine-tuning-lora-and-beyond/README.md) | **Efficient Fine-Tuning: LoRA and Beyond** | W + BA, training state for full vs LoRA vs QLoRA, and rank, α and layer choices |
| [7](track-4-post-training-and-alignment/07-reward-model-architecture/README.md) | **Reward Model Architecture** | The scalar-head architecture, turning reward gaps into preferences, and the training loss |
| [8](track-4-post-training-and-alignment/08-reward-model-training-dynamics/README.md) | **Reward Model Training Dynamics** | Why rewards are relative, the cost and quality of label sources, and training pitfalls |
| [9](track-4-post-training-and-alignment/09-evaluating-reward-models/README.md) | **Evaluating Reward Models** | Why accuracy misleads, calibration plots, and four stress tests |
| [10](track-4-post-training-and-alignment/10-policy-gradient-fundamentals/README.md) | **Policy Gradient Fundamentals** | REINFORCE, the variance problem and baselines, and the need for trust regions |
| [11](track-4-post-training-and-alignment/11-ppo-derivation-trust-regions-made-simple/README.md) | **PPO Derivation: Trust Regions Made Simple** | Reusing samples with ratios, the clipped surrogate objective, and the three-term PPO loss |
| [12](track-4-post-training-and-alignment/12-advantage-estimation-gae/README.md) | **Advantage Estimation: GAE** | Reward vs advantage, the bias-variance trade in estimators, and how GAE works for language models |
| [13](track-4-post-training-and-alignment/13-kl-penalty-and-reference-models/README.md) | **KL Penalty and Reference Models** | The KL-regularized objective, too-small and too-large β, and adaptive control |
| [14](track-4-post-training-and-alignment/14-practical-rlhf/README.md) | **Practical RLHF** | One RLHF iteration, starting hyperparameters, and the signals that reveal reward hacking |
| [15](track-4-post-training-and-alignment/15-dpo-derivation-the-closed-form-solution/README.md) | **DPO Derivation: The Closed-Form Solution** | Deriving DPO in three steps, the loss in words, and the models it needs |
| [16](track-4-post-training-and-alignment/16-dpo-vs-rlhf-tradeoffs-in-practice/README.md) | **DPO vs RLHF: Trade-offs in Practice** | Models, stability, data and quality compared, plus when to choose each |
| [17](track-4-post-training-and-alignment/17-the-preference-optimization-zoo/README.md) | **The Preference Optimization Zoo** | DPO, IPO, KTO, ORPO and SimPO compared, and matching method to problem |
| [18](track-4-post-training-and-alignment/18-constitutional-ai-anthropics-approach/README.md) | **Constitutional AI: Anthropic's Approach** | Critique-revise SFT, AI preferences for RL, principle design, and the limits of self-critique |
| [19](track-4-post-training-and-alignment/19-rlaif-ai-feedback-at-scale/README.md) | **RLAIF: AI Feedback at Scale** | AI-labelled preferences, human vs AI vs hybrid cost, and where AI judges go wrong |
| [20](track-4-post-training-and-alignment/20-scaling-oversight-beyond-human-feedback/README.md) | **Scaling Oversight: Beyond Human Feedback** | Why human feedback stops scaling, approaches to scalable oversight, and how errors compound |
| [21](track-4-post-training-and-alignment/21-alignment-evaluation-measuring-hhh/README.md) | **Alignment Evaluation: Measuring HHH** | Over-refusal vs over-compliance, a four-part eval suite, and the red-teaming loop |
| [22](track-4-post-training-and-alignment/22-iteration-and-deployment-the-alignment-feedback-loop/README.md) | **Iteration and Deployment: The Alignment Feedback Loop** | Collect-filter-prioritize-fix, patching vs retraining, and testing with real users |
| [23](track-4-post-training-and-alignment/23-capstone-part-1-full-pipeline-sft-to-dpo/README.md) | **Capstone Part 1: Full Pipeline, SFT to DPO** | Base → LoRA SFT → preference pairs → DPO → evaluation, memory, and stage checks |
| [24](track-4-post-training-and-alignment/24-capstone-part-2-evaluate-and-iterate/README.md) | **Capstone Part 2: Evaluate and Iterate** | Quantitative and qualitative evaluation, failure breakdowns, and one-change-at-a-time cycles |

## Track 5: Inference at Scale

| Part | Topic | What it covers |
|---|---|---|
| [1](track-5-inference-at-scale/01-why-inference-is-different-from-training/README.md) | **Why Inference Is Different from Training** | Arithmetic intensity of decode, how serving differs from training, and the four main levers |
| [2](track-5-inference-at-scale/02-metrics-that-matter/README.md) | **Metrics That Matter** | TTFT, ITL, end-to-end latency and throughput, why p99 matters, and queueing near capacity |
| [3](track-5-inference-at-scale/03-anatomy-of-a-single-request/README.md) | **Anatomy of a Single Request** | Five stages of a request, prefill vs decode by request shape, and simulating capacity |
| [4](track-5-inference-at-scale/04-kv-cache-revisited-serving-perspective/README.md) | **KV Cache Revisited: Serving Perspective** | How much reserving for the max wastes, how memory fragments, and allocating on demand |
| [5](track-5-inference-at-scale/05-pagedattention-virtual-memory-for-attention/README.md) | **PagedAttention: Virtual Memory for Attention** | Logical-to-physical block tables, memory efficiency vs reservation, and copy-on-write sharing |
| [6](track-5-inference-at-scale/06-memory-management-os-concepts-for-llm-serving/README.md) | **Memory Management: OS Concepts for LLM Serving** | The OS-to-serving mapping, freeing memory by swapping or recomputing, and why utilization can mislead |
| [7](track-5-inference-at-scale/07-continuous-batching-the-key-to-throughput/README.md) | **Continuous Batching: The Key to Throughput** | The static batching timeline, the continuous batching timeline, and why decode steps allow it |
| [8](track-5-inference-at-scale/08-scheduling-strategies/README.md) | **Scheduling Strategies** | FCFS, SJF, priority and fair share, a worked waiting-time example, and aging |
| [9](track-5-inference-at-scale/09-iteration-level-batching-the-vllm-insight/README.md) | **Iteration-Level Batching: The vLLM Insight** | How a big prefill blocks decoding, a worked token budget, and choosing chunk size |
| [10](track-5-inference-at-scale/10-vllm-architecture-overview/README.md) | **vLLM Architecture Overview** | API server, engine, scheduler, block manager and workers, why async, and the settings that matter |
| [11](track-5-inference-at-scale/11-the-vllm-scheduler-deep-dive/README.md) | **The vLLM Scheduler Deep Dive** | Running, preempt, resume and admit, slot and token limits, and one worked scheduling step |
| [12](track-5-inference-at-scale/12-engine-deep-dive-where-compute-happens/README.md) | **Engine Deep Dive: Where Compute Happens** | Preparing inputs, forward, sampling and update, fused vs naive attention, and launch overhead |
| [13](track-5-inference-at-scale/13-speculative-decoding-trading-draft-compute-for-latency/README.md) | **Speculative Decoding: Trading Draft Compute for Latency** | The draft-verify-accept loop, acceptance rate math, and conditions for a speed-up |
| [14](track-5-inference-at-scale/14-prefix-caching-shared-prompts-shared-compute/README.md) | **Prefix Caching: Shared Prompts, Shared Compute** | The cost of repeated system prompts, chained block hashes, and pitfalls |
| [15](track-5-inference-at-scale/15-quantization-for-serving-memory-vs-quality/README.md) | **Quantization for Serving: Memory vs Quality** | Weight memory by precision, decode speed from fewer bytes, and FP8, INT8, GPTQ/AWQ and GGUF |
| [16](track-5-inference-at-scale/16-kv-cache-compression-squeezing-more-sequences/README.md) | **KV Cache Compression: Squeezing More Sequences** | Doubling concurrency with INT8 KV, four compression methods, and per-tensor vs per-channel scales |
| [17](track-5-inference-at-scale/17-tensor-parallelism-for-inference/README.md) | **Tensor Parallelism for Inference** | Fitting and speeding up decode, per-token AllReduces, and TP degree vs speed-up |
| [18](track-5-inference-at-scale/18-pipeline-serving-when-tp-doesnt-scale/README.md) | **Pipeline Serving: When TP Doesn't Scale** | Comparing TP and PP between nodes, idle share vs requests in flight, and TP-inside/PP-across layouts |
| [19](track-5-inference-at-scale/19-load-balancing-multi-instance-serving/README.md) | **Load Balancing: Multi-Instance Serving** | Round robin, least-loaded and prefix-aware routing, consistent hashing, and bounded affinity |
| [20](track-5-inference-at-scale/20-cost-modeling-the-business-of-serving/README.md) | **Cost Modeling: The Business of Serving** | Three illustrative serving setups, compute vs other costs, and five cost levers |
| [21](track-5-inference-at-scale/21-monitoring-and-debugging-finding-the-bottleneck/README.md) | **Monitoring and Debugging: Finding the Bottleneck** | Reading slow TTFT, ITL, queues and p99 spikes, a five-step routine, and alert design |
| [22](track-5-inference-at-scale/22-deployment-patterns-architectures-for-production/README.md) | **Deployment Patterns: Architectures for Production** | Routing by difficulty, staged rollouts with rollback rules, and sharing one base across adapters |
| [23](track-5-inference-at-scale/23-capstone-part-a-design-inference-system/README.md) | **Capstone Part A: Design an Inference System** | Targets and constraints, weights and KV per request, and choosing TP and replica count |
| [24](track-5-inference-at-scale/24-capstone-part-b-optimize-and-benchmark/README.md) | **Capstone Part B: Optimize and Benchmark** | End-to-end latency and Little's law, four benchmark mistakes, and one-lever-at-a-time optimization |

## Track 6: Mechanistic Interpretability

| Part | Topic | What it covers |
|---|---|---|
| [1](track-6-mechanistic-interpretability/01-why-mechanistic-interpretability/README.md) | **Why Mechanistic Interpretability?** | Behaviour vs representation vs mechanism, the reasons to look inside, and a preview of the IOI circuit |
| [2](track-6-mechanistic-interpretability/02-hooks-and-activation-access/README.md) | **Hooks and Activation Access** | Forward hooks, capture/ablate/patch patterns, and removing hooks safely |
| [3](track-6-mechanistic-interpretability/03-transformerlens-deep-dive/README.md) | **TransformerLens Deep Dive** | Named hook points, reading the activation cache, and GPT-2 small's dimensions |
| [4](track-6-mechanistic-interpretability/04-linear-probes-the-simplest-tool/README.md) | **Linear Probes: The Simplest Tool** | The probing recipe, accuracy across layers, and why linear probes are preferred |
| [5](track-6-mechanistic-interpretability/05-probing-methodology/README.md) | **Probing Methodology** | Majority and word-identity baselines, control tasks and selectivity, and a probing checklist |
| [6](track-6-mechanistic-interpretability/06-the-limits-of-probing/README.md) | **The Limits of Probing** | Why readable doesn't mean used, linear vs MLP probes, and the path from probing to patching |
| [7](track-6-mechanistic-interpretability/07-attention-patterns/README.md) | **Attention Patterns** | Previous-token, sink, duplicate and induction patterns, weight vs value, and attention sinks |
| [8](track-6-mechanistic-interpretability/08-qk-and-ov-circuits/README.md) | **QK and OV Circuits** | W_Q W_Kᵀ and W_V W_O, rank at most 64 in GPT-2 small, and reading copying and induction heads |
| [9](track-6-mechanistic-interpretability/09-attention-as-information-movement/README.md) | **Attention as Information Movement** | The residual stream view, direct logit attribution and composition, and attention vs MLP roles |
| [10](track-6-mechanistic-interpretability/10-neurons-and-features/README.md) | **Neurons and Features** | Neurons in GPT-2 small, directions as features, and three ways to interpret a direction |
| [11](track-6-mechanistic-interpretability/11-superposition/README.md) | **Superposition** | More features than dimensions, typical cosine of random directions, and why sparsity makes interference tolerable |
| [12](track-6-mechanistic-interpretability/12-polysemanticity/README.md) | **Polysemanticity** | Monosemantic and polysemantic neurons, six features in three dimensions, and why neuron analysis breaks |
| [13](track-6-mechanistic-interpretability/13-sparse-autoencoders/README.md) | **Sparse Autoencoders** | Encode-sparse code-decode, reconstruction vs sparsity, and results from Anthropic's SAE work |
| [14](track-6-mechanistic-interpretability/14-activation-patching/README.md) | **Activation Patching** | Clean/corrupted/patched runs, logit-difference recovery, and interaction and redundancy traps |
| [15](track-6-mechanistic-interpretability/15-path-patching/README.md) | **Path Patching** | Patching one route, editing a receiver's input, and a worked example of finding an edge |
| [16](track-6-mechanistic-interpretability/16-ablations-and-knockouts/README.md) | **Ablations and Knockouts** | Ways to remove a component, interpreting effect sizes, and self-repair by backup heads |
| [17](track-6-mechanistic-interpretability/17-induction-heads/README.md) | **Induction Heads** | The A B … A → B pattern, previous-token plus induction composition, and the link to in-context learning |
| [18](track-6-mechanistic-interpretability/18-the-ioi-circuit/README.md) | **The IOI Circuit** | The IOI task, duplicate detection to name moving, and what the circuit teaches |
| [19](track-6-mechanistic-interpretability/19-circuit-validation/README.md) | **Circuit Validation** | Faithfulness, completeness and minimality, a circuit-only check, and predictive tests |
| [20](track-6-mechanistic-interpretability/20-what-interpretability-cant-tell-you/README.md) | **What Interpretability Can't Tell You** | The unexplained share, why manual analysis doesn't scale, and what explanations can't promise |
| [21](track-6-mechanistic-interpretability/21-scaling-interpretability-gpt-2-to-gpt-4/README.md) | **Scaling Interpretability: GPT-2 to GPT-4** | Studied vs deployed model sizes, which findings carry over, and approaches for large models |
| [22](track-6-mechanistic-interpretability/22-research-frontiers-in-mechanistic-interpretability/README.md) | **Research Frontiers in Mechanistic Interpretability** | Why methods get expensive, five research directions, and a path into research |
| [23](track-6-mechanistic-interpretability/23-capstone-project-end-to-end-circuit-discovery/README.md) | **Capstone Project: End-to-End Circuit Discovery** | The greater-than task, the attribute-patch-trace workflow, and testable hypotheses |
| [24](track-6-mechanistic-interpretability/24-capstone-project-validate-and-document-like-a-research-paper/README.md) | **Capstone Project: Validate and Document Like a Research Paper** | From attention plots to predictive tests, a five-check protocol, and a paper-style write-up |

All diagrams are original and live in each part's `images/` folder, with editable SVG versions in `images/src/`.
