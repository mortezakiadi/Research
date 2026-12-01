# Grouped Query Attention

How sharing keys and values across groups of query heads cuts the KV cache, with little quality cost.

![Cover](images/cover.png)

*Level 1: Modern LLM Training · Part 9 of 11 · [All parts](../README.md)*

---

## The big idea

Query heads rarely need fully separate keys and values. Grouped-query attention lets groups of query heads share them, which shrinks the KV cache and its projection matrices by the group size. Choose it early, and pick a count that splits evenly across GPUs.

---

## Sharing keys and values

![MHA, GQA and MQA](images/mha-gqa-mqa.png)

In standard multi-head attention, every query head has its own key and value head. Grouped-query attention lets a group of query heads share one.

On the left, four query heads each have their own keys and values. In the middle, two groups of two share a key/value head each. On the right, multi-query attention has all four share a single one.

Queries stay separate, so each head can still ask its own question. Only the keys and values, the part that has to be cached, are shared.

![Llama 2 70B: why GQA was needed](images/llama-70b-gqa.png)

For large models, the full multi-head cache doesn't fit on practical hardware. GQA brings it back down.

Llama 2 70B has 64 query heads but only 8 KV heads. At batch 32 and 4K context in FP16, full MHA would need about 4.3 GB per layer and 344 GB over 80 layers. With 8 KV heads it's 0.54 GB per layer and 43 GB in total, 8× less.

The quality cost is small. That one choice is a big part of what made the 70B model practical to serve.

![The projection matrices shrink too](images/projections-shrink.png)

GQA also makes the key and value weight matrices smaller.

With width 8,192 and head size 128, the query matrix stays 8,192 × 8,192, about 67M parameters. With 8 KV heads, the key and value matrices are only 8,192 × 1,024, about 8.4M each instead of 67M.

The queries keep their full width and expressiveness. Only the cached side gets narrower.

![How GQA runs](images/how-gqa-runs.png)

The computation is ordinary attention with one extra step.

Project the queries at full width into 64 heads. Project keys and values narrowly into 8 heads. Then repeat each key/value head for the 8 query heads in its group and run normal attention.

Fast kernels, including FlashAttention-2, don't actually copy the keys and values. They just point each query head at its group's shared head, so memory stays small.

---

## Choosing a configuration

![Fit KV heads to tensor parallelism](images/tp-fit.png)

When a model is split across GPUs, each GPU must hold a whole number of KV heads.

With 8 KV heads on 8 GPUs, each GPU gets exactly one, which is simple and efficient. With 6 KV heads on 8 GPUs, each would get 0.75. The heads have to be split or copied across GPUs, and communication goes up.

Pick a KV head count that divides evenly by your tensor-parallel degree. Powers of 2 make that easy. For a model with 48 query heads on 8 GPUs, 8 KV heads works and 6 doesn't.

![Work backward from memory](images/work-backward.png)

Choose the number of KV heads by starting from how much memory you have for the cache.

For a 70B model at batch 16 and 4K context in FP16, full MHA needs about 172 GB. 16 KV heads need about 43 GB. 8 KV heads need about 21.5 GB. If a GPU has only 8 GB free after weights, none of these fit, and you'd need a smaller batch, a shorter context, an INT8 cache or more GPUs.

A good default for large models is about 8 KV heads. Go further only if your measurements show you must, and check long-context retrieval and tool use as well as perplexity.

![When sharing goes too far](images/sharing-too-far.png)

GQA fails in a few predictable ways.

Going all the way to one KV head (MQA) can cost 3-5% quality on tasks that need varied attention. KV heads that don't divide by the tensor-parallel degree cause heavy communication. Converting a trained MHA model by averaging its heads, without retraining, drops quality sharply. Uptraining on about 5% of the original tokens recovers most of it.

And GQA stacks with other savings. Add an INT8 cache and 8× becomes 16×.

---

## Summary

- GQA lets groups of query heads share one key/value head.
- Llama 2 70B: 64 query heads, 8 KV heads, 8× smaller cache.
- Only K and V get narrower. The queries keep full width.
- Pick a KV head count that divides evenly by your tensor-parallel degree.
- Start from free memory and choose the fewest KV heads that fits. About 8 is a good default.

---

**Previous:** [Part 8: Data Mixtures and Contamination](../08-data-mixtures-and-contamination/README.md) · **Next:** [Part 10: Mixture of Experts](../10-mixture-of-experts/README.md) · [All parts](../README.md)
