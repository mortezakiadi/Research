# FSDP: Sharding Everything

How fully sharded data parallelism keeps only 1/N of the training state on each GPU, and what it costs.

![Cover](images/cover.png)

*Track 2: Distributed Training · Part 10 of 21 · [All parts](../README.md)*

---

## The big idea

FSDP splits weights, gradients and optimizer state across GPUs, so each holds 1/N. It gathers each layer's weights just before use and scatters gradients right after. That costs about 1.5 times DDP's communication in exchange for a huge memory saving.

---

## Shard everything

![DDP vs FSDP for 70B](images/ddp-vs-fsdp.png)

DDP puts the full training state on every GPU. FSDP splits all of it, so each GPU holds only 1/N.

For 70B at 16 bytes per parameter, DDP needs 1,120 GB on every GPU, which is impossible. FSDP over 8 GPUs needs 140 GB each, still too much for an 80 GB card. Over 64 GPUs it's 17.5 GB each, which leaves room for activations.

FSDP is PyTorch's version of ZeRO stage 3. [Part 16](../16-deepspeed-zero-stages/README.md) covers all three ZeRO stages.

![One FSDP step](images/fsdp-step.png)

FSDP rebuilds each layer's weights just before they're needed and drops them right after.

In forward, each layer's weights are gathered from all GPUs, used, then freed. In backward they're gathered again, gradients are computed, and a ReduceScatter leaves each GPU with the summed gradient for its own shard. The optimizer then updates only that shard.

At any moment a GPU holds its shards plus the full weights of the one or two layers currently running.

---

## Choosing a strategy

![FSDP's sharding options](images/sharding-strategies.png)

FSDP lets you choose how much to shard.

**NO_SHARD** behaves like DDP. **SHARD_GRAD_OP** shards gradients and optimizer state but keeps full weights, like ZeRO-2. **FULL_SHARD** shards everything, like ZeRO-3. **HYBRID_SHARD** shards fully inside each node, where links are fast, and keeps a copy per node, so the slow network only carries the gradient sync between copies.

Shard only as much as you need. Every step up adds communication.

![What sharding costs in traffic](images/comm-cost.png)

Full sharding costs about 1.5 times the communication of DDP.

DDP's AllReduce sends about twice the model size per GPU per step. Sharding gradients and optimizer state replaces it with a ReduceScatter and an AllGather of the same total size. Full sharding adds one more AllGather, because weights are gathered once in forward and again in backward: about three times the model size.

Prefetching the next layer's weights hides much of that extra traffic behind computation.

---

## Pitfalls

![FSDP pitfalls](images/fsdp-pitfalls.png)

FSDP's problems mostly come from how the model is wrapped.

FSDP gathers one wrapped unit at a time, so a single huge unit causes a memory spike when it's gathered in full. Wrapping units that are too small creates many tiny collectives that can't hide behind compute. And sharding only shrinks the training state, so if activations are the problem, add checkpointing.

A common choice for transformers is to wrap each transformer block as one unit.

---

## Summary

- FSDP shards weights, gradients and optimizer state: 1/N each per GPU.
- 70B at 16 bytes per parameter: 1,120 GB with DDP, 17.5 GB per GPU with FSDP over 64.
- Each layer is gathered just before use and freed right after.
- Full sharding costs about 3× the model size in traffic per step, vs 2× for DDP.
- Wrap each transformer block as one unit. Add checkpointing if activations are the issue.

---

**Previous:** [Part 9: Gradient Synchronization](../09-gradient-synchronization/README.md) · **Next:** [Part 11: Tensor Parallelism Basics](../11-tensor-parallelism-basics/README.md) · [All parts](../README.md)
