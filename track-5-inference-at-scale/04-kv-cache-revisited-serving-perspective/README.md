# KV Cache Revisited: Serving Perspective

Why reserving KV memory for the worst case wastes most of it, and what to do instead.

![Cover](images/cover.png)

*Track 5: Inference at Scale · Part 4 of 24 · [All parts](../README.md)*

---

## The big idea

Reserving KV cache for each request's maximum length wastes most of it when requests are shorter on average. Over-reservation and fragmentation cut how many requests fit. Allocating small blocks on demand fixes it.

---

## Memory per request

![Reserving the maximum wastes memory](images/prealloc.png)

The simplest server reserves KV cache for the maximum length of every request. Most of it sits empty.

If requests average 500 tokens but space is reserved for 4,096, only about 12% of the reserved memory is used. That wasted space is space other requests could have used.

![Three kinds of waste](images/fragmentation.png)

Waste comes from reserving too much and from memory breaking into unusable pieces.

A naive allocator reserves for the worst case, leaves partly filled chunks, and ends up with free memory scattered in gaps too small for a new request. The vLLM team measured that much of the KV memory in earlier systems was wasted this way.

![The fix in one line](images/fix.png)

The fix is to allocate KV memory in small blocks as each sequence grows.

That's the idea behind PagedAttention, covered in [Part 5](../05-pagedattention-virtual-memory-for-attention/README.md). Less waste means more requests fit, which means bigger batches and higher throughput.

---

## Summary

- Reserving 4K for 500-token requests uses about 12% of the space.
- Waste: over-reservation, internal and external fragmentation.
- Wasted KV memory means fewer requests per batch.
- Allocate small blocks on demand instead.

---

**Previous:** [Part 3: Anatomy of a Single Request](../03-anatomy-of-a-single-request/README.md) · **Next:** [Part 5: PagedAttention: Virtual Memory for Attention](../05-pagedattention-virtual-memory-for-attention/README.md) · [All parts](../README.md)
