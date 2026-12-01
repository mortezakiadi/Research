# AllReduce Deep Dive

How AllReduce adds up gradients across GPUs, why the ring scales, and when trees and hierarchies win.

![Cover](images/cover.png)

*Track 2: Distributed Training · Part 4 of 21 · [All parts](../README.md)*

---

## The big idea

AllReduce gives every GPU the sum of everyone's gradients. A ring does it by passing chunks to neighbours, so each GPU sends just under twice the data no matter how many GPUs there are. At huge scale the ring's many steps add delay, so trees and hierarchies take over.

---

## The operation

![What AllReduce does](images/what-allreduce-does.png)

AllReduce takes a vector from every GPU, adds them up, and gives the total back to every GPU.

Here four GPUs hold [1,2,3], [4,5,6], [7,8,9] and [10,11,12]. After AllReduce, every GPU holds [22,26,30]. In data-parallel training, the vectors are gradients, and averaging them keeps every copy of the model identical.

It's the one collective every distributed training job uses, so how fast it runs matters a lot.

![Naive vs ring AllReduce](images/naive-vs-ring.png)

The simplest way, sending everything to one GPU, adding there and sending it back, makes that one GPU the bottleneck.

With 32 GPUs and 1 GB each, GPU 0 must receive 31 GB and send 31 GB. At 400 GB/s that's about 155 ms. A ring AllReduce spreads the work so every link carries the same small amount, and takes about 4.8 ms.

The naive version gets slower as you add GPUs. The ring version barely changes.

---

## The ring

![How the ring works](images/ring-steps.png)

In a ring, each GPU only sends to the next GPU and receives from the previous one, and every link is busy at once.

Each GPU cuts its vector into N chunks. In the first phase, chunks travel around the ring and get added along the way. After N − 1 steps, each GPU holds the complete sum for one chunk. In the second phase, those finished chunks travel around the ring again, so after N − 1 more steps every GPU has every total.

Nothing waits on a single busy GPU, because sending, receiving and adding happen on every link at the same time.

![The ring's cost](images/ring-cost.png)

The ring's bandwidth cost is almost independent of the number of GPUs.

Each GPU sends 2 × (N − 1) ÷ N times the vector size in total. For 8 GPUs that's 1.75 times the size. For 64 it's 1.97. It never exceeds twice the size, however many GPUs you add, which is the best any AllReduce can do.

The catch is the number of steps: 2 × (N − 1). Each step has a fixed start-up delay, so at very large N those delays add up.

---

## At large scale

![Ring vs tree](images/ring-vs-tree.png)

At thousands of GPUs, the ring's step count starts to hurt. A tree uses far fewer steps.

A ring over 1,024 GPUs takes 2,046 steps. At 5 µs of fixed delay per step, that's about 10 ms of pure waiting before counting any data. A binary tree needs only about 2 × log₂(1,024) = 20 steps, about 0.1 ms.

Trees move more data per step, so they lose on large messages. Communication libraries such as NCCL switch between ring and tree depending on message size and GPU count.

![Hierarchical AllReduce](images/hierarchical.png)

Real clusters have two speeds of link: very fast inside a machine and slower between machines. Hierarchical AllReduce uses that.

First the 8 GPUs inside each node reduce together over NVLink. Then the nodes exchange their partial results over InfiniBand, carrying far less data than a flat ring would push across it. Finally each node shares the result internally.

The slow network carries only what has to cross it.

---

## Summary

- AllReduce gives every GPU the sum of everyone's vectors.
- Sending everything to one GPU makes it the bottleneck.
- A ring sends 2 × (N − 1) ÷ N × size per GPU: never more than twice the data.
- Rings need 2 × (N − 1) steps. Trees need about 2 × log₂ N, which wins at large scale.
- Hierarchical AllReduce keeps most traffic on fast in-node links.

---

**Previous:** [Part 3: The Parallelism Zoo](../03-the-parallelism-zoo/README.md) · **Next:** [Part 5: AllGather and ReduceScatter](../05-allgather-and-reducescatter/README.md) · [All parts](../README.md)
