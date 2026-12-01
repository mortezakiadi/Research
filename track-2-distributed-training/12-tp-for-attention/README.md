# TP for Attention

Why attention heads split cleanly across GPUs, and the divisibility rules that come with it.

![Cover](images/cover.png)

*Track 2: Distributed Training · Part 12 of 21 · [All parts](../README.md)*

---

## The big idea

Attention heads are independent, so each GPU can own a group of heads and compute them without talking. Only the output projection needs an AllReduce. The TP degree must divide both the query heads and, with GQA, the KV heads.

---

## Heads split naturally

![Heads split across GPUs](images/heads-per-gpu.png)

Attention heads don't talk to each other, so they split across GPUs with no communication in the middle.

With 32 heads and tensor parallelism of 8, each GPU handles 4 heads. The query, key and value projections are split by columns, so each GPU computes Q, K and V only for its own heads. Each GPU then runs full attention on those heads with no communication.

Only the output projection, split by rows, needs an AllReduce at the end to add the GPUs' partial outputs.

![One AllReduce per attention block](images/attention-flow.png)

Attention needs the same single AllReduce as the MLP.

The input arrives already complete on every GPU, because the previous block ended with an AllReduce. So no gather is needed before Q, K and V. Each GPU's attention output is exactly the slice its row-split output projection needs. One AllReduce at the end produces the block's output.

That gives the two-AllReduces-per-layer total from [Part 11](../11-tensor-parallelism-basics/README.md): one after attention, one after the MLP.

---

## The divisibility rules

![TP must divide the head count](images/divisibility.png)

Each GPU must get a whole number of heads, so the tensor-parallel degree must divide the number of heads.

With 32 heads, TP of 4 or 8 works: 8 or 4 heads per GPU. TP of 6 would give 5.33 heads per GPU, which isn't possible. The same applies to the width of the MLP's hidden layer, which must divide evenly too.

Model designers choose head counts that are powers of 2 partly so that common TP degrees fit.

![GQA and tensor parallelism](images/gqa-and-tp.png)

Grouped-query attention adds a second rule: the KV heads also have to split evenly.

With 64 query heads and 8 KV heads, TP of 8 gives each GPU 8 query heads and exactly 1 KV head. At TP 16, each GPU would need half a KV head, so each KV head is copied onto two GPUs. That works, but it uses extra memory and a little extra work.

Choosing a KV head count that matches the TP degree keeps things simple. Track 1's [GQA part](../../track-1-modern-llm-training/09-grouped-query-attention/README.md) shows the same rule from the serving side.

---

## Summary

- Heads are independent, so each GPU can own a group of them.
- Q, K, V split by columns; output projection by rows; one AllReduce.
- Attention + MLP: two AllReduces per layer in forward.
- TP must divide the head count. 32 heads: TP 4 or 8, not 6.
- With GQA, TP should also divide the KV heads, or they get copied.

---

**Previous:** [Part 11: Tensor Parallelism Basics](../11-tensor-parallelism-basics/README.md) · **Next:** [Part 13: Pipeline Parallelism](../13-pipeline-parallelism/README.md) · [All parts](../README.md)
