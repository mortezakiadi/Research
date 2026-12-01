# Emergent Capabilities: The Claim

The 2022 claim that some abilities appear suddenly at scale, and why it looked convincing.

![Cover](images/cover.png)

*Track 3: Scaling Laws and Compute · Part 17 of 23 · [All parts](../README.md)*

---

## The big idea

Some benchmarks showed near-zero scores for smaller models and a sudden jump at larger ones. If real, such jumps would make scaling unpredictable. Pass/fail metrics and sparse model sizes made the case look stronger than it was.

---

## The claim

![What emergence means](images/what-emergence-means.png)

In 2022, Wei et al. described abilities that seemed to appear suddenly: near zero for smaller models, then a sharp jump past some size.

Examples included multi-digit arithmetic, some BIG-bench tasks and chain-of-thought prompting. If abilities really appeared that way, scaling laws couldn't predict them, which would make large training runs much riskier.

![Why it was convincing](images/why-convincing.png)

Several features of how models were measured made gradual change look sudden.

Pass/fail metrics score zero until a model gets everything right. Few, widely spaced model sizes hide the in-between. Plots with model size on a log axis compress the rise. [Part 18](../18-debunking-emergence-the-reality/README.md) shows what happens when you change the metric.

---

## Summary

- Emergence: near-zero, then a sudden jump past some size.
- Examples: arithmetic, BIG-bench tasks, chain of thought.
- Pass/fail metrics and sparse sizes make gradual change look sudden.
- If real, it would make scaling unpredictable.

---

**Previous:** [Part 16: Quantization Scaling Laws](../16-quantization-scaling-laws/README.md) · **Next:** [Part 18: Debunking Emergence: The Reality](../18-debunking-emergence-the-reality/README.md) · [All parts](../README.md)
