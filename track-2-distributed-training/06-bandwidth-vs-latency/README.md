# Bandwidth vs Latency

Why small messages are slow, why gradients travel in buckets, and how link speed shapes everything.

![Cover](images/cover.png)

*Track 2: Distributed Training · Part 6 of 21 · [All parts](../README.md)*

---

## The big idea

Every message pays a fixed delay plus its size divided by bandwidth. Small messages are dominated by the delay and big ones by bandwidth, so gradients are packed into buckets. Links differ more than ten times in speed, so where traffic goes matters most.

---

## Two costs per message

![Delay plus size over bandwidth](images/alpha-beta.png)

Every message has two costs: a fixed delay to get started, and the time to push its bytes through the link.

On NVLink, with about 2 µs of delay and 900 GB/s, a 4 KB message takes 2 µs to start and only about 4 ns to transfer. Almost all its time is delay. A 25 MB message takes about 28 µs to transfer, so the delay hardly matters.

Small messages are limited by latency. Big ones are limited by bandwidth. That's why gradients are packed into buckets before being sent.

![Three kinds of link](images/links.png)

A cluster has links that differ by more than ten times in speed.

NVLink connects the GPUs inside one machine at about 900 GB/s. PCIe connects GPUs to the host at about 64 GB/s for PCIe 5.0. InfiniBand connects machines. A 400 Gb/s port carries about 50 GB/s, and each GPU usually has its own port.

Which link a collective crosses often matters more than the algorithm.

---

## Packing and placing

![Buckets amortize the delay](images/buckets.png)

Sending gradients one small tensor at a time pays the fixed delay over and over. Packing them into buckets pays it a few times.

One gigabyte as 250,000 messages of 4 KB pays 10 µs of delay each, about 2.5 seconds of waiting, plus 20 ms to transfer. The same gigabyte as 40 buckets of 25 MB pays the delay only 40 times, so the total is about 20 ms.

PyTorch DDP groups gradients into 25 MB buckets by default for exactly this reason.

![Use the fast links first](images/hierarchy.png)

A single ring that spans machines runs at the speed of its slowest link.

In a flat ring of 24 GPUs over 3 nodes, some neighbour hops cross InfiniBand, and every step waits for them. A hierarchical scheme does most of the work over NVLink inside each node, sends far less over InfiniBand, and finishes inside each node again.

Libraries like NCCL build these hierarchies automatically when they see the topology.

---

## Summary

- Message time = fixed delay + bytes ÷ bandwidth.
- A 4 KB NVLink message is almost all delay. 25 MB is almost all transfer.
- NVLink ~900 GB/s, PCIe 5.0 ~64 GB/s, InfiniBand ~50 GB/s per 400 Gb/s port.
- Buckets turn thousands of delays into dozens. DDP defaults to 25 MB.
- Keep most traffic on in-node links. Cross the network as little as possible.

---

**Previous:** [Part 5: AllGather and ReduceScatter](../05-allgather-and-reducescatter/README.md) · **Next:** [Part 7: Communication Overlap](../07-communication-overlap/README.md) · [All parts](../README.md)
