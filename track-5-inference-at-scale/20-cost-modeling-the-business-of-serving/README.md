# Cost Modeling: The Business of Serving

How to compute cost per million tokens, where the money goes, and the levers that move it.

![Cover](images/cover.png)

*Track 5: Inference at Scale · Part 20 of 24 · [All parts](../README.md)*

---

## The big idea

Cost per million tokens is GPU cost per hour divided by tokens per hour. Batching and quantization move it most, then prefix caching, smaller models for easy queries, and autoscaling.

---

## The business of serving

![Cost per million tokens](images/per-million.png)

The number that matters to the business is cost per million tokens.

It's the hourly cost of the GPUs divided by the tokens they produce per hour. Fewer GPUs per replica, through quantization, and bigger batches, through better scheduling, both lower it. Batching improvements often matter as much as hardware.

![Where the money goes](images/breakdown.png)

Compute is most of the bill, but not all of it.

In the course's rough breakdown, compute is 60-80%, networking 5-15%, storage a few percent and operations, including engineering and monitoring, 10-20%. Idle capacity kept for peaks also counts.

![The cost levers](images/levers.png)

A handful of levers move serving cost the most.

Better batching and quantization usually give the biggest gains. Prefix caching helps when prompts share context. Routing easy questions to a smaller model and scaling replicas with traffic cut the rest.

---

## Summary

- $/M tokens = GPUs × $/hour ÷ tokens per hour × 10⁶.
- Compute is most of the bill, not all of it.
- Batching and quantization are the biggest levers.
- Route easy queries to smaller models; autoscale.

---

**Previous:** [Part 19: Load Balancing: Multi-Instance Serving](../19-load-balancing-multi-instance-serving/README.md) · **Next:** [Part 21: Monitoring and Debugging: Finding the Bottleneck](../21-monitoring-and-debugging-finding-the-bottleneck/README.md) · [All parts](../README.md)
