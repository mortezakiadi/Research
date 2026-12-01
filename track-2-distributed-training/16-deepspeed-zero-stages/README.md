# DeepSpeed ZeRO Stages

How ZeRO removes data parallelism's copies, one component at a time, and what each stage costs.

![Cover](images/cover.png)

*Track 2: Distributed Training · Part 16 of 21 · [All parts](../README.md)*

---

## The big idea

ZeRO-1 shards the optimizer state, ZeRO-2 adds gradients, ZeRO-3 adds parameters. The first two save memory at no extra communication. ZeRO-3 divides everything by N but needs about 1.5 times the traffic.

---

## Three stages

![ZeRO stages](images/zero-stages.png)

ZeRO, short for Zero Redundancy Optimizer, removes the copies data parallelism makes. Each stage shards one more component.

Plain data parallelism stores 16 bytes per parameter on every GPU. ZeRO-1 splits the 12 bytes of optimizer state across N GPUs. ZeRO-2 also splits the gradients. ZeRO-3 splits the parameters too, so everything is divided by N.

PyTorch FSDP's full sharding is the same idea as ZeRO-3.

![A 7.5B model on 64 GPUs](images/zero-numbers.png)

The original ZeRO paper used a 7.5B model on 64 GPUs to show the savings.

Plain data parallelism needs 120 GB per GPU. ZeRO-1 cuts it to 31.4 GB, about 4× less, because the optimizer state was the biggest part. ZeRO-2 brings it to 16.6 GB. ZeRO-3 divides everything by 64: 1.88 GB.

ZeRO-1 and ZeRO-2 can't go below 4 Ψ and 2 Ψ, however many GPUs you add. Only ZeRO-3 keeps shrinking with N.

---

## What it costs

![Communication per stage](images/zero-traffic.png)

ZeRO-1 and ZeRO-2 save memory without adding traffic. ZeRO-3 costs about 50% more.

ZeRO-1 and ZeRO-2 replace DDP's AllReduce with a ReduceScatter plus an AllGather, which together send the same amount. ZeRO-3 has to gather the parameters again in backward, adding one more AllGather: about 3 Ψ instead of 2 Ψ.

So the rule is to go to ZeRO-2 freely, and to ZeRO-3 only when parameters themselves don't fit.

![Choosing a stage](images/which-stage.png)

Choose the lowest stage that fits, because each step up adds complexity or traffic.

If the weights and gradients fit but the optimizer state doesn't, ZeRO-1 is enough. If gradients also don't fit, use ZeRO-2. If the parameters themselves are too big, use ZeRO-3. If even that isn't enough, DeepSpeed can move state to CPU memory or NVMe, at a large cost in speed.

For a 70B model on 64 GPUs, ZeRO-3 brings 1,120 GB of state down to 17.5 GB per GPU.

---

## Summary

- ZeRO-1: shard optimizer state. 4Ψ + 12Ψ ÷ N per GPU.
- ZeRO-2: also shard gradients. 2Ψ + 14Ψ ÷ N.
- ZeRO-3: shard everything. 16Ψ ÷ N.
- 7.5B on 64 GPUs: 120 → 31.4 → 16.6 → 1.9 GB per GPU.
- ZeRO-1/2 cost no extra traffic. ZeRO-3 costs 1.5×.

---

**Previous:** [Part 15: 3D Parallelism Design](../15-3d-parallelism-design/README.md) · **Next:** [Part 17: Megatron-LM Patterns](../17-megatron-lm-patterns/README.md) · [All parts](../README.md)
