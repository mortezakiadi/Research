# Pipeline Parallelism

How splitting layers into stages saves memory, why it leaves GPUs idle, and how micro-batches fix it.

![Cover](images/cover.png)

*Track 2: Distributed Training · Part 13 of 21 · [All parts](../README.md)*

---

## The big idea

Pipeline parallelism gives each GPU a block of layers. A single batch leaves most GPUs idle while the pipe fills and drains. Splitting it into M micro-batches cuts the idle share to (P − 1) ÷ (M + P − 1).

---

## An assembly line

![Layers become stages](images/stages.png)

Pipeline parallelism gives each GPU a block of consecutive layers, like stations on an assembly line.

GPU 0 runs the first 20 layers and sends its output to GPU 1, which runs the next 20, and so on. In backward, gradients flow the other way. Only activations at the boundaries cross between GPUs, so pipeline parallelism works over slower links than tensor parallelism needs.

The problem is that a stage can't start until the one before it has finished.

![One batch: mostly idle](images/one-batch-bubble.png)

With one batch going through, each stage waits for the one before it in forward and the one after it in backward.

GPU 0 does its forward at time 0, then sits idle until its backward at time 7. GPU 3 waits three units before it can start. Each GPU works for 2 of the 8 time units, so 75% of the time is idle.

That idle time is called the bubble. In general, with P stages and one batch, the bubble is (P − 1) ÷ P of the time.

---

## Micro-batches

![Micro-batches fill the pipe](images/micro-batches.png)

The fix is to cut the batch into micro-batches, so each stage can work on one while the next stage handles another.

With 8 micro-batches, GPU 1 starts the first one as soon as GPU 0 finishes it, while GPU 0 moves on to the second. The pipe still has to fill and empty, but that cost is shared across 8 micro-batches. The idle share falls to (P − 1) ÷ (M + P − 1) = 3 ÷ 11 ≈ 27%.

More micro-batches means less idle time, but each one has to keep its activations until its backward, which costs memory.

![Bubble vs micro-batch count](images/bubble-curve.png)

The bubble shrinks quickly at first, then slowly.

With 4 stages, the idle share is 75% for one micro-batch, 43% for 4, 27% for 8, 16% for 16 and 9% for 32. A common rule is to use at least 4 times as many micro-batches as stages.

[Part 14](../14-the-pipeline-bubble/README.md) shows schedules that get the same bubble with much less memory.

---

## Pitfalls

![Pipeline pitfalls](images/pipeline-pitfalls.png)

Pipelines run only as fast as their slowest stage, and their scheduling has to be exact.

If one stage holds heavier layers, such as the embedding or output layer, every other stage waits for it. Balance stages by measured time, not by layer count. Keeping many micro-batches in flight costs activation memory, which recomputation or the 1F1B schedule can reduce. And if two stages each wait for the other to send first, the pipeline deadlocks.

Recomputing activations costs roughly a third more compute but can let you fit twice as many micro-batches.

---

## Summary

- Each GPU runs a block of consecutive layers. Only boundary activations cross GPUs.
- With one batch and P stages, (P − 1) ÷ P of the time is idle.
- M micro-batches cut the idle share to (P − 1) ÷ (M + P − 1).
- 4 stages, 8 micro-batches: about 27% idle. 32 micro-batches: about 9%.
- Balance stages by time, and watch activation memory.

---

**Previous:** [Part 12: TP for Attention](../12-tp-for-attention/README.md) · **Next:** [Part 14: The Pipeline Bubble](../14-the-pipeline-bubble/README.md) · [All parts](../README.md)
