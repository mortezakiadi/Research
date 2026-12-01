# Level 1: Modern LLM Training

Short guides, full of pictures, on the design decisions inside modern language models: attention as routing, the KV cache, prefill vs decode, long context, rotary embeddings, tokenization, data mixtures, grouped-query attention and mixture of experts, ending with a capstone design. Each part explains one idea in simple words.

| Part | Topic | What it covers |
|---|---|---|
| [1](01-attention-as-routing/README.md) | **Attention as Routing** | Attention as learned routing, the five steps, the softmax budget, the causal matrix, quadratic memory, decode reads, heads, and production tricks |
| [2](02-the-kv-cache-trap/README.md) | **The KV Cache Trap** | The KV cache formula, Llama 2 7B worked through, users per GPU, long-context memory, four ways to manage the cache, an OOM diagnosis, and continuous batching |
| [3](03-prefill-vs-decode/README.md) | **Prefill vs Decode** | The two phases, arithmetic intensity of each, why decode idles the GPU, batching decode, TTFT vs TPS, chunked prefill, and production patterns |
| [4](04-long-context-pathologies/README.md) | **Long Context Pathologies** | Lost in the middle, three causes, the score-matrix wall, sliding windows, four position fixes, needle-in-a-haystack tests, and production patterns |
| [5](05-rotary-position-embeddings/README.md) | **Rotary Position Embeddings** | Rotating pairs, the relative-position property, absolute vs relative, the frequency spectrum, what training sees, position interpolation, NTK and YaRN |
| [6](06-tokenization-tradeoffs/README.md) | **Tokenization Trade-offs** | Three ways to cut text, embedding memory, vocab share by model size, the multilingual tax, byte fallback, common failures, and choosing a vocabulary size |
| [7](07-bpe-vocab-sizing/README.md) | **BPE Vocab Sizing** | The BPE loop, a worked tiny example, compression ratio, the compression curve, cost vs benefit, domain mismatch, language costs, and diagnosing blow-ups |
| [8](08-data-mixtures-and-contamination/README.md) | **Data Mixtures and Contamination** | Mixture weights, zero-sum trade-offs, the cleaning funnel, MinHash and LSH, dedup ROI, filtering failures, contamination types and checks, and the data wall |
| [9](09-grouped-query-attention/README.md) | **Grouped Query Attention** | MHA vs GQA vs MQA, the Llama 2 70B numbers, smaller projections, how GQA runs, tensor-parallel fit, working back from memory, and failure modes |
| [10](10-mixture-of-experts/README.md) | **Mixture of Experts** | The MoE layer, total vs active parameters, routing strategies, expert collapse, the balancing loss, capacity and dropped tokens, all-to-all, and when MoE pays off |
| [11](11-capstone-design-a-120m-llm/README.md) | **Capstone: Design a 120M LLM** | The brief, the architecture, counting parameters, vocab share, KV cache, the 6ND training time, training memory, pre-run checks, a NaN diagnosis, and size vs data |

All diagrams are original and live in each part's `images/` folder, with editable SVG versions in `images/src/`.

[Back to the series](../README.md)
