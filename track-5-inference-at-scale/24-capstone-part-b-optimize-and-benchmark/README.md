# Capstone Part B: Optimize and Benchmark

Benchmark a serving system honestly, then improve it one lever at a time.

![Cover](images/cover.png)

*Track 5: Inference at Scale · Part 24 of 24 · [All parts](../README.md)*

---

## The big idea

Check results with end-to-end = TTFT + (n − 1) × ITL and Little's law. Avoid uniform prompts, tiny samples, missing warmup and closed-loop-only tests. Then change one lever at a time against the targets.

---

## Benchmark honestly

![Two formulas to sanity-check](images/formulas.png)

Two simple formulas catch many benchmark mistakes.

End-to-end latency should equal TTFT plus the remaining tokens times ITL. Little's law ties throughput, latency and concurrency: if the numbers don't satisfy L = λ × W, something is mis-measured.

![Benchmark pitfalls](images/pitfalls.png)

Most misleading benchmarks share a few mistakes.

Uniform prompts hide prefill variation. Fifty requests can't estimate p99. Skipping warmup mixes in startup costs. And only testing with a fixed number of clients never shows what happens past capacity.

![Optimize one lever at a time](images/optimize.png)

Improve one lever at a time against a fixed, realistic benchmark.

Start from a baseline, then try quantization (checking quality first), batching settings, and prefix caching with routing, measuring after each. Stop when the targets from [Part 23](../23-capstone-part-a-design-inference-system/README.md) are met.

---

## Summary

- End-to-end = TTFT + (tokens − 1) × ITL.
- Little's law: requests in system = rate × time.
- Use realistic prompts, 1,000+ requests and warmup.
- Change one lever at a time.

---

**Previous:** [Part 23: Capstone Part A: Design an Inference System](../23-capstone-part-a-design-inference-system/README.md) · **Next:** [Level 6, Part 1: Why Mechanistic Interpretability?](../../track-6-mechanistic-interpretability/01-why-mechanistic-interpretability/README.md) · [All parts](../README.md)
