# Monitoring and Debugging: Finding the Bottleneck

How to read serving symptoms, find the bottleneck, and alert on what users feel.

![Cover](images/cover.png)

*Track 5: Inference at Scale · Part 21 of 24 · [All parts](../README.md)*

---

## The big idea

Map each symptom to a stage: prefill, KV memory, scheduler or bursts. Measure percentiles by stage, check memory and GPU activity, change one thing at a time, and alert on user-facing symptoms with runbooks.

---

## Finding the bottleneck

![Symptom to cause](images/symptoms.png)

Each kind of slowdown points to a different part of the system.

Slow first tokens that grow with prompt length mean prefill. Slow streaming with full KV memory means preemption. Long queues while the GPU is idle point to the scheduler or CPU-side work. Spikes only in p99 usually come from bursts, very long prompts or pauses.

![A debugging routine](images/method.png)

A fixed routine finds most serving bottlenecks.

Start from percentiles, split the time by stage, check KV memory and preemption counts, then see whether the GPU is busy during the slow stage. Change one setting at a time.

![Good alerts](images/alerts.png)

Alert on what users feel, and make every alert actionable.

Alert on p99 latency and errors, not on internal causes. Link each alert to a runbook. Tie alerts to the rate at which you're using up your SLO's error budget. An alert that fires every day will be ignored, so fix its threshold.

---

## Summary

- Map symptoms to prefill, KV memory, scheduler or bursts.
- Measure percentiles per stage.
- Change one setting at a time.
- Alert on symptoms, with runbooks and error budgets.

---

**Previous:** [Part 20: Cost Modeling: The Business of Serving](../20-cost-modeling-the-business-of-serving/README.md) · **Next:** [Part 22: Deployment Patterns: Architectures for Production](../22-deployment-patterns-architectures-for-production/README.md) · [All parts](../README.md)
