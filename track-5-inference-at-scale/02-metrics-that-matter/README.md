# Metrics That Matter

TTFT, inter-token latency, throughput and p99, and why latency explodes near capacity.

![Cover](images/cover.png)

*Track 5: Inference at Scale · Part 2 of 24 · [All parts](../README.md)*

---

## The big idea

Measure time to first token, inter-token latency and throughput, and always report p99. Latency grows like 1 ÷ (1 − utilization), so a system near capacity has terrible tails.

---

## What to measure

![The core metrics](images/metrics.png)

Serving has a few core metrics, and each maps to a part of the system.

Time to first token is mostly queueing plus prefill. Inter-token latency is decode. End-to-end latency is TTFT plus the remaining tokens times ITL: with TTFT 200 ms, ITL 40 ms and 100 tokens, that's 200 + 99 × 40 = 4,160 ms.

![Watch the tail](images/percentiles.png)

Report percentiles, especially p99, not just averages.

Long prompts, garbage-collection pauses and bursts of traffic all create slow outliers. You need at least about 1,000 requests to estimate p99 reliably.

![Queues near capacity](images/queueing.png)

Latency doesn't grow steadily with load. It explodes as utilization nears 100%.

In a simple queue, time in the system grows like 1 ÷ (1 − utilization): 2× at 50% busy, 5× at 80%, 20× at 95%. Little's law, L = λ × W, links them: at 10 requests per second and 2 seconds each, 20 requests are in the system at once. Leave headroom.

---

## Summary

- TTFT ≈ queue + prefill; ITL ≈ decode.
- End-to-end = TTFT + (tokens − 1) × ITL.
- Report p99; it needs about 1,000+ requests.
- Latency ∝ 1 ÷ (1 − utilization). Keep headroom.

---

**Previous:** [Part 1: Why Inference Is Different from Training](../01-why-inference-is-different-from-training/README.md) · **Next:** [Part 3: Anatomy of a Single Request](../03-anatomy-of-a-single-request/README.md) · [All parts](../README.md)
