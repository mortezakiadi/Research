# vLLM Architecture Overview

The pieces of a modern serving engine and how a step loop ties them together.

![Cover](images/cover.png)

*Track 5: Inference at Scale · Part 10 of 24 · [All parts](../README.md)*

---

## The big idea

vLLM is an async API server in front of an engine loop. Each step the scheduler picks a batch, the block manager assigns KV blocks, and GPU workers run the model. A few settings control most of its behaviour.

---

## How vLLM is put together

![The main pieces](images/layers.png)

vLLM is a loop: each step, the scheduler picks a batch, the block manager gives it memory, and the workers run the model.

An asynchronous API server accepts many requests on one event loop, so it never blocks while the GPU works. The engine runs the step loop. Workers, one per GPU, run the model; with tensor parallelism they each hold a slice.

![Why async](images/async.png)

The front end is asynchronous so it can juggle hundreds of open requests.

Requests arrive and leave at any time, and their tokens stream out one by one. An event loop can handle all of them without a thread each, keeping the GPU fed.

![Key settings](images/config.png)

A few settings control most of vLLM's behaviour.

The memory fraction sets how much of the GPU is used for weights plus KV blocks. Max sequences and max batched tokens shape each step. Tensor-parallel size sets how many GPUs share one copy of the model.

---

## Summary

- API server → engine → scheduler + block manager → workers.
- An async event loop handles hundreds of requests.
- Each step: pick a batch, give it blocks, run the model.
- Tune memory fraction, max sequences, token budget and TP size.

---

**Previous:** [Part 9: Iteration-Level Batching: The vLLM Insight](../09-iteration-level-batching-the-vllm-insight/README.md) · **Next:** [Part 11: The vLLM Scheduler Deep Dive](../11-the-vllm-scheduler-deep-dive/README.md) · [All parts](../README.md)
