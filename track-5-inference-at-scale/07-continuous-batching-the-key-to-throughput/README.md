# Continuous Batching: The Key to Throughput

Why letting requests join and leave the batch at every step keeps the GPU busy.

![Cover](images/cover.png)

*Track 5: Inference at Scale · Part 7 of 24 · [All parts](../README.md)*

---

## The big idea

Static batching holds every request until the longest finishes. Continuous batching refills a slot as soon as a request ends, at every decoding step, so no capacity idles while work waits.

---

## Batching per step, not per batch

![Static batching](images/static.png)

With static batching, a batch enters together and leaves together, so short requests wait for the longest one.

If one request generates 2,000 tokens and the others 50, the short ones are held until the long one finishes, and their slots sit idle the whole time.

![Continuous batching](images/continuous.png)

Continuous batching decides the batch at every decoding step.

When a request finishes, its slot is filled by a waiting request on the next step. No slot idles while work is waiting. The Orca paper introduced this iteration-level scheduling, and vLLM's benchmarks report large throughput gains over static batching, especially when output lengths vary a lot.

![Why it's possible](images/why-works.png)

It works because each decoding step only needs each sequence's latest token and its own KV cache.

Sequences of different lengths can share a step, and a new one can join at any step after its prefill. That's what makes per-step scheduling natural for language models.

---

## Summary

- Static batches leave together, so short requests wait.
- Continuous batching refills slots at every step.
- Each step needs only the last token and the KV cache.
- Gains are largest when output lengths vary.

---

**Previous:** [Part 6: Memory Management: OS Concepts for LLM Serving](../06-memory-management-os-concepts-for-llm-serving/README.md) · **Next:** [Part 8: Scheduling Strategies](../08-scheduling-strategies/README.md) · [All parts](../README.md)
