# Iteration-Level Batching: The vLLM Insight

How chunked prefill and a per-step token budget keep long prompts from stalling everyone.

![Cover](images/cover.png)

*Track 5: Inference at Scale · Part 9 of 24 · [All parts](../README.md)*

---

## The big idea

Each step has a token budget. Running sequences take one token each for decode, and the rest goes to prefill chunks for new requests. Chunking long prompts keeps existing streams smooth.

---

## Mixing prefill and decode

![A big prefill blocks everyone](images/blocking.png)

A long prompt's prefill can stall every sequence that's already generating.

If a 2K-token prefill takes about 100 ms, 32 running users see a 100 ms pause in their stream. Splitting the prefill into chunks of a few hundred tokens and running decode steps between them keeps everyone moving.

![The token budget](images/budget.png)

Schedulers give each step a token budget, shared between decode and prefill.

Every running sequence needs one token for its decode step. Whatever is left can go to prefill chunks for new requests. A bigger budget admits new requests faster but makes each step slower.

![Choosing the chunk size](images/chunk-size.png)

The chunk size trades the first-token time of new requests against smooth streaming for current ones.

Small chunks protect running streams. Large chunks get new users their first token sooner. The right value depends on whether your traffic is mostly long prompts or long answers.

---

## Summary

- One long prefill can pause every running stream.
- Chunk prefill and interleave decode steps.
- Budget per step = decode tokens + prefill chunks.
- Small chunks: smooth streams. Large chunks: faster first token.

---

**Previous:** [Part 8: Scheduling Strategies](../08-scheduling-strategies/README.md) · **Next:** [Part 10: vLLM Architecture Overview](../10-vllm-architecture-overview/README.md) · [All parts](../README.md)
