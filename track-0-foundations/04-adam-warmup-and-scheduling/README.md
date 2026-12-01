# Adam, Warmup and Scheduling

How Adam gives every weight its own step, why weight decay must be decoupled, and how to shape the learning rate over time.

![Cover](images/cover.png)

*Track 0: Foundations · Part 4 of 9 · [All parts](../README.md)*

---

## The big idea

Adam divides each weight's average gradient by its typical size, so steady weights take full steps and noisy ones take small steps. Around that, the learning rate needs a warmup to start safely and a decay to finish well.

---

## How Adam works

![Adam gives every weight its own step](images/adam-per-weight.png)

Adam divides each weight's average gradient by the typical size of its gradient. So each weight gets its own step size.

On the left, a weight sees the same gradient, 0.1, for 100 steps. Its average is 0.1 and its typical size (the RMS) is also 0.1. The ratio is about 1, so it moves a full learning rate each step.

On the right, a weight's gradient flips between +1 and −1. Its average is close to zero, but its typical size is 1. The ratio is about 0.05, so it barely moves. Adam is a kind of normalization: what matters is how consistent a gradient is, not how big.

![Adam in five lines](images/adam-in-five-lines.png)

The whole algorithm is five short lines. Each one has a plain job.

**1.** Keep a running average of the gradient, called m. That's the usual direction. **2.** Keep a running average of the gradient squared, called v. That's how big the gradient usually is. **3.** Both averages start at zero, so divide each by a correction factor to undo that early bias. **4.** Divide m by √v (plus a tiny ε so you never divide by zero). **5.** Move the weight by the learning rate times that ratio.

Steps 1 and 5 alone are momentum. Step 4 is what makes Adam adaptive.

![Why bias correction matters](images/bias-correction.png)

Both averages start at zero, so early on they are too small. Bias correction divides them back up to size.

After t steps, m has only reached (1 − 0.9ᵗ) of its true value and v has reached (1 − 0.999ᵗ). Because v recovers much more slowly, the ratio m ÷ √v comes out too large if you skip the correction. With a steady gradient it's about 3× too big at step 1 and about 6.6× too big around step 12, still about 3.2× at step 100, and about 1.3× at step 1,000.

The green line shows the corrected version, which is right from the first step. Leaving the correction out makes the early steps far too aggressive. You'd need a much longer warmup to survive them.

![Adam vs AdamW](images/adam-vs-adamw.png)

Weight decay must be applied outside Adam's scaling. That's the only difference between Adam with L2 and AdamW, and it matters.

With plain Adam, the decay term is added to the gradient. It then gets divided by √v like everything else. Weights with large gradients, like common embeddings, end up with almost no decay. Rarely updated weights end up with a lot.

AdamW subtracts the decay after the adaptive step, so every weight is pulled toward zero by the same fraction. That's why transformers are trained with AdamW.

---

## The learning rate over time

![Warmup, then cosine decay](images/warmup-and-cosine.png)

The standard schedule for large models has two phases. First the learning rate ramps up in a straight line. Then it eases down along a cosine curve.

Here the run is 10,000 steps long. For the first 1,000 the rate climbs from 0 to its peak of 1e-4, so it's 5e-5 at step 500. Then it follows half a cosine down toward 1e-6. Halfway through the decay it's about 5e-5, and it reaches the floor at the end.

Warmup protects the start. The slow decay lets the model settle into a minimum at the end.

![Why warmup is needed](images/why-warmup.png)

At random initialization, gradients point in nearly random directions. Big steps in random directions cause loss spikes.

On the left, the first gradients disagree with each other, and taking full-size steps would amplify that noise. On the right, after a few hundred small steps, the gradients start to agree, and big steps are now safe.

Warmup is like letting an engine warm up before you drive fast. If a run shows NaN at step 50, when the learning rate is still tiny, the learning rate isn't the cause. Look at the data, the initialization and the precision settings first.

![The linear scaling rule](images/linear-scaling-rule.png)

A bigger batch gives a less noisy gradient, so you can afford a bigger step. The simple rule: multiply the learning rate by the same factor as the batch.

Starting from batch 256 and lr 0.001, batch 2,048 gives lr 0.008, and batch 32,768 gives lr 0.128. For ImageNet this works up to roughly 32K, then breaks. Past that point, layer-wise optimizers like LARS and LAMB are used instead.

As an example, a 7B model tuned at batch 256, lr 3e-4 and 2,000 warmup steps would go to lr 2.4e-3 at batch 2,048. The warmup should grow too, so the larger rate doesn't arrive before the gradients settle. Remember that [Part 3](../03-sgd-and-momentum/README.md) gave a gentler √k rule based on noise. The linear rule is more aggressive, and warmup is what makes it workable.

---

## In practice

![Three common optimizer mistakes](images/optimizer-mistakes.png)

Three mistakes show up again and again. Each looks like a tuning problem but is really a setup problem.

**No bias correction:** the first steps come out several times too large, so runs are unstable at the start or need a long warmup. **Weight decay inside the gradient:** Adam rescales it, so embeddings and other big-gradient weights barely decay. Use AdamW. **Scaling the learning rate without scaling warmup:** the larger rate hits before the gradients are stable.

![A common large-model recipe](images/large-model-recipe.png)

A recipe that large language model runs often start from: AdamW with β2 = 0.95, gradient clipping at 1.0, and warmup followed by cosine decay.

A slightly lower β2 (0.95 instead of 0.999) makes v react faster when the gradient size changes, which helps keep long runs stable. Clipping caps the total gradient norm so one bad batch can't throw the weights far.

Adam's state also adds up. Storing m and v in 8 bits instead of 32 cuts optimizer memory by 75%. For a 7B model that's about 56 GB down to 14 GB, with little effect on quality. Adafactor is another option that keeps less state.

---

## Summary

- Adam divides the average gradient by its RMS. Steady gradients get full steps, noisy ones get small steps.
- Bias correction undoes the zero start of m and v. Without it, early steps are several times too large.
- Use AdamW: apply weight decay after the adaptive scaling, not inside the gradient.
- Warm up linearly, then decay along a cosine. Warmup protects the noisy start.
- Scaling batch by k, scale lr by k (up to a limit), and scale warmup too.

---

**Previous:** [Part 3: SGD and Momentum](../03-sgd-and-momentum/README.md) · **Next:** [Part 5: Backprop as Graph Transformation](../05-backprop-as-graph-transformation/README.md) · [All parts](../README.md)
