# Frontier AI Research Foundations

Short guides, full of pictures, about the ideas research engineers use to train and serve large language models. Each part explains one idea in simple words, with the numbers worked out.

| Track | Topic | Parts |
|---|---|---|
| [0](track-0-foundations/README.md) | **Track 0: Foundations** | Memory, precision, optimizers, backprop, initialization, scaling laws, bandwidth, debugging |
| [1](track-1-modern-llm-training/README.md) | **Track 1: Modern LLM Training** | Attention, KV cache, prefill vs decode, long context, RoPE, tokenization, BPE, data, GQA, MoE, capstone |

## Track 0: Foundations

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

## Track 1: Modern LLM Training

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

All diagrams are original and live in each part's `images/` folder, with editable SVG versions in `images/src/`.
