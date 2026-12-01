# Debugging Distributed Hell

How to find hangs, silent desyncs and poor scaling, and the tools that make them visible.

![Cover](images/cover.png)

*Track 2: Distributed Training · Part 20 of 21 · [All parts](../README.md)*

---

## The big idea

Distributed bugs are hangs, silent desyncs or poor scaling, and none of them throws a clear error. Find hangs by finding the rank that's somewhere else, catch desync by comparing weight checksums, and find slow scaling by profiling each rank.

---

## Three kinds of bug

![Three kinds of distributed bug](images/three-kinds.png)

Distributed bugs come in three kinds, and none of them announces itself.

A **hang** happens when one rank never reaches a collective the others are waiting in. A **desync** happens when ranks quietly diverge, so the averaged gradient is wrong but the loss still looks plausible. A **slow** job runs correctly but scales badly.

Assume ranks are out of sync until you've shown they aren't.

![Finding a hang](images/hang-steps.png)

To find a hang, find the rank that's somewhere different from the others.

NCCL's debug logging shows which collective each rank entered last. A stack dump from every rank usually shows one rank stuck elsewhere, often in data loading, an exception handler, or a branch only it took. A monitored barrier with a timeout reports exactly which ranks failed to arrive.

The cause is almost always code that runs differently on one rank: a rank check, an early exit, or a skipped parameter.

---

## Silent and slow

![Catching desync](images/desync.png)

Desync is the most dangerous bug because the job keeps running.

If rank 1's weights drift from rank 0's, its loss curve slowly separates while both still look like they're training. The usual causes are different initial weights, different random seeds where they should match, a rank skipping an update, or overlapping data shards.

A cheap guard: every few hundred steps, compute a checksum of the weights on each rank and compare. They should match exactly.

![Diagnosing slow scaling](images/slow-scaling.png)

When scaling disappoints, a profile of a few steps on each rank usually shows why.

If AllReduce runs after backward instead of during it, overlap is broken. If one rank is consistently slower, every other rank waits for it, often because of a throttling GPU or slow data loading. If tensor-parallel groups or rings cross nodes, traffic is on the wrong links. And sometimes the GPUs are simply waiting for input.

Compare per-rank step times first. A single slow rank sets the pace for all of them.

---

## Summary

- Hangs: one rank never reaches a collective. Find the odd rank out.
- NCCL_DEBUG=INFO, stack dumps and monitored barriers locate hangs.
- Desync: ranks drift apart quietly. Compare weight checksums regularly.
- Slow scaling: check overlap, stragglers, topology and input in that order.
- One slow rank sets the pace for every rank.

---

**Previous:** [Part 19: Fault Tolerance and Elastic Training](../19-fault-tolerance-and-elastic-training/README.md) · **Next:** [Part 21: Capstone: Simulate 7B Training](../21-capstone-simulate-7b-training/README.md) · [All parts](../README.md)
