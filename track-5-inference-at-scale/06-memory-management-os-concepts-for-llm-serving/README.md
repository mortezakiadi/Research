# Memory Management: OS Concepts for LLM Serving

How pages, page tables, copy-on-write, swapping and preemption show up in serving engines.

![Cover](images/cover.png)

*Track 5: Inference at Scale · Part 6 of 24 · [All parts](../README.md)*

---

## The big idea

Serving engines manage KV memory the way an OS manages RAM: blocks as pages, block tables as page tables, copy-on-write for sharing, and swapping or recomputation when memory runs out. A full GPU can still mean poor latency.

---

## OS ideas in a serving engine

![Operating system ideas, reused](images/os-map.png)

LLM serving borrows heavily from how operating systems manage memory.

KV blocks play the role of pages, and each sequence's block table is its page table. Shared prefixes use copy-on-write. When memory runs out, a sequence can be swapped to CPU memory or preempted and recomputed later.

![When memory runs out](images/preempt.png)

When KV memory is full, the server pauses some sequence to make room.

It can swap that sequence's blocks out to CPU memory, or drop them and recompute them from the tokens later. Recomputing is often cheaper because prefill is fast and PCIe is slow.

![Busy isn't the same as fast](images/busy-not-fast.png)

High GPU utilization doesn't guarantee good latency.

If KV memory is always full, the server keeps preempting and resuming sequences, so the GPU is busy redoing work and p99 latency suffers. Keep some KV memory in reserve.

---

## Summary

- KV blocks are pages; block tables are page tables.
- Shared prefixes use copy-on-write.
- Out of memory: swap to CPU or recompute later.
- Keep KV headroom; constant preemption hurts p99.

---

**Previous:** [Part 5: PagedAttention: Virtual Memory for Attention](../05-pagedattention-virtual-memory-for-attention/README.md) · **Next:** [Part 7: Continuous Batching: The Key to Throughput](../07-continuous-batching-the-key-to-throughput/README.md) · [All parts](../README.md)
