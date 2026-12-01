# Attention as Routing

Attention is each token deciding where to pull information from. That view explains its cost and its failures.

![Cover](images/cover.png)

*Track 1: Modern LLM Training · Part 1 of 11 · [All parts](../README.md)*

---

## The big idea

Each token chooses which earlier tokens to pull information from, and softmax makes those choices share a budget of 1. The choices form a matrix that grows with the square of the context, and at inference every new token must reread the whole past.

---

## A better mental model

![Attention is routing](images/attention-is-routing.png)

The usual description, "attention is query-key similarity", tells you how to compute it. A more useful picture: attention is the model choosing where to pull information from.

Each token is a node. The weights are arrows between nodes. Here token 4 pulls 0.6 of its input from token 1, 0.1 from token 2 and 0.3 from token 3. The query (Q) says what token 4 is looking for. Each key (K) says what an earlier token has. Each value (V) is what that token sends if it's chosen.

Seen this way, the KV cache, GQA, sliding windows and sparse attention are all ways of making routing cheaper.

![The five steps of attention](images/five-steps.png)

The whole mechanism fits in five steps.

Q holds what each token needs. K holds what each token offers. Multiplying Q by K scores every possible route. Softmax turns each token's scores into weights that add up to 1. Multiplying those weights by V moves the chosen information to each token.

If you can say those five steps from memory, you understand attention well enough to reason about its cost.

![Routing to the right word](images/right-word.png)

Quality depends on routing to the right place, not just on having the right words in the context.

In "The trophy does not fit in the suitcase because it is too large", the word "it" means the trophy. A good attention head routes strongly from "it" to "trophy". If it routes to "suitcase" instead, the model gets the meaning wrong, even though every word it needed was right there.

That's why the routing view is a better debugging lens: you can ask where a token pulled from, not just whether the text was present.

---

## How routing works

![Softmax is a fixed budget](images/softmax-budget.png)

Softmax makes every token's weights add up to 1. Attention is a budget that has to be shared.

In the top strip a token splits its attention 0.5, 0.3 and 0.2. When it learns to focus more on A, A rises to 0.8 and the others must shrink to fit. There is no way to give more to one place without taking from the others.

This zero-sum rule is one reason "lost in the middle" happens in long contexts: many positions compete for the same budget. [Part 4](../04-long-context-pathologies/README.md) covers that.

![The causal routing matrix](images/causal-matrix.png)

Stack every token's weights and you get the routing matrix. In a language model, a token can only route to itself and earlier tokens.

Row 1 is the first token, which can only see itself, so its whole budget goes there. Row 4 can see all four tokens and spreads its weights 0.5, 0.1, 0.3 and 0.1. The grey cells above the diagonal are the future and are masked out.

Every row adds up to 1. The matrix has one row and one column per token, which is where the cost comes from.

---

## Where the cost goes

![The quadratic trap](images/quadratic-trap.png)

The routing matrix has a cell for every pair of tokens. Its size grows with the square of the sequence length.

With 32 heads in FP16, one layer's full matrix for one sequence is about 0.27 GB at 2K tokens, 1.07 GB at 4K, 4.3 GB at 8K and 69 GB at 32K. Doubling the context makes it four times bigger. Making the model wider doesn't change this at all.

This is why FlashAttention never stores the whole matrix, and why long-context methods go after sequence length.

![One new token reads the whole past](images/decode-reads-past.png)

When generating text, each new token has to read every earlier token's keys and values. That reading, not the math, is the cost.

For token 4,000 with 32 heads of size 128 in FP16, the keys alone are about 32.8 MB per layer. Keys and values across 32 layers are about 2.1 GB for a single new token. At 100 tokens a second, that's roughly 210 GB/s of reads, before the model weights.

Each byte read gets only about one FLOP of work. On an A100, with a ridge point of 156, that is firmly bandwidth-bound. Faster math won't help. Better memory layout will.

![Training vs inference](images/training-vs-inference.png)

Training and inference run the same attention math, but their bottlenecks are different. Tuning one with the other's habits often fixes the wrong thing.

Training processes whole sequences at once, so its limits are compute and how much memory the activations take. The usual fixes are fusion, mixed precision and checkpointing. Inference generates one token at a time against a growing cache, so its limit is memory bandwidth. The usual fixes are cache layout, GQA and smarter scheduling.

Without a KV cache, every new token would redo the full n² work. With one, each token's cost grows only linearly with context, but it's all reads.

---

## Heads and production

![Many heads, many routes](images/many-heads.png)

Several heads let the model route for several reasons at once.

One head might learn grammar, routing from a subject to its verb. Another might learn meaning, routing from "cat" to related words. Another might just look one token back. Each head has its own routing pattern.

If every head learns the same pattern, called head collapse, you pay for many heads but get one. A common sign is every head in a layer attending mostly to position 0. That can come from an attention sink or from poor initialization. The first check is to plot each head's attention pattern.

![Production tricks are routing tricks](images/routing-tricks.png)

The standard speed-ups each change the routing or how it's computed.

**FlashAttention** keeps the same routes but fuses scoring, softmax and mixing into one kernel, so the n² matrix is never stored. **GQA and MQA** let groups of query heads share one set of keys and values, so there's less to store and read. **Sliding windows** route each token only to the last W tokens. **Sparse patterns** keep local routes plus a few global ones.

All but FlashAttention give up some flexibility for speed. Models trained with these limits from the start adapt to them. Models that get them added later tend to lose quality.

---

## Summary

- Attention is learned routing: Q asks, K labels, V carries.
- Softmax makes each token's weights add up to 1, so attention is zero-sum.
- The full attention matrix grows with sequence length squared.
- At inference, each new token rereads every cached key and value. That's bandwidth-bound.
- FlashAttention, GQA, sliding windows and sparse patterns are all routing optimizations.

---

**Previous:** [Track 0, Part 9: The Debugging Flowchart](../../track-0-foundations/09-the-debugging-flowchart/README.md) · **Next:** [Part 2: The KV Cache Trap](../02-the-kv-cache-trap/README.md) · [All parts](../README.md)
