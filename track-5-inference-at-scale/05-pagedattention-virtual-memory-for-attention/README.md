# PagedAttention: Virtual Memory for Attention

How splitting the KV cache into blocks with a table removes most wasted memory.

![Cover](images/cover.png)

*Track 5: Inference at Scale · Part 5 of 24 · [All parts](../README.md)*

---

## The big idea

PagedAttention stores the KV cache in fixed-size blocks anywhere in memory, tracked by a per-sequence block table. Waste shrinks to each sequence's last partial block, and blocks can be shared between sequences.

---

## Virtual memory for the KV cache

![Block tables](images/block-table.png)

PagedAttention splits the KV cache into fixed-size blocks, and gives each sequence a block table, like an operating system's page table.

A 20-token request with 8-token blocks needs 3 blocks; a 26-token one needs 4. The blocks can sit anywhere in GPU memory. The attention kernel follows the block table to find each token's keys and values. Only the last block of each sequence can be partly empty.

![Waste drops to the last block](images/efficiency.png)

With blocks, the only waste is the unfilled part of each sequence's last block.

Reserving 40 tokens each for requests of 20, 26 and 4 tokens uses 50 of 120 slots, 42%. With 8-token blocks they need 3 + 4 + 1 = 8 blocks, 64 slots, so 78% is used. The vLLM paper reports waste under 4% in practice, versus much more in earlier systems.

![Blocks can be shared](images/sharing.png)

Because blocks are referenced through tables, several sequences can share them.

Sequences with the same prefix, or several samples from one prompt, point at the same physical blocks. A block is copied only when one sequence needs to change it. This is the basis of prefix caching in [Part 14](../14-prefix-caching-shared-prompts-shared-compute/README.md).

---

## Summary

- KV cache in fixed-size blocks, mapped by a block table.
- Blocks can live anywhere in GPU memory.
- Only the last block of each sequence can be partly empty.
- Shared prefixes and samples can share blocks.

---

**Previous:** [Part 4: KV Cache Revisited: Serving Perspective](../04-kv-cache-revisited-serving-perspective/README.md) · **Next:** [Part 6: Memory Management: OS Concepts for LLM Serving](../06-memory-management-os-concepts-for-llm-serving/README.md) · [All parts](../README.md)
