# Long Context Pathologies

Why a model that accepts 128K tokens may only use the first and last few thousand, and what to do about it.

![Cover](images/cover.png)

*Level 1: Modern LLM Training · Part 4 of 11 · [All parts](../README.md)*

---

## The big idea

Long context fails for three tangled reasons: position encodings meet angles they never saw, attention favours the start and the end, and full attention costs grow with length squared. A model's accepted length and its usable length can be very different.

---

## Accepted is not used

![Lost in the middle](images/lost-in-the-middle.png)

A model that accepts 128K tokens may only reliably use the start and the end. Facts in the middle are often missed.

The curve shows the usual pattern: a fact placed near the start is found, a fact near the end is found, and a fact in the middle is often missed. Researchers call it the U-shaped curve, after the paper "Lost in the Middle" (Liu et al., 2023). This chart is a sketch of the shape, not measured data.

So treat "max context length" as a limit on what the system accepts, not a promise about what it understands.

![Three causes, tangled together](images/three-causes.png)

Long-context failures have three causes that make each other worse.

**Position runs out:** position encodings like RoPE produce rotation angles past the training length that the model has never seen. **Attention drifts:** softmax tends to favour the first tokens and the most recent ones, and the middle gets little of the budget. **Cost explodes:** full attention grows with length squared, so training on very long sequences is rare and expensive.

Because the model rarely trained on long sequences, it never learned to spread attention well across them.

---

## The cost wall

![The score matrix alone](images/score-matrix.png)

Before any question of quality, there's a hard memory limit.

The score matrix has one entry per pair of tokens. For one head in one layer in FP16, that's about 34 MB at 4K tokens, 2.1 GB at 32K and 34 GB at 128K. Multiply by every head and layer and it can't be stored at all.

FlashAttention avoids this by computing attention in tiles and never writing the full matrix. But the amount of math still grows with length squared.

![Sliding window attention](images/sliding-window.png)

A common practical fix is to let each token look back only a fixed number of tokens.

In the grid, each row is a token and dark cells are what it can see: itself and the three before it. For a 100,000-token document with a 4,096-token window, the work drops from n² to n × W, about 24× less.

The price is that nothing further back than the window is seen directly. Stacking layers lets some information pass along, one window at a time. Mistral 7B uses a 4K window.

---

## Fixes and tests

![Four ways to stretch position](images/stretch-position.png)

When a model must handle longer inputs than it was trained on, its position encoding has to be stretched. Four methods are common.

**Position interpolation** squeezes all positions back into the trained range. It's simple, but nearby tokens become harder to tell apart. **NTK-aware scaling** stretches the frequency base instead, so local detail stays sharper. **YaRN** treats fast and slow frequencies differently and adds a scaling factor. It gives the best quality but needs fine-tuning. **ALiBi** drops rotations and subtracts a penalty that grows with distance, which works at any length but must be chosen before training.

[Part 5](../05-rotary-position-embeddings/README.md) shows the math behind the first three.

![Needle in a haystack](images/needle-in-a-haystack.png)

The standard test for long context is to hide one fact at different depths and context lengths, then ask for it back.

Each cell is one test: a context length (columns) and a depth where the fact was placed (rows). A model with real long-context ability stays green everywhere. A typical weaker model stays green at short lengths and at the edges, but turns red in the middle of long contexts. These numbers are made up to show the pattern.

Always test the start, the middle and the end. A single average score hides exactly the failure you care about.

![What production systems actually do](images/what-production-does.png)

In practice, most systems avoid depending on the middle of a huge context.

**Retrieval** fetches only the few relevant chunks, so you control what goes in. **Sliding windows** bound the memory. **Placement** puts instructions first and repeats key facts and the question at the end. **Chunking** splits a long document into overlapping pieces. A 128K document in 8K chunks with 2K overlap takes 21 passes, and the results are merged.

For a 100K-token document, retrieval is usually the better choice. A window keeps the cost down but can't reach back far enough to answer questions about early parts.

![Questions to ask about a context claim](images/questions-to-ask.png)

When a model is sold on context length, ask four questions.

What is retrieval accuracy at 50% depth, at full length? How does perplexity change as the context grows? How was "supported context" measured? What do latency and memory look like at full length?

If a system claims 128K but finds only 30% of facts at 50% depth, the likely causes are position extrapolation and attention drift. Confirm with a needle test across depths, and a perplexity-by-position curve.

---

## Summary

- Accepted context length is not usable context length. Test the middle, not just the ends.
- Three causes: position extrapolation, attention drifting to the edges, and n² cost.
- One head's score matrix is 34 GB at 128K tokens in FP16. FlashAttention never stores it.
- Sliding windows turn n² into n × W, at the cost of distant context.
- In production, retrieval and careful placement usually beat stuffing the whole context.

---

**Previous:** [Part 3: Prefill vs Decode](../03-prefill-vs-decode/README.md) · **Next:** [Part 5: Rotary Position Embeddings](../05-rotary-position-embeddings/README.md) · [All parts](../README.md)
