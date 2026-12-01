# DDP from Scratch

How data-parallel training keeps every copy identical, and how buckets and hooks hide the gradient sync.

![Cover](images/cover.png)

*Track 2: Distributed Training · Part 8 of 21 · [All parts](../README.md)*

---

## The big idea

DDP copies the model to every GPU, splits the batch, averages gradients with AllReduce and applies the same update everywhere. Hooks launch each bucket's AllReduce as soon as its gradients are ready, so most of the sync hides behind backward.

---

## How DDP works

![DDP in three phases](images/ddp-phases.png)

Distributed Data Parallel, or DDP, is simple to describe: copy the model, split the batch, average the gradients.

Each GPU runs forward and backward on its own slice of the batch. An AllReduce then averages the gradients, so every GPU ends up with the same gradient. Every GPU applies the same optimizer step, so the copies stay identical without ever sending weights.

Every GPU learns from everyone's data, because the averaged gradient reflects the whole batch.

![Copies must start identical](images/same-start.png)

DDP only works if every copy starts identical and gets the same update.

At the start, DDP copies rank 0's weights to every other GPU. After that, it only sends gradients. Because every GPU applies the same averaged gradient with the same optimizer, the weights stay equal step after step.

If anything breaks this, such as a different random seed for dropout masks that changes which parameters are used, the copies silently drift apart. [Part 20](../20-debugging-distributed-hell/README.md) shows how to catch that.

---

## Making it fast

![Naive vs bucketed DDP](images/naive-vs-bucketed.png)

The naive version waits for all of backward, then syncs everything. Real DDP syncs in buckets while backward is still running.

In this illustration, backward takes 100 ms, the gradient sync 80 ms and the optimizer 10 ms. Done in order, that's 190 ms, and the GPU computes for only about half of it. With buckets that sync as soon as they fill, most of the 80 ms runs during backward, and the step drops to about 120 ms.

That's the difference between DDP at 50% efficiency and DDP at 85% or more.

![Hooks fire as gradients appear](images/hooks.png)

DDP knows when to send because it attaches a hook to every parameter.

When backward produces a parameter's gradient, its hook marks it ready. When every gradient in a bucket is ready, DDP launches that bucket's AllReduce in the background and backward carries on. Before the optimizer step, it waits for any buckets still in flight.

Buckets are filled in roughly reverse order of the layers, because that's the order backward produces gradients.

---

## When it breaks

![Three ways DDP goes wrong](images/ddp-failures.png)

DDP's failures are quiet, which is what makes them expensive.

**Hangs:** if some parameter gets no gradient on a step, for example in a branch that wasn't used, its bucket never fills and DDP waits forever. Mark the model as having unused parameters, or make every branch run. **Drift:** if ranks don't start identical or apply different updates, the copies diverge while training appears normal. **Slow scaling:** if adding GPUs barely helps, communication isn't overlapping.

---

## Summary

- DDP: same model everywhere, different data, averaged gradients.
- Weights are broadcast once. After that, only gradients are sent.
- Buckets launch AllReduce during backward, hiding most of the sync.
- Hooks on every parameter tell DDP when a bucket is ready.
- Unused parameters cause hangs. Different starts cause silent drift.

---

**Previous:** [Part 7: Communication Overlap](../07-communication-overlap/README.md) · **Next:** [Part 9: Gradient Synchronization](../09-gradient-synchronization/README.md) · [All parts](../README.md)
