# The vLLM Scheduler Deep Dive

How the scheduler fills each step under slot, token and memory limits.

![Cover](images/cover.png)

*Track 5: Inference at Scale · Part 11 of 24 · [All parts](../README.md)*

---

## The big idea

Each step the scheduler keeps running sequences going, preempts if memory runs short, resumes paused ones, then admits new prompts within a token budget and a sequence limit.

---

## Inside the scheduler

![Three flows](images/flows.png)

Each step the scheduler serves running sequences first, then paused ones, then new ones.

Running sequences may each need a new block. If there aren't enough, the scheduler preempts some. If blocks have freed up, paused sequences come back. Finally, new requests are admitted as long as the token budget and blocks allow.

![Two limits per step](images/constraints.png)

A step is limited by both the number of sequences and the number of tokens.

A decode uses one slot and one token. A prefill uses one slot and its whole prompt (or one chunk of it). Both limits must hold, along with free KV blocks.

![One step, worked](images/worked.png)

Here's one step in full.

With 200 sequences decoding, 1,848 tokens and 56 slots remain. A 1,500-token prompt fits whole. The next one, 600 tokens, gets a 348-token chunk now and finishes prefill on the following step (if chunked prefill is on).

---

## Summary

- Order: running, preempt if needed, resume, admit new.
- Limits: sequence slots, token budget, free blocks.
- Decode costs 1 token; prefill costs the prompt or a chunk.
- Leftover budget after decodes goes to new prefills.

---

**Previous:** [Part 10: vLLM Architecture Overview](../10-vllm-architecture-overview/README.md) · **Next:** [Part 12: Engine Deep Dive: Where Compute Happens](../12-engine-deep-dive-where-compute-happens/README.md) · [All parts](../README.md)
