# Initialization and Residual Connections

Why the scale of random weights must depend on layer width, and how a single plus sign lets networks go deep.

![Cover](images/cover.png)

*Track 0: Foundations · Part 6 of 9 · [All parts](../README.md)*

---

## The big idea

Every layer multiplies its signal by a factor that depends on weight variance and width. Above 1, values explode with depth. Below 1, they vanish. Initialization sets that factor to 1, and residual connections give gradients a path that doesn't shrink.

---

## The variance problem

![Each layer multiplies the signal](images/layers-multiply.png)

Every layer multiplies the size of its signal by some factor. Over many layers, that factor compounds.

For a linear layer, the variance of the output is fan_in × Var(W) × the variance of the input. Call that product the per-layer factor. At 1.1, the variance after 50 layers is about 117 times bigger. At 0.9 it's about 0.005, almost nothing. Only a factor of exactly 1 keeps the signal steady.

The same thing happens to gradients on the way back. So the goal of initialization is simple: choose the weight variance so the per-layer factor is 1.

![A std of 1.0 blows up](images/std-one-blows-up.png)

A weight std of 1.0 sounds harmless. In a wide network it's a disaster.

With width 512 and std 1.0, each linear layer multiplies the variance by 512. ReLU then halves it, so the factor is 256. By layer 10 the variance is 256¹⁰, about 1e24. Numbers that big overflow and the loss is NaN on the very first step.

The fix is to set the std so the factor is 1. For ReLU that's √(2 ÷ 512) ≈ 0.0625.

---

## Two standard recipes

![Xavier and He initialization](images/xavier-and-he.png)

Two formulas cover almost every case. Xavier is for activations that are symmetric around zero. He is for ReLU.

Keeping the forward signal steady needs Var(W) = 1 ÷ fan_in. Keeping the backward signal steady needs 1 ÷ fan_out. Xavier splits the difference: std = √(2 ÷ (fan_in + fan_out)). He uses std = √(2 ÷ fan_in), twice the forward variance, because ReLU throws half of it away.

For a layer with fan_in 1,024 and fan_out 4,096, Xavier gives about 0.0198 and He gives about 0.0442. If GELU comes next, Xavier is the better pick, because GELU is close to symmetric near zero.

![Why ReLU needs twice the variance](images/relu-halves.png)

ReLU turns every negative value into zero. For inputs centered on zero, that removes about half the variance.

On the left are values before ReLU, with variance 1. On the right, the positive half is unchanged and the negative half is flattened to zero. The variance drops to about half.

If you don't make up for that loss, the signal halves at every layer and fades away. He initialization doubles the weight variance to cancel it.

![Match the init to the activation](images/match-init.png)

Using the wrong formula is a common, silent mistake.

With ReLU, Xavier is too small and the signal fades. With tanh or sigmoid, He is twice too much, because those functions keep the variance near zero instead of halving it, and activations grow layer by layer. GELU behaves like tanh near zero, so Xavier is the safer choice.

Different parts of a model also have different fan-in and fan-out. A single std of 0.02 everywhere is a fine rough start, but it isn't ideal for very deep or very wide models.

---

## Residual connections

![A residual connection adds a highway](images/residual-highway.png)

A residual connection adds the input straight to the output: y = x + F(x). That one plus sign changes how gradients flow.

For a plain layer, the gradient that flows back is ∂F/∂x. If that's small, it shrinks at every layer. For a residual layer it's 1 + ∂F/∂x. The 1 comes from the skip path, the green arrow that goes around F.

Even when F's own gradient is tiny, the gradient passes through the skip path unchanged. This is why networks with residual connections can be hundreds or even a thousand layers deep.

![How much gradient reaches layer k](images/gradient-reach.png)

Compare a plain stack with a residual one when each block's own gradient factor is 0.8.

Without skip paths, the gradient 50 layers back is 0.8^50 ≈ 1.4e-5. In FP16, a little more depth or a smaller factor would push it below the floor from [Part 2](../02-gradient-flow-under-pressure/README.md). With skip paths, the identity route carries the gradient all the way back at full size.

This is simplified: real residual gradients also include the blocks' own terms. But the key point holds. The skip path guarantees a route that doesn't shrink.

![Pre-norm vs post-norm](images/pre-vs-post-norm.png)

Where you put LayerNorm matters. Modern transformers put it before each block, not after.

Post-norm, used in the original Transformer, normalizes after the add: y = LayerNorm(x + F(x)). The normalization sits on the main path, so the clean skip route is broken. Pre-norm, used from GPT-2 on, normalizes only the input to the block: y = x + F(LayerNorm(x)). The skip path stays clean.

Pre-norm trains more stably, especially in deep models, and usually needs less warmup.

![Scaling the residual branches](images/residual-scaling.png)

Each residual branch adds its own variance to the main stream. In a deep model that adds up, so the branch outputs are scaled down.

A 48-layer transformer has 96 branches, one attention and one feed-forward per layer. If each adds unit variance, the stream ends up at 1 + 96 = 97 times its starting variance. GPT-2 style scaling multiplies each branch's output by 1/√(2 × 48) ≈ 0.102, so each adds only 1/96 and the total ends at about 2.

Without the scaling, activations grow with depth and deep models become unstable.

![A typical transformer starting point](images/transformer-init.png)

Most transformer codebases start from roughly these values.

Embeddings use a normal distribution with std 0.02. Attention projections use Xavier or a small fixed std. Feed-forward layers use He for ReLU and Xavier for GELU. The output of every residual branch gets the extra 1/√(2 × layers) factor.

Why 0.02? It works well in practice for language models. The exact value matters less than being in the right range.

---

## Summary

- Each layer multiplies variance by fan_in × Var(W). Aim for a factor of 1.
- Xavier: √(2 ÷ (fan_in + fan_out)) for symmetric activations. He: √(2 ÷ fan_in) for ReLU.
- Residual connections make the gradient 1 + ∂F/∂x, a highway to early layers.
- Pre-norm keeps the skip path clean and trains more stably than post-norm.
- Scale residual branch outputs by 1/√(2 × layers) so the stream's variance doesn't grow with depth.

---

**Previous:** [Part 5: Backprop as Graph Transformation](../05-backprop-as-graph-transformation/README.md) · **Next:** [Part 7: Scaling Laws and μ-Transfer](../07-scaling-laws-and-mu-transfer/README.md) · [All parts](../README.md)
