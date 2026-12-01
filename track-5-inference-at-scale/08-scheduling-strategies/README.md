# Scheduling Strategies

FCFS, shortest-first, priorities and fair share: choosing which requests run next.

![Cover](images/cover.png)

*Track 5: Inference at Scale · Part 8 of 24 · [All parts](../README.md)*

---

## The big idea

When more requests wait than fit, the scheduler chooses. Shortest-first cuts average wait sharply but can starve long requests; priorities protect SLAs. Aging and per-class limits prevent starvation.

---

## Which requests run next

![Scheduling policies](images/policies.png)

With more requests waiting than slots, the scheduler has to pick.

First come, first served is fair and simple, but one long request can hold up many short ones. Shortest job first minimizes average waiting but can starve long requests. Priority classes protect important traffic. Fair share divides capacity between tenants.

![Order matters](images/sjf.png)

Running short jobs first cuts the average wait dramatically.

With jobs of length 1, 10 and 100, running the shortest first gives waits of 0, 1 and 11, an average of 4. Running the longest first gives 0, 100 and 110, an average of 70. Output length isn't known in advance, so real schedulers estimate it or use prompt length as a guide.

![Preventing starvation](images/aging.png)

Policies that favour short or important requests need a guard against starvation.

Aging raises the priority of requests the longer they wait, so even long or low-priority work eventually runs. Reserving a share of capacity per class does the same at a coarser level.

---

## Summary

- FCFS is fair but long jobs block short ones.
- Short-first: average wait 4 instead of 70 in the example.
- Priority classes protect SLAs.
- Aging and limits prevent starvation.

---

**Previous:** [Part 7: Continuous Batching: The Key to Throughput](../07-continuous-batching-the-key-to-throughput/README.md) · **Next:** [Part 9: Iteration-Level Batching: The vLLM Insight](../09-iteration-level-batching-the-vllm-insight/README.md) · [All parts](../README.md)
