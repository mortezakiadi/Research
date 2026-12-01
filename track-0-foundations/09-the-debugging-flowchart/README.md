# The Debugging Flowchart

Name the shape of the loss curve, read the gradients, and apply the right first fix without trial and error.

![Cover](images/cover.png)

*Level 0: Foundations · Part 9 of 9 · [All parts](../README.md)*

---

## The big idea

Debugging a training run follows a fixed order: name the loss-curve shape, read gradient statistics layer by layer, check the data, then compare settings with a run you know works. Change one thing at a time and log what happened.

---

## Name the shape first

![The master debugging flowchart](images/master-flowchart.png)

Good debugging follows a fixed order. Classify the loss curve, look at gradients layer by layer, check the data, and only then compare settings with a known good run.

The flowchart starts with one question: what is the loss doing? **Divergence** (it jumps to inf or NaN) points to the learning rate, NaN gradients and the FP16 loss scale. A **plateau** (it stops falling while still high) points to vanishing gradients, unshuffled data and initialization. **Instability** (it swings up and down) points to a small batch, missing warmup and the loss scale. **Overfitting** (validation loss rises while training loss falls) calls for regularization, a smaller model or more data.

![Four loss-curve shapes](images/four-shapes.png)

Each failure has its own shape. Learn to recognize them at a glance.

Divergence is calm for a long time and then shoots up. A plateau falls quickly and then goes flat while still high. Instability swings around a trend instead of following it. Overfitting is the one where training loss keeps falling but validation loss turns and climbs.

Naming the shape correctly cuts the list of suspects to three.

---

## The three training failures

![Pattern 1: divergence](images/divergence.png)

Divergence is sudden. The loss is fine for a long time, then a gradient spike throws the weights off and everything becomes NaN.

In this run the loss sits at 2.3 for 500 steps. At step 501 it jumps to 847 and at step 502 it's NaN. The gradient norm went from 1.2 to 4,500 in one step. That's a spike with nothing to stop it.

Fixes, in order: clip the total gradient norm at 1.0, lower the learning rate, and look at the batch that caused the spike. It may be corrupted. In FP16, also check the scaler's overflow count from [Part 2](../02-gradient-flow-under-pressure/README.md).

![Pattern 2: plateau or convergence](images/plateau-or-converged.png)

A flat loss can mean the model is done, or that it's stuck. You have to tell them apart before you act.

This 7B model fell from 3.1 to 2.8 in 2K steps, then stayed between 2.79 and 2.81 for 8K more. The average gradient norm is 3e-5, which is very small.

Compare the loss with what [scaling laws](../07-scaling-laws-and-mu-transfer/README.md) predict for this size and data, and look at per-layer gradient norms. If the loss is well above the prediction and early layers' gradients are near zero, it's a plateau. The first fix is a short run at a higher learning rate, then a look at initialization and precision.

![Pattern 3: instability](images/instability.png)

Instability means the loss swings much more than it should. Measure it, then fix it cheapest first.

A handy measure is the coefficient of variation: the standard deviation of recent loss divided by its mean. Above about 0.2 the swings are large. This 64-GPU run shows 0.35 and 12 spikes above three standard deviations. It uses Adam at 3e-4 with no warmup and a global batch of 2,048.

Ranked by cost: add warmup first (a config change), then lower the learning rate (may slow progress), then grow the batch (needs memory or gradient accumulation).

---

## Habits that make it fast

![Quick reference card](images/quick-reference.png)

Keep this card next to your training dashboard.

Each row pairs a symptom with the first thing to check and the fix that usually works. NaN loss: check gradient norms, then lower the learning rate and clip. Stuck loss: check gradient size, then raise the learning rate or fix init. Swinging loss: check batch size and learning rate. Rising validation loss: add dropout or weight decay. Slow progress: raise the learning rate and check warmup. Out of memory: shrink the batch or add checkpointing.

![A small training monitor](images/training-monitor.png)

You can only debug what you logged. Three numbers every step are enough to catch most failures early.

Log the loss, the total gradient norm and the learning rate on every step. Then alert on three rules: the loss is NaN or inf, the gradient norm goes above 100, or it drops below 1e-7.

Tools like TensorBoard or Weights & Biases draw the curves. PyTorch's anomaly detection can point to the operation that first produced a NaN.

![Change one thing at a time](images/one-change.png)

The habit that separates diagnosis from guessing: change one thing per run and write down the result.

If you change the learning rate, the batch size and the warmup together and the loss improves, you've learned almost nothing. You don't know which change helped, or whether one of them made things worse.

One change per run feels slower but finds the cause sooner, and the log becomes a record of what this model is sensitive to.

![Debugging changes with scale](images/debugging-at-scale.png)

The bigger the run, the more each failure costs, and the earlier you have to catch it.

On one GPU you can try many small things quickly. On 8, runs are longer, so log everything. On 64 or more, a failure is expensive, so test small before scaling up. On 1,000 or more, you can't afford restarts, so monitoring and early stopping have to be automatic.

At every scale, one cheap test pays for itself: before a long run, train on a single batch for 50 steps. If the loss doesn't go close to zero, there's a bug in the code.

![The whole level as a toolkit](images/track-toolkit.png)

Each part of this level gives you one question to ask when something breaks.

Will it fit? Are gradients rounding to zero? Is momentum too high? Is the schedule right? Does every weight get a gradient? Is the variance steady through the layers? Is this loss what scaling predicts? Where do the bytes go? And what shape is the loss curve?

These same ideas come back in [Level 1](../../track-1-modern-llm-training/01-attention-as-routing/README.md), which applies them to attention, the KV cache, tokenization, data and modern architectures.

---

## Summary

- Start from the loss shape: divergence, plateau, instability or overfitting.
- Divergence after stable steps usually means a gradient spike. Clip at 1.0 and lower the LR.
- Tell a plateau from convergence with per-layer gradient norms and the loss scaling predicts.
- For instability, try warmup first, then a lower LR, then a bigger batch.
- Log loss, gradient norm and LR every step. Change one thing at a time.

---

**Previous:** [Part 8: Bandwidth and Profiling](../08-bandwidth-and-profiling/README.md) · **Next:** [Level 1, Part 1: Attention as Routing](../../track-1-modern-llm-training/01-attention-as-routing/README.md) · [All parts](../README.md)
