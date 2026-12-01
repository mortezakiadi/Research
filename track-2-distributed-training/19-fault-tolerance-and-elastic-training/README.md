# Fault Tolerance and Elastic Training

Why failures are certain at scale, how often to checkpoint, and how jobs recover and keep going.

![Cover](images/cover.png)

*Track 2: Distributed Training · Part 19 of 21 · [All parts](../README.md)*

---

## The big idea

With enough GPUs, a failure every day is close to certain. Checkpoint often enough that a failure costs little, save everything needed to resume exactly, detect failures fast, and let the job continue on fewer GPUs if it must.

---

## Failures are certain

![Odds of at least one failure](images/failure-odds.png)

At scale, something will fail. The question is only how often.

If each GPU has a 0.1% chance of failing in any hour, the chance that a 64-GPU job runs 24 hours without a single failure is 0.999^1,536 ≈ 21%. So the chance of at least one failure is about 79%. At 512 or 1,024 GPUs, a failure in a day is essentially certain.

That 0.1% is an assumption for illustration. Real rates vary by hardware and site, but the shape of the curve doesn't.

![How often to checkpoint](images/checkpoint-interval.png)

Checkpointing trades the time spent saving against the work lost when a failure hits.

On average a failure loses half an interval of work, so longer intervals lose more. Shorter intervals spend more time saving. A classic rule of thumb (Young's formula) balances the two: interval ≈ √(2 × save time × mean time between failures). For 64 GPUs failing every 15.6 hours and a 2-minute save, that's about once an hour.

Asynchronous checkpointing, which copies state to CPU memory and writes it in the background, makes the save time small and lets you checkpoint more often.

---

## Surviving failures

![What a checkpoint holds](images/checkpoint-contents.png)

A checkpoint must hold everything needed to continue as if nothing happened.

For a 7B model that's 14 GB of FP16 weights and 84 GB of optimizer state, about 98 GB. It also needs the step count, the learning-rate schedule position, the loss-scaler state, the random number generator states and where each rank was in the data.

Forget the data position and the model sees some data twice and some never. Forget the optimizer state and the restart behaves like a fresh, unstable start.

![Detecting a failure](images/detection.png)

Before a job can recover, it has to notice the failure.

Workers can send heartbeats, and a missing heartbeat marks a worker dead. A collective that waits beyond its timeout shows that some rank stopped. Health checks can probe GPUs and links between steps to catch hardware that's starting to fail.

Until a failure is detected, the healthy workers sit stuck in a collective, so short timeouts save GPU time.

![Elastic training](images/elastic.png)

Elastic training lets a job continue with fewer GPUs instead of waiting for a replacement.

When a worker drops out, the survivors meet again (a rendezvous), agree on the new set of ranks, reload the last checkpoint and re-shard it for the new world size. To keep the same global batch, they raise gradient accumulation.

PyTorch's torchrun supports this. Checkpoints saved in a sharding-independent format make re-sharding much easier.

---

## Summary

- P(at least one failure) = 1 − (1 − p)^(GPU-hours). 64 GPUs, 24 h, p = 0.1%: about 79%.
- Checkpoint interval ≈ √(2 × save time × time between failures).
- A checkpoint needs weights, optimizer state, schedule, scaler, RNG and data position.
- Heartbeats, collective timeouts and health checks detect failures.
- Elastic training re-rendezvous, reloads, re-shards and continues.

---

**Previous:** [Part 18: Memory Optimization Stack](../18-memory-optimization-stack/README.md) · **Next:** [Part 20: Debugging Distributed Hell](../20-debugging-distributed-hell/README.md) · [All parts](../README.md)
