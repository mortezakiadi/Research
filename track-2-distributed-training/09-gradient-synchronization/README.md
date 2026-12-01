# Gradient Synchronization

When to sync, how stale gradients can be, how to send less, and the hang that unused parameters cause.

![Cover](images/cover.png)

*Track 2: Distributed Training · Part 9 of 21 · [All parts](../README.md)*

---

## The big idea

Synchronous training waits for every GPU each step, which is correct but stalls on stragglers. Local SGD and compression send less in exchange for bounded staleness or small errors. Every rank must take part in every collective, or training hangs.

---

## When to sync

![Synchronous vs asynchronous](images/sync-vs-async.png)

Synchronous training waits for every GPU each step. Asynchronous training lets fast GPUs carry on without waiting.

With one slow GPU in four, synchronous training runs at the slowest GPU's speed. Asynchronous training keeps the fast ones busy, but their gradients are computed on weights that are several steps out of date.

Large language model training almost always stays synchronous, because stale gradients make large runs harder to keep stable.

![Local SGD](images/local-sgd.png)

Local SGD sits between the two. Each GPU trains on its own for K steps, then they average.

Syncing every 5 steps cuts AllReduces five times, and no GPU drifts more than 5 steps before being pulled back. The trade is some loss in how much each step improves the model, which grows with K and with the learning rate.

It's most useful when the network between GPUs is slow compared with their compute.

---

## Sending less

![Gradient compression](images/compression.png)

If the network is the bottleneck, you can send less data per sync.

Sending gradients in BF16 instead of FP32 halves the traffic. Quantizing to 8 bits or fewer cuts it further. Sending only the largest values (top-k) or a low-rank approximation can shrink it ten times or more. Methods that drop information usually keep the error locally and add it back next time, so it isn't lost for good.

Compression costs extra computation and some accuracy. It pays off on slow networks and rarely on fast in-node links.

![The unused-parameter hang](images/unused-hang.png)

Conditional models are the most common cause of DDP hangs.

If a step skips a branch, that branch's parameters get no gradient. Their bucket never fills, its AllReduce never launches, and every rank waits. If different ranks take different branches, they may even be waiting on different collectives.

Turn on DDP's unused-parameter detection, which costs a little speed, or make sure every branch runs every step. NCCL's debug logging shows which collective each rank is stuck in.

![Syncing in mixed precision](images/mixed-precision-sync.png)

In mixed precision, decide what precision the sync runs in, and keep loss scaling in the right order.

Reducing gradients in BF16 halves the traffic. Summing many GPUs' values in low precision loses a little accuracy, so some setups reduce in FP32 instead. With FP16 and loss scaling, every rank must use the same scale, and the unscale happens after the sync and before the step.

If one rank skips a step for overflow while others don't, they drift apart. Scalers share the overflow check across ranks to prevent that.

---

## Summary

- Synchronous training waits for the slowest GPU. Async avoids that but adds staleness.
- Local SGD syncs every K steps: K× less traffic, at most K steps stale.
- BF16 halves traffic. Quantizing, top-k and low-rank methods cut more.
- A parameter with no gradient stops its bucket and hangs DDP.
- With loss scaling, unscale after the sync, and share overflow checks across ranks.

---

**Previous:** [Part 8: DDP from Scratch](../08-ddp-from-scratch/README.md) · **Next:** [Part 10: FSDP: Sharding Everything](../10-fsdp-sharding-everything/README.md) · [All parts](../README.md)
