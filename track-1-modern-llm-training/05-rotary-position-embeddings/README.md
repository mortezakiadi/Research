# Rotary Position Embeddings

How rotating vectors encodes relative position, why it breaks past the training length, and how to stretch it.

![Cover](images/cover.png)

*Level 1: Modern LLM Training · Part 5 of 11 · [All parts](../README.md)*

---

## The big idea

RoPE rotates query and key pairs by angles that grow with position, so attention scores depend only on distance. Slow-turning pairs barely move during training, so past the training length they produce angles the model has never seen. Interpolation, NTK scaling and YaRN pull them back into familiar range.

---

## How RoPE works

![RoPE rotates pairs of numbers](images/rope-rotates.png)

Rotary position embedding, or RoPE, encodes position by turning vectors. It splits each query and key into pairs of numbers and rotates each pair by an angle that grows with position.

Think of each pair as a point on a circle. At position 0 it's turned a little, at position 1 a bit more, at position 2 more again. The turn is a 2 × 2 rotation by m × θ, where m is the position and θ is that pair's speed.

RoPE is applied to queries and keys right before the dot product. It adds no parameters, and the cos and sin values can be computed ahead of time.

![Only the distance matters](images/only-distance-matters.png)

Because both vectors are rotated, their score depends only on how far apart they are.

Rotating a query by 5θ and a key by 2θ leaves an angle difference of 3θ. Rotating them by 105θ and 102θ leaves the same 3θ. The dot product picks up a factor of cos((m − n) × θ), which depends only on the distance m − n.

That's a mathematical guarantee, not something the model has to learn.

![Absolute vs relative position](images/absolute-vs-relative.png)

Older transformers added a position vector to each token. That makes the model learn every pair of positions separately.

With absolute position, "attend 3 tokens back" at position 5, at position 50 and at position 5,000 are three different patterns. With RoPE they're the same pattern, learned once.

That's why RoPE generalizes well within the training length, and why most modern language models use it.

---

## Why it breaks at length

![A spectrum of speeds](images/frequency-spectrum.png)

Each pair turns at its own speed. Together they run from very fast to very slow.

The speed of pair i is θᵢ = 10000^(−2i/d). With d = 128, pair 0 turns about 1 radian per position, pair 32 about 0.01, and pair 63 about 0.00012.

Fast pairs change a lot from one token to the next, so they tell neighbours apart. Slow pairs barely move, so they carry long-range position. It's the slow ones that cause trouble at long lengths.

![What training showed the model](images/what-training-showed.png)

During training, the slowest pairs barely turn at all. The model never learns what their larger angles mean.

Trained on 4,096 positions, the fastest pair makes about 652 full turns, so it sees every angle many times. The slowest pair only reaches 0.47 radians, less than a tenth of one turn.

At position 32,768, that slow pair reaches 3.8 radians, eight times beyond anything it saw. The model has to guess what that means. The usual signs are rambling or repetition in the middle of long prompts, and instructions being ignored.

---

## Extending context

![Position interpolation](images/position-interpolation.png)

Position interpolation keeps every angle familiar by squeezing the new positions back into the trained range.

To go from 4K to 32K, multiply every position by 4,096 ÷ 32,768 = 0.125. Position 32,768 now looks like 4,096, and every angle stays inside what training covered.

The cost is resolution. Neighbouring tokens are now 8× closer in angle, so the model finds it harder to tell them apart. A short fine-tune at the new length usually recovers most of the quality.

![Three ways to extend RoPE](images/three-methods.png)

Position interpolation is the cheapest. Two refinements keep more local detail.

**NTK-aware scaling** stretches the frequency base instead of the positions, so fast pairs stay sharp and slow pairs stretch. **YaRN** goes further: it treats each frequency range differently and adds attention scaling. It keeps the most detail but usually needs fine-tuning.

Training at the target length is still the most reliable option, if you can afford it. And don't just raise the base by hand. Without the full method, rotations get too slow and nearby positions blur.

![When long prompts go wrong](images/long-prompt-checklist.png)

A short checklist for poor output on long inputs.

**1.** Is the input longer than the training length? If so, you need PI, NTK-aware scaling or YaRN. **2.** Is the right base in use? Using an extended base without the matching training breaks things. **3.** Were the cos and sin tables built long enough? Tables built for 4K won't cover 32K. **4.** Is the start and end fine but the middle poor? That's the classic extrapolation failure.

If a model is coherent for 4K tokens and then turns repetitive in the middle of an 8K prompt, the likely cause is RoPE extrapolation. Apply PI or NTK-aware scaling and fine-tune briefly.

---

## Summary

- RoPE rotates each pair of query and key dimensions by position × speed.
- The attention score depends only on the distance between tokens.
- Speeds range from about 1 radian per position to about 0.0001.
- Slow pairs barely turn in training, so long inputs give them unseen angles.
- Position interpolation squeezes positions. NTK and YaRN keep more local detail.

---

**Previous:** [Part 4: Long Context Pathologies](../04-long-context-pathologies/README.md) · **Next:** [Part 6: Tokenization Trade-offs](../06-tokenization-tradeoffs/README.md) · [All parts](../README.md)
