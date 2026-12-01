# Speculative Decoding: Trading Draft Compute for Latency

How a small model's guesses, checked in one pass by the big model, cut latency without changing outputs.

![Cover](images/cover.png)

*Track 5: Inference at Scale · Part 13 of 24 · [All parts](../README.md)*

---

## The big idea

A small draft model proposes K tokens and the large model checks them all in one pass, which costs about the same as generating one. The speed-up depends on how often guesses are accepted, often 2-3× in practice.

---

## Guess, then check

![Draft and verify](images/draft-verify.png)

Speculative decoding lets a small model guess several tokens, then has the big model check them all at once.

Checking K tokens takes about as long as generating one, because decode is limited by reading weights, not by math. Every accepted guess is a token the big model didn't have to generate on its own. A rejection-sampling rule makes the output follow exactly the big model's distribution.

![Expected tokens per check](images/acceptance.png)

The gain depends on how often the draft model guesses right.

If each guess is accepted with probability α, one big-model pass yields on average (1 − α^(K+1)) ÷ (1 − α) tokens. With K = 4, that's about 1.9 tokens at α = 0.5 and 4.1 at α = 0.9. The draft model's own cost comes out of that, which is why the speed-up in practice is often 2-3×.

![When it helps](images/when.png)

Speculation helps most for large models on predictable text at small batch sizes.

The draft must share the target's tokenizer and be much cheaper. At large batch sizes the GPU has less idle compute, so the gain shrinks.

---

## Summary

- Draft K tokens cheaply; verify all K in one big-model pass.
- Verification costs about one decode step.
- Tokens per pass = (1 − α^(K+1)) ÷ (1 − α).
- Best for big models, predictable text and small batches.

---

**Previous:** [Part 12: Engine Deep Dive: Where Compute Happens](../12-engine-deep-dive-where-compute-happens/README.md) · **Next:** [Part 14: Prefix Caching: Shared Prompts, Shared Compute](../14-prefix-caching-shared-prompts-shared-compute/README.md) · [All parts](../README.md)
