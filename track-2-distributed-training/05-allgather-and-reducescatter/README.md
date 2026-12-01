# AllGather and ReduceScatter

The two halves of AllReduce, and how sharded training uses them separately.

![Cover](images/cover.png)

*Track 2: Distributed Training · Part 5 of 21 · [All parts](../README.md)*

---

## The big idea

AllGather rebuilds a full tensor from shards. ReduceScatter sums tensors and leaves each GPU only its shard. Together they make an AllReduce, and sharded training uses them apart: gather weights just before use, scatter gradients right after.

---

## Two more collectives

![AllGather](images/allgather.png)

Sharded training needs two more collectives. AllGather rebuilds a full tensor from shards. ReduceScatter sums a tensor and leaves each GPU with just its piece.

If four GPUs each own a quarter of a weight matrix, AllGather gives all of them the whole matrix. If four GPUs each have a full gradient, ReduceScatter adds them up but hands each GPU only its quarter of the result.

They mirror each other: one goes from pieces to whole, the other from whole to summed pieces.

![AllReduce = ReduceScatter + AllGather](images/allreduce-is-two.png)

An AllReduce is really a ReduceScatter followed by an AllGather. They're the two phases of the ring from [Part 4](../04-allreduce-deep-dive/README.md).

Plain data parallelism runs both back to back, because every GPU needs the full gradient. Sharded training splits them apart. After backward it only runs ReduceScatter, because each GPU only updates its own shard. It runs AllGather later, just before a layer needs its full weights.

That split is the whole trick behind FSDP and ZeRO-3.

---

## Costs

![What each collective sends](images/cost-per-gpu.png)

AllGather and ReduceScatter each cost half an AllReduce.

With a ring, both take N − 1 steps and send (N − 1) ÷ N times the full tensor size per GPU. AllReduce does both, so it costs twice as much.

So splitting AllReduce into its halves doesn't add communication by itself. It just lets you run the halves at different times.

![How FSDP uses them](images/fsdp-pattern.png)

FSDP uses these collectives around every layer.

Before a layer runs forward, an AllGather builds its full weights from the shards. After the layer runs, the full copy is freed. In backward, the weights are gathered again, gradients are computed, and a ReduceScatter sums them and leaves each GPU with its shard.

Per step that's two AllGathers and one ReduceScatter of the weights, about 1.5 times the traffic of plain data parallelism. That's the price of keeping only 1/N of everything on each GPU. [Part 10](../10-fsdp-sharding-everything/README.md) covers FSDP fully.

---

## Summary

- AllGather: shards in, full tensor out, on every GPU.
- ReduceScatter: full tensors in, one summed shard out per GPU.
- AllReduce = ReduceScatter + AllGather. Each half costs (N − 1) ÷ N × size.
- FSDP gathers weights before each layer and scatters gradients after.
- That costs about 1.5× data parallel's traffic in exchange for 1/N memory.

---

**Previous:** [Part 4: AllReduce Deep Dive](../04-allreduce-deep-dive/README.md) · **Next:** [Part 6: Bandwidth vs Latency](../06-bandwidth-vs-latency/README.md) · [All parts](../README.md)
