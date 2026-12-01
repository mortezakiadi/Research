# Communication Overlap

How to hide gradient traffic behind computation, and how buckets, streams and prefetching make it work.

![Cover](images/cover.png)

*Track 2: Distributed Training · Part 7 of 21 · [All parts](../README.md)*

---

## The big idea

Backward produces gradients one layer at a time, so you can send each layer's gradients while earlier layers still compute. Good overlap hides the smaller of compute and communication inside the larger. Bucket size, separate streams and prefetching decide how much gets hidden.

---

## Don't wait for the network

![Sequential vs overlapped](images/sequential-vs-overlap.png)

Backward produces gradients from the last layer to the first. You can start sending a layer's gradients while earlier layers are still computing.

Without overlap, all 8 ms of backward finishes before any of the 12 ms of AllReduce starts: 20 ms. With overlap, layer 4's AllReduce starts as soon as its gradients exist, and the network stays busy while the GPU keeps computing. The step ends when the last AllReduce does, at 14 ms here.

You can never go below the larger of the two totals, 12 ms of communication in this case. Overlap hides the smaller one inside the larger.

![Two streams](images/streams.png)

Overlap works because the GPU can run computation and communication at the same time on separate queues.

Backward kernels run on the compute stream. Communication kernels run on a separate stream and use the copy engines and links. The training loop only waits on the communication result at the moment it needs it, before the optimizer step.

If something forces the two streams to wait for each other too early, the overlap disappears.

---

## Tuning it

![Choosing the bucket size](images/bucket-size.png)

Bucket size balances two things: amortizing delay and starting early.

Small buckets start sending early, but each pays a fixed delay. Big buckets pay few delays, but the first one doesn't fill until late in backward, so less communication overlaps. PyTorch's default of 25 MB works for most models. Slower networks tend to like larger buckets.

Very small per-GPU batches make overlap worse, because backward finishes too quickly to hide much.

![FSDP prefetch](images/fsdp-prefetch.png)

FSDP overlaps in the forward pass too, by fetching the next layer's weights early.

While layer N computes, FSDP is already gathering layer N + 1's weights from the other GPUs. If the gather finishes before layer N does, the next layer can start immediately. The cost is a little extra memory to hold one more layer's full weights.

If layers are too small to hide their gathers, the GPU waits between layers. That shows up clearly in a profile.

![Skipping syncs during accumulation](images/no-sync.png)

With gradient accumulation, only the last micro-batch before the optimizer step needs to sync.

If you accumulate 4 micro-batches, syncing every time sends 4 AllReduces where 1 is enough. PyTorch DDP's no_sync context skips the sync for all but the last micro-batch, saving (N − 1) ÷ N of that traffic.

It's one of the easiest speed-ups in data-parallel training, and one of the most often forgotten.

---

## Summary

- Send each layer's gradients while earlier layers are still computing.
- A step can't be shorter than the larger of compute and communication.
- Compute and communication run on separate GPU streams.
- About 25 MB buckets balance fixed delays against starting early.
- During accumulation, sync only on the last micro-batch.

---

**Previous:** [Part 6: Bandwidth vs Latency](../06-bandwidth-vs-latency/README.md) · **Next:** [Part 8: DDP from Scratch](../08-ddp-from-scratch/README.md) · [All parts](../README.md)
