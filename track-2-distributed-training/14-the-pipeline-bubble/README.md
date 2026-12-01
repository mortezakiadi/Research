# The Pipeline Bubble

GPipe, 1F1B and interleaved schedules: how each trades idle time, memory and communication.

![Cover](images/cover.png)

*Track 2: Distributed Training · Part 14 of 21 · [All parts](../README.md)*

---

## The big idea

Every pipeline wastes time filling and draining. GPipe and 1F1B waste the same share, (P − 1) ÷ (M + P − 1), but 1F1B holds far fewer activations. Interleaving cuts the waste by about V more, at the cost of more messages.

---

## Three schedules

![GPipe: all forwards, then all backwards](images/gpipe.png)

GPipe, the simplest schedule, runs every forward first and every backward after.

It's easy to get right, and its idle share is (P − 1) ÷ (M + P − 1), 27% here. The cost is memory. Before the first backward starts, every stage is holding activations for all 8 micro-batches.

Memory grows with the number of micro-batches, which is the very number you want to raise to shrink the bubble.

![1F1B: alternate as soon as possible](images/one-f-one-b.png)

1F1B starts each micro-batch's backward as early as possible, alternating one forward and one backward.

Each stage does a few forwards to fill the pipe, then alternates: one forward, one backward. Because backwards start early, activations are freed early. A stage never holds more than P micro-batches' activations, instead of M.

The idle share is the same as GPipe's, 27% here. Memory drops by a factor of M ÷ P, which is why Megatron-LM and DeepSpeed use 1F1B by default.

![Interleaved 1F1B](images/interleaved.png)

Interleaving gives each GPU several small chunks of layers instead of one big block.

With V chunks per GPU, the pipe fills V times faster, and the idle share becomes (P − 1) ÷ (M × V + P − 1). For 4 GPUs and 8 micro-batches, that's 16% with V = 2 and 9% with V = 4.

The cost is more communication, because activations cross between GPUs V times as often.

---

## Choosing

![Comparing schedules](images/schedule-table.png)

Each schedule trades idle time, memory and communication differently.

GPipe and 1F1B have the same bubble, but 1F1B holds P micro-batches of activations instead of M. Interleaving shrinks the bubble by about V but multiplies the messages between stages.

A sensible default is 1F1B with M at least 4 × P. Add interleaving when the bubble is still large and the links between stages are fast.

![What the bubble costs](images/bubble-cost.png)

On a large run, the bubble is a big line in the budget.

With 16 stages and 64 micro-batches, about 19% of every GPU's time is idle. Over 1,024 GPUs for 30 days, that's about 5,833 GPU-days of nothing. Interleaving with V = 2 cuts the idle share to about 10%, saving roughly 2,611 GPU-days.

That's why labs put real effort into pipeline schedules.

---

## Summary

- GPipe: all forwards, then all backwards. Holds M micro-batches' activations.
- 1F1B: same bubble, but holds only P micro-batches' activations.
- Interleaved 1F1B: bubble (P − 1) ÷ (M × V + P − 1), V× more messages.
- Default: 1F1B with M ≥ 4 × P.
- On big runs the bubble is thousands of GPU-days, so schedules matter.

---

**Previous:** [Part 13: Pipeline Parallelism](../13-pipeline-parallelism/README.md) · **Next:** [Part 15: 3D Parallelism Design](../15-3d-parallelism-design/README.md) · [All parts](../README.md)
