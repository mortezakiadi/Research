# Capstone: Simulate 7B Training

Plan a 7B training run on one 8-GPU node: memory, strategy, communication, time and pre-launch checks.

![Cover](images/cover.png)

*Track 2: Distributed Training · Part 21 of 21 · [All parts](../README.md)*

---

## The big idea

A 7B model needs 112 GB of training state, so plain data parallelism won't fit on 80 GB GPUs. ZeRO-2 fits with room to spare and adds no traffic. On one node communication hides behind backward, and the 6ND rule puts the run at days to weeks.

---

## The brief

![The brief](images/brief.png)

The capstone pulls the whole track together on one concrete job: training a 7B model on a single 8-GPU node.

Every GPU is on NVLink, so tensor parallelism is possible, but the guiding rule is the one from [Part 3](../03-the-parallelism-zoo/README.md): choose the simplest strategy that fits. More sharding means more communication.

The steps are: work out memory, pick a strategy, estimate time, then check for bottlenecks.

---

## Memory and strategy

![Which strategy fits](images/fit.png)

Plain data parallelism doesn't fit, so the question is how much sharding is needed.

DDP needs 112 GB per GPU, over the 80 GB limit. ZeRO-1 brings it to 38.5 GB, ZeRO-2 to 26.2 GB and ZeRO-3 to 14 GB. ZeRO-2 leaves over 50 GB for activations and costs no more communication than DDP, so it's the natural pick. In FSDP terms that's SHARD_GRAD_OP.

Tensor parallelism isn't needed at this size. It would add per-layer traffic for no memory benefit.

![Gradient sync cost](images/sync-cost.png)

Next, check that the gradient sync won't dominate.

Each step syncs 14 GB of BF16 gradients. With ring collectives, each GPU sends about 2 × 7/8 × 14 GB ≈ 24.5 GB. Over NVLink that takes tens of milliseconds, small next to a step that processes millions of tokens, and buckets overlap most of it with backward.

On one node, communication isn't the bottleneck. Across many nodes it would be, and the plan would change.

---

## Time and checks

![How long will it take](images/time.png)

The 6ND rule from Track 0 gives the wall-clock time.

Training 7B parameters on 140B tokens (20 per parameter) takes about 6 × 7e9 × 1.4e11 ≈ 5.9e21 FLOPs. Eight A100s at 40% of their 312 TFLOP/s peak deliver about 1e15 FLOP/s, so it takes about 68 days. Eight H100s at 40% of 989 take about 22 days.

If that's too long, the next step is more nodes. Then data parallelism crosses InfiniBand, and hierarchical collectives and overlap start to matter.

![Before launching](images/checklist.png)

Four cheap tests before the long run prevent most expensive failures.

Overfit one batch on a single GPU to prove the code learns. Run on two GPUs and compare weight checksums to prove the copies stay identical. Profile a few steps on all eight to check that communication overlaps backward. Then save a checkpoint, kill the job and resume, and confirm the loss continues where it left off.

Each takes minutes. Skipping them is how weeks of GPU time get wasted.

---

## Summary

- 7B at 16 bytes per parameter is 112 GB: DDP doesn't fit on 80 GB GPUs.
- ZeRO-2 over 8 GPUs needs about 26 GB per GPU and no extra traffic.
- Each step syncs 14 GB of BF16 gradients, mostly hidden behind backward.
- 140B tokens: about 68 days on 8 A100s, about 22 on 8 H100s, at 40% utilization.
- Overfit a batch, compare checksums, profile, and test a resume before launching.

---

**Previous:** [Part 20: Debugging Distributed Hell](../20-debugging-distributed-hell/README.md) · **Next:** [Level 3, Part 1: The Scaling Hypothesis](../../track-3-scaling-laws-and-compute/01-the-scaling-hypothesis/README.md) · [All parts](../README.md)
