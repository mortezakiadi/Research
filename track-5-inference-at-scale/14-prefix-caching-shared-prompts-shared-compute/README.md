# Prefix Caching: Shared Prompts, Shared Compute

How reusing the KV cache of shared prompt prefixes removes repeated prefill work.

![Cover](images/cover.png)

*Track 5: Inference at Scale · Part 14 of 24 · [All parts](../README.md)*

---

## The big idea

System prompts and shared documents are prefilled again and again. Prefix caching hashes KV blocks, reuses those already computed, and only prefills each request's new tokens. Keep the shared part identical and at the front.

---

## Don't prefill the same thing twice

![Repeated prefill](images/waste.png)

Many requests start with the same tokens. Prefix caching computes their KV cache once and reuses it.

A 500-token system prompt in front of 1,000 requests a minute is half a million tokens of identical prefill work. With the prefix cached, each request only prefills its own new tokens.

![Matching by block hash](images/hashing.png)

Engines find shared prefixes by hashing KV blocks.

Each full block's hash covers its own tokens and everything before it. A new request walks its blocks from the start and reuses each one already in the cache, until the first mismatch.

![What breaks caching](images/breakers.png)

Caching only works if the shared part is identical, token for token, and comes first.

Put anything that changes per request, like dates or names, after the shared part. Route requests with the same prefix to the same server. And think about which cached content can safely be shared between users.

---

## Summary

- Shared prefixes are prefilled once and reused.
- Chained block hashes identify a whole prefix.
- Put changing text after the shared part.
- Route same-prefix requests to the same server.

---

**Previous:** [Part 13: Speculative Decoding: Trading Draft Compute for Latency](../13-speculative-decoding-trading-draft-compute-for-latency/README.md) · **Next:** [Part 15: Quantization for Serving: Memory vs Quality](../15-quantization-for-serving-memory-vs-quality/README.md) · [All parts](../README.md)
