# SGD and Momentum

Why a little noise helps, how momentum adds memory, and the three ways it breaks.

![Cover](images/cover.png)

*Level 0: Foundations · Part 3 of 9 · [All parts](../README.md)*

---

## The big idea

The noise in minibatch SGD is a feature: it shakes the optimizer out of sharp valleys. Momentum adds a memory of past steps, which speeds things up along steady directions but also multiplies the real step size by 1 ÷ (1 − β).

---

## Noise is useful

![Sharp valleys and wide valleys](images/sharp-and-wide.png)

A real loss surface has flat stretches, saddle points and many valleys. Some valleys are sharp and narrow. Others are wide.

Full-batch gradient descent always walks straight downhill, so it tends to stop in the first valley it finds, often a sharp one. Minibatch SGD sees a slightly different surface each step, because each batch has different examples. That noise acts like a shake.

In a sharp dip (red), a small shake is enough to throw the optimizer out. In a wide valley (green), the same shake does nothing. So noise pushes training toward wide valleys, and those usually work better on new data.

![Noise is set by learning rate and batch size together](images/noise-knobs.png)

Learning rate and batch size together decide how noisy training is. That's why you tune them together.

A rough rule is that noise grows with the learning rate divided by the square root of the batch size. Setup A uses lr 0.1 at batch 256: 0.1 ÷ 16 = 0.00625. Setup B uses lr 0.4 at batch 4,096: 0.4 ÷ 64 = 0.00625. Same noise.

Keeping noise fixed means multiplying the learning rate by √k when the batch grows k times. Going from 256 to 2,048 (8×) would take lr 0.1 to about 0.28. Many large-batch recipes instead scale linearly (to 0.8 here) and add warmup to keep the early steps stable. [Part 4](../04-adam-warmup-and-scheduling/README.md) covers that rule.

---

## Adding memory

![Plain SGD zigzags, momentum rolls along](images/zigzag-vs-momentum.png)

Plain SGD uses only this step's gradient. In a narrow valley that makes it bounce from wall to wall while barely moving forward.

Both panels run 40 steps on the same stretched bowl. On the left, plain SGD spends its steps crossing the valley, because the gradient points mostly across it. On the right, momentum keeps a running sum of past gradients, called the **velocity**. The back-and-forth parts cancel out. The steady forward part keeps adding up.

The update is two lines: velocity = β × velocity + gradient, then weights = weights − lr × velocity. With β = 0.9, the velocity is about 90% history and 10% new gradient.

![Momentum multiplies the step](images/momentum-multiplies.png)

Momentum quietly makes your learning rate bigger. With a steady gradient, the velocity settles at the gradient divided by (1 − β).

With β = 0.9 that's a 10× boost, so lr 0.01 behaves like 0.1 along a steady direction. With β = 0.95 it's 20×, so lr 0.01 behaves like 0.2. With β = 0.99 it's 100×, and it takes about 100 steps to forget an old gradient.

That's why high momentum needs a lower base learning rate. If a run with lr 0.01 and β 0.95 diverges, halving the learning rate is the first thing to try.

![Nesterov momentum](images/nesterov.png)

Nesterov momentum takes the gradient at the point momentum is about to reach, not at the current point.

Classical momentum measures the slope where you are standing, then moves. If the velocity is about to carry you past the bottom, it only notices afterwards. Nesterov first jumps ahead along the velocity, measures the slope there, and corrects before arriving. Near a minimum it starts braking earlier.

With well-tuned settings the difference is often small. It's a safe default, and most frameworks offer it as a switch.

---

## When it breaks

![Three ways momentum breaks](images/momentum-failures.png)

Momentum adds new ways for training to go wrong. Each one has a clear sign in the loss curve.

**Oscillation:** the loss bounces and doesn't trend down. The real step, lr ÷ (1 − β), is too big for the curvature. Halve the learning rate. For example, lr 0.001 with β 0.99 is really a step of 0.1.

**Overshoot:** the loss falls, then rises, then falls again, in a cycle. The velocity carries you past the bottom. Drop β from 0.99 to 0.9.

**Stale velocity:** the loss spikes right after a learning-rate drop or a change in the data, then slowly recovers. The velocity still points the way the old landscape did. Reset it at those boundaries.

![Optimizer memory, SGD vs Adam](images/sgd-vs-adam-memory.png)

One reason SGD with momentum is still used at scale is memory. It keeps one extra number per weight. Adam keeps two.

In FP32 that's 4 bytes per weight for SGD and 8 for Adam. For a 7B model: 28 GB against 56 GB. For a 13B model: 52 GB against 104 GB. With 26 GB of FP16 weights on top, Adam's state can't fit on a single 80 GB A100 at all, while SGD's (52 + 26 = 78 GB) only just does.

That extra copy can decide between one GPU and two, or between a bigger batch and a smaller one.

![Which optimizer to start with](images/which-optimizer.png)

Start with Adam for most things. Switch to SGD with momentum for vision models or when memory is tight.

Language models, fine-tuning and models that mix very different inputs do better with Adam, because it gives each weight its own step size. Vision models such as ResNets have a long track record with SGD, momentum 0.9, a cosine schedule and heavy data augmentation.

When SGD works, it often generalizes a little better on held-out data. Researchers still debate why. [Part 4](../04-adam-warmup-and-scheduling/README.md) looks at how Adam works.

---

## Summary

- Minibatch noise helps training settle in wide valleys, which usually generalize better.
- Noise grows roughly with lr ÷ √batch, so tune the two together.
- Momentum keeps a running velocity. With a steady gradient it multiplies the step by 1 ÷ (1 − β).
- Oscillation: halve lr. Overshoot: lower β. Spike after a schedule change: reset velocity.
- SGD keeps 1 extra number per weight, Adam keeps 2. That can decide whether a model fits.

---

**Previous:** [Part 2: Gradient Flow Under Pressure](../02-gradient-flow-under-pressure/README.md) · **Next:** [Part 4: Adam, Warmup and Scheduling](../04-adam-warmup-and-scheduling/README.md) · [All parts](../README.md)
