# Debunking Emergence: The Reality

Why most 'emergent' jumps disappear with a better metric, and how to read such claims.

![Cover](images/cover.png)

*Track 3: Scaling Laws and Compute · Part 18 of 23 · [All parts](../README.md)*

---

## The big idea

Most emergent jumps come from pass/fail metrics on multi-step tasks. A steady per-step gain makes an all-or-nothing score leap. With partial-credit metrics, the same models improve smoothly.

---

## Change the metric, lose the jump

![Many steps make a cliff](images/multi-step.png)

A task that needs several steps right turns smooth improvement into a sudden-looking jump.

If each of 5 steps is right with probability p, the whole task is right with p⁵. At p = 0.7 that's 17%. At p = 0.9 it's 59%. A modest, steady gain per step looks like a leap in the final score.

![Schaeffer et al. (2023)](images/schaeffer.png)

Schaeffer et al. showed that many claimed emergent abilities disappear when you score with a continuous metric.

Re-scoring the same outputs with metrics that give partial credit, such as per-token accuracy or edit distance, turned most of the jumps into smooth curves. The models were improving steadily all along. The metric hid it.

![Reading an emergence claim](images/how-to-read.png)

A few questions usually tell you whether a jump is real.

Some abrupt changes may still be genuine, and researchers still debate a few. But for planning, the safer default is that underlying ability improves smoothly and predictably.

---

## Summary

- All-or-nothing tasks turn smooth gains into jumps: p = 0.7 → 17%, p = 0.9 → 59% for 5 steps.
- Continuous metrics make most claimed jumps smooth.
- Check metric, model sizes, steps and reproducibility.
- Plan as if ability improves smoothly.

---

**Previous:** [Part 17: Emergent Capabilities: The Claim](../17-emergent-capabilities-the-claim/README.md) · **Next:** [Part 19: Multimodal Scaling Laws](../19-multimodal-scaling-laws/README.md) · [All parts](../README.md)
