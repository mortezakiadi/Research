# Tensor Parallelism Basics

How splitting weight matrices by columns and rows lets one layer run across several GPUs.

![Cover](images/cover.png)

*Track 2: Distributed Training · Part 11 of 21 · [All parts](../README.md)*

---

## The big idea

Tensor parallelism splits each weight matrix across GPUs. Splitting the first MLP layer by columns and the second by rows needs only one AllReduce per block. Because that traffic happens every layer, tensor parallelism stays inside a single machine.

---

## Splitting one matrix

![Column and row parallelism](images/column-vs-row.png)

Tensor parallelism splits a single weight matrix across GPUs. You can split it by columns or by rows, and the choice decides the communication.

**Column split:** each GPU holds some columns of W, sees the whole input X, and produces some of the output features. To get the full output you'd gather the pieces. **Row split:** each GPU holds some rows of W and needs only the matching slice of X. Each produces a partial result of full size, and the partial results must be added up with an AllReduce.

Neither is better on its own. The trick is in how you chain them.

![Column, then row](images/column-then-row.png)

Splitting the first linear layer by columns and the second by rows needs only one AllReduce for the whole block.

The column split leaves each GPU with a slice of the hidden layer. GELU works element by element, so it runs on each slice with no communication. That slice is exactly the input the row-split second layer needs. Only at the very end are the partial outputs summed with one AllReduce.

Column then column would need a gather in the middle. Column then row avoids it, which is why Megatron-LM uses this pattern.

---

## Costs and limits

![Communication per layer](images/tp-comm.png)

Tensor parallelism communicates inside every block, and what it sends is activations, which are large.

With the column-then-row pattern, each transformer block needs one AllReduce after attention and one after the MLP in forward, and two more in backward. Each one carries a full batch × sequence × width tensor.

That's why tensor parallelism is kept inside one machine, on NVLink. Spread over a slower network, those per-layer AllReduces dominate the step.

![TP across the network](images/tp-efficiency.png)

In practice, the tensor-parallel degree is capped at the number of GPUs in one machine, usually 8.

Inside a node, NVLink is fast enough that the per-layer AllReduces take a modest share of each step. Across nodes, the same traffic goes over links that are many times slower, and every layer waits.

To go beyond 8, combine tensor parallelism with pipeline or data parallelism instead. [Part 15](../15-3d-parallelism-design/README.md) shows how.

---

## Summary

- Column split: full input, a slice of outputs. Row split: a slice of inputs, partial full outputs.
- Column then row lets GELU run locally and needs one AllReduce per MLP.
- Each block needs 2 AllReduces forward and 2 backward.
- Those AllReduces carry activations every layer, so TP needs NVLink.
- Keep TP within one node, usually at most 8.

---

**Previous:** [Part 10: FSDP: Sharding Everything](../10-fsdp-sharding-everything/README.md) · **Next:** [Part 12: TP for Attention](../12-tp-for-attention/README.md) · [All parts](../README.md)
