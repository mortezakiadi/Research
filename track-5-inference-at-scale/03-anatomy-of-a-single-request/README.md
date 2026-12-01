# Anatomy of a Single Request

The stages a request passes through, and how prompt length moves the bottleneck.

![Cover](images/cover.png)

*Track 5: Inference at Scale · Part 3 of 24 · [All parts](../README.md)*

---

## The big idea

A request queues, is tokenized, prefilled, decoded and streamed. Short chats are dominated by decode; long-document prompts can spend seconds in prefill. Simulation shows the tail behaviour that formulas hide.

---

## Following one request

![The stages of a request](images/stages.png)

A request passes through several stages, and each one can be the bottleneck.

It waits in a queue, is tokenized, prefilled in one big pass, decoded one token at a time, then turned back into text and streamed. Knowing which stage dominates tells you what to optimize.

![Long prompts shift the cost](images/long-prompt.png)

The prompt length decides whether prefill or decode dominates.

A short chat is almost all decode. A long-document question can spend seconds in prefill before the first token, even on an empty server. These figures are illustrative; the shape of the split is what matters.

![Simulate before you scale](images/simulate.png)

Simple formulas give averages. A small simulation shows the tail.

Replaying a realistic mix of prompt lengths and bursty arrivals reveals what happens when traffic doubles for half a minute, which averages can't tell you.

---

## Summary

- Queue → tokenize → prefill → decode → stream.
- Short chats are mostly decode.
- Long prompts can spend seconds in prefill.
- Simulate bursts to see p99.

---

**Previous:** [Part 2: Metrics That Matter](../02-metrics-that-matter/README.md) · **Next:** [Part 4: KV Cache Revisited: Serving Perspective](../04-kv-cache-revisited-serving-perspective/README.md) · [All parts](../README.md)
