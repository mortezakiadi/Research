# Megatron-LM Patterns

The patterns behind most large training runs: column-row splits, sequence and context parallelism, and selective recompute.

![Cover](images/cover.png)

*Track 2: Distributed Training · Part 17 of 21 · [All parts](../README.md)*

---

## The big idea

Megatron-LM's core rule is to communicate as little as possible: one AllReduce after attention and one after the MLP. Sequence parallelism removes copied activations, context parallelism splits very long sequences, and selective recomputation rebuilds only what's cheap to rebuild.

---

## Megatron's patterns

![Column-row MLP](images/megatron-mlp.png)

Megatron-LM, NVIDIA's training framework, is the reference design for tensor parallelism. Its central idea is to communicate as little as possible.

Both attention and the MLP are split so that all the work in between stays on each GPU. Each needs one AllReduce at its end. So a whole transformer block needs two AllReduces in forward and two in backward.

The patterns from [Part 11](../11-tensor-parallelism-basics/README.md) and [Part 12](../12-tp-for-attention/README.md) come straight from Megatron.

![Sequence parallelism](images/sequence-parallel.png)

Tensor parallelism splits attention and the MLP, but LayerNorm and dropout still run on the full tensor on every GPU. Their activations are stored TP times over.

Sequence parallelism splits those parts along the sequence instead. Each GPU normalizes only its share of the tokens. The AllReduce at the end of each block is replaced with a ReduceScatter, which hands each GPU its share of tokens, and an AllGather before the next split part.

The traffic stays the same, because an AllReduce is a ReduceScatter plus an AllGather. The copied activations disappear.

---

## Long sequences and memory

![Context parallelism](images/context-parallel.png)

For very long sequences, even one layer's attention is too big for one GPU. Context parallelism splits the sequence itself.

With 128K tokens on 4 GPUs, each GPU holds 32K tokens. The keys and values travel around a ring, and each GPU computes attention against one block at a time. After 4 rounds, each GPU's queries have seen every token, but no GPU ever held the full attention matrix.

It adds communication every layer, so it's used only when sequences are long enough to need it, typically beyond about 32K tokens.

![Selective recomputation](images/selective-recompute.png)

Megatron's selective recomputation throws away only the activations that are big to store but cheap to rebuild.

The attention scores and softmax outputs grow with sequence length squared, yet they're cheap to recompute. The MLP's activations are smaller per token but expensive to recompute. Recomputing only the attention core saves a large share of activation memory for a small extra cost.

Full recomputation saves more memory but reruns every layer's forward, about 30% more compute.

---

## Summary

- Megatron splits attention and MLP so each needs one AllReduce.
- Sequence parallelism splits LayerNorm and dropout along tokens, with the same traffic.
- Context parallelism passes keys and values in a ring for very long inputs.
- Selective recomputation rebuilds only the attention core.
- Full recomputation saves the most memory for about 30% more compute.

---

**Previous:** [Part 16: DeepSpeed ZeRO Stages](../16-deepspeed-zero-stages/README.md) · **Next:** [Part 18: Memory Optimization Stack](../18-memory-optimization-stack/README.md) · [All parts](../README.md)
