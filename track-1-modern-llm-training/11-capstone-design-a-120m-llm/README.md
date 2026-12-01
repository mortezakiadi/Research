# Capstone: Design a 120M LLM

Design a small language model from scratch, with a number behind every choice, then estimate, build and debug it.

![Cover](images/cover.png)

*Level 1: Modern LLM Training · Part 11 of 11 · [All parts](../README.md)*

---

## The big idea

Before writing training code, you can work out the parameter count, the serving cache, the training time and the memory on paper. Then two cheap checks, overfitting one batch and clipping gradients, prevent most failed runs.

---

## Design

![The brief](images/the-brief.png)

The capstone puts every earlier part to work on one design: a small language model you could train yourself.

The targets: train on one 80 GB A100 in about 3 hours, handle 2,048 tokens of context, and serve on a 24 GB RTX 3090. The budget is about 120M parameters.

The rule for the whole exercise is that every choice gets a number attached. Nothing is in the design just because it's "good practice".

![The architecture](images/architecture.png)

The design is a small GPT-style stack with two modern pieces: grouped-query attention and RoPE.

Token IDs go into a 32K × 768 embedding. Then come 12 identical blocks. Each block normalizes first (pre-norm), runs attention with 12 query heads and 4 key/value heads with RoPE applied inside, adds the residual, then normalizes and runs a 768 → 3,072 → 768 feed-forward block and adds the residual again. A final LayerNorm feeds the output head, which reuses the embedding matrix.

Every choice traces to an earlier part: pre-norm from [Level 0](../../track-0-foundations/06-initialization-and-residual-connections/README.md), GQA from [Part 9](../09-grouped-query-attention/README.md), RoPE from [Part 5](../05-rotary-position-embeddings/README.md), and the vocabulary from [Part 6](../06-tokenization-tradeoffs/README.md).

![Counting the parameters](images/count-parameters.png)

Count the parameters by hand before writing any code. It's a few lines of arithmetic.

The embedding is 32,000 × 768 = 24,576,000. Each layer's attention has two full 768 × 768 matrices for queries and output, and two narrow 768 × 256 matrices for keys and values (4 heads × 64). The feed-forward block is 2 × 768 × 3,072. With the LayerNorms, each layer has 6,294,528 parameters, and 12 layers have 75,534,336.

The total is about 100.1M, under the 120M budget, and 24.5% of it is the embedding table. The estimates below use the 120M budget figure, which keeps them on the safe side.

![Vocabulary eats the budget](images/vocab-budget.png)

At this size, the vocabulary choice decides how much of the model does the actual thinking.

At width 768, a 32K vocabulary costs 24.6M parameters, about 20% of the budget. 50K costs 38.4M, about 32%. 100K costs 76.8M, about 64%, which would leave little for the transformer layers.

32K gives good English compression and keeps most parameters in the layers.

---

## Estimate

![KV cache for serving](images/serving-kv.png)

Check the serving memory before training, while the architecture can still change.

With 12 layers, 4 KV heads of size 64 and 2,048 tokens in BF16, each sequence needs 25.2 MB of cache. A batch of 64 needs about 1.6 GB. With 12 KV heads (full MHA) it would be 75.5 MB per sequence and about 4.8 GB for 64.

The weights are only about 0.2 GB in BF16, so batch 64 fits easily on a 24 GB card. GQA costs a few percent more compute in training and saves 67% of the cache.

![How long will it train](images/training-time.png)

The 6ND rule from [Level 0](../../track-0-foundations/07-scaling-laws-and-mu-transfer/README.md) gives the wall-clock time.

At 20 tokens per parameter, 120M parameters need 2.4B tokens. That's 6 × 120M × 2.4B ≈ 1.73e+18 FLOPs. An A100 peaks at 312 TFLOP/s in BF16, and a realistic 40% utilization gives 124.8 TFLOP/s. The run takes about 13,846 seconds, roughly 3.8 hours.

That's close to the 3-hour target. With the exact 100M count it's about 3.2 hours.

![Training memory, roughly](images/training-memory.png)

At this size, the model's own memory is small. Activations are what fill the GPU.

Weights, gradients and Adam's two states come to about 16 bytes per parameter, about 1.6 GB for 100M parameters. Activations grow with batch size, sequence length, width and depth, and take most of the 80 GB.

Without FlashAttention, each layer would also store 12 × 2,048² attention scores per sequence. That alone can add tens of GB at a useful batch size. Use FlashAttention or another memory-efficient attention kernel.

---

## Build and debug

![Before the 3-hour run](images/before-the-run.png)

The most expensive mistake is starting a long run before a two-minute test.

First, train on one batch for about 50 steps. A correct model and training loop can memorize a single batch, so the loss should fall close to zero. If it doesn't, there's a bug.

Then check the basics: warmup on, gradient clipping at 1.0, BF16 compute with FP32 optimizer state, and embeddings initialized at std 0.02. A learning rate of 3e-4 is a sensible peak at this size. 5e-4 risks a spike a few hundred steps in.

![A NaN at step 500](images/nan-at-500.png)

A worked failure. The loss falls smoothly for 499 steps, then becomes NaN at step 500.

The gradient norm was 0.8 at step 499 and 47.3 at step 500, a jump of about 59× in one step. A rare batch produced a huge gradient, and either there was no clipping or the limit was set too high. The update threw the weights into a range where the numbers overflowed.

The first fix is to add or tighten gradient clipping to a maximum norm of 1.0. If it happens again, lower the peak learning rate and look at the batch.

![Doubling the context to 4,096](images/double-context.png)

Every extension has a cost you can work out in advance.

Going from 2,048 to 4,096 tokens makes the attention score matrix 4× bigger (if you aren't using FlashAttention), doubles the KV cache and roughly doubles activation memory. To stay inside 80 GB you'd halve the batch or add gradient checkpointing, and training takes about twice as long for the same number of tokens.

Switching from GQA to MHA at the same time multiplies the KV cache per sequence by (12 × 4,096) ÷ (4 × 2,048) = 6.

![Budget is fixed, so size and data trade](images/size-vs-data.png)

The last lesson of the capstone: with fixed compute, you choose model size and token count together.

A 300M model in the same 3 hours would see only about 40% as many tokens, under 1B, so it would be under-trained. Keeping 120M and training much longer, say 10B tokens, over-trains it by Chinchilla's measure but makes it cheaper to serve. That's the choice the Llama models made.

Estimate first, then build, and keep a list of predicted failures with their cheapest fixes. That's how labs avoid burning GPU hours on mistakes they could have seen coming.

---

## Summary

- 12 layers, width 768, 12 query / 4 KV heads, FFN 3,072, 32K vocab: about 100M parameters.
- At this size the vocabulary is about a quarter of the parameters. Keep it at 32K.
- GQA cuts the serving cache from about 75 MB to 25 MB per 2K-token sequence.
- 6 × 120M × 2.4B ≈ 1.7e18 FLOPs, about 3.8 hours on one A100 at 40% utilization.
- Overfit one batch before the long run, and clip gradients at 1.0.

---

**Previous:** [Part 10: Mixture of Experts](../10-mixture-of-experts/README.md) · **Next:** [Level 2, Part 1: The Single-GPU Wall](../../track-2-distributed-training/01-the-single-gpu-wall/README.md) · [All parts](../README.md)
