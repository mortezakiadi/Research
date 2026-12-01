# Deployment Patterns: Architectures for Production

Cascades, canary rollouts and multi-adapter serving: patterns that cut cost and risk.

![Cover](images/cover.png)

*Track 5: Inference at Scale · Part 22 of 24 · [All parts](../README.md)*

---

## The big idea

Route easy queries to small models, roll out new versions in stages with automatic rollback, and serve many LoRA variants on one shared base model.

---

## Production patterns

![Model cascades](images/cascade.png)

Many deployments route easy queries to a small model and hard ones to a large one.

If 80% of queries are routine, a small model can handle them at a fraction of the cost, and the large model only sees the rest. A router or confidence check decides.

![Canary rollouts](images/canary.png)

New model versions go out gradually, with automatic rollback rules.

Traffic moves to the new version in steps, from 1% up. Rollback triggers are set in advance: for example, errors above twice the baseline, or p99 latency above 1.5× baseline for ten minutes, or containers restarting repeatedly.

![Many adapters, one base](images/multi-lora.png)

Fine-tuned variants that share a base can be served together.

Instead of three full 70B copies (420 GB), serve one 140 GB base and swap small LoRA adapters per request, about 0.5 GB each. That's roughly a third of the GPUs.

---

## Summary

- Send easy queries to a small model, hard ones to a large one.
- Roll out in stages from 1% with preset rollback triggers.
- Serve LoRA variants on one shared base.
- 3 variants of 70B: about 141 GB instead of 420 GB.

---

**Previous:** [Part 21: Monitoring and Debugging: Finding the Bottleneck](../21-monitoring-and-debugging-finding-the-bottleneck/README.md) · **Next:** [Part 23: Capstone Part A: Design an Inference System](../23-capstone-part-a-design-inference-system/README.md) · [All parts](../README.md)
