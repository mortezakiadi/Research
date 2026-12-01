# Scaling Laws and μ-Transfer

How loss falls with model size and data, how to split a compute budget, and how to carry settings to a bigger model.

![Cover](images/cover.png)

*Track 0: Foundations · Part 7 of 9 · [All parts](../README.md)*

---

## The big idea

Loss falls as a power law in parameters and tokens, down to a floor no model can beat. For a fixed budget, train on about 20 tokens per parameter. Then use μ-Transfer so the learning rate you found on a small model still works on a big one.

---

## The law

![Loss follows a power law](images/power-law.png)

Model loss falls along a smooth curve as you add parameters and data, but it never reaches zero.

The Chinchilla fit is L = A ÷ N^α + B ÷ D^β + C, with A = 406.4, B = 410.7, α = 0.34, β = 0.28 and C = 1.69. The first term shrinks with more parameters N. The second shrinks with more tokens D. C is the floor: the loss left over that no model can remove, because language itself is uncertain.

Trained at 20 tokens per parameter, a 100M model lands near 3.49, 1B near 2.58, 10B near 2.13, and 100B near 1.91. Each step is 10× more parameters, and each gain is smaller than the one before.

![Training compute is about 6 × N × D](images/six-n-d.png)

A quick way to estimate training cost: 6 × parameters × tokens.

The forward pass costs about 2 FLOPs per parameter per token: one multiply and one add. The backward pass costs about twice that. So the total is about 6 × N × D.

For Chinchilla, 70B parameters × 1.4T tokens × 6 is about 5.9e23 FLOPs. Divide by your GPUs' real FLOP/s to get a wall-clock estimate before you start.

---

## Compute-optimal training

![About 20 tokens per parameter](images/twenty-tokens-per-param.png)

For a fixed budget, the best split trains on about 20 tokens for every parameter.

GPT-3 had 175B parameters and saw 300B tokens, under 2 tokens per parameter. Chinchilla had 70B parameters and saw 1.4T tokens, 20 per parameter. Chinchilla matched the larger model's quality with less compute. GPT-3 was undertrained.

The fit says the best N and the best D both grow with the square root of the compute budget. Double the budget and both grow by about 1.4×.

![Splitting a compute budget](images/split-a-budget.png)

Given a budget, you can solve for the model size and token count directly.

Put D = 20N into C = 6ND and you get C = 120N². For C = 1e23 FLOPs, N = √(1e23 ÷ 120) ≈ 28.9B parameters, and D = 20N ≈ 577B tokens. The fitted law predicts a loss of about 2.01.

That's the starting point. The next two pictures show what more compute buys and when to leave this split on purpose.

![What 10× more compute buys](images/ten-x-compute.png)

Ten times the compute does not cut the loss ten times. It only shrinks the part above the floor, and only by a little.

Each row is ten times the budget of the one before, split the compute-optimal way. Going from 1e23 to 1e24 takes the loss from 2.012 to 1.918. The part above the floor goes from 0.322 to 0.228, about 1.41× smaller.

That's the shape of every scaling decision: steady but shrinking gains, against a floor that never moves.

![Train past the optimum when serving dominates](images/overtrain-for-serving.png)

Compute-optimal means cheapest to train. If a model will serve millions of requests, cheapest to run can matter more.

Serving cost per token grows with the number of parameters. A smaller model trained on more tokens can reach the same loss as a bigger compute-optimal one. Training costs more, but every request after that costs less.

Llama 2 70B was trained on 2T tokens, about 29 per parameter, past the 1.4T a compute-optimal split would choose. If it matches a 120B compute-optimal model, it costs about 70 ÷ 120 ≈ 58% as much per token to serve.

---

## Moving to a bigger model

![The learning rate doesn't transfer](images/lr-does-not-transfer.png)

Under the default way layers are set up, the best learning rate moves as a model gets wider. Copying it from a small model can make the big one diverge.

The picture sketches the idea. A width-256 proxy is happiest at 3e-4. A width-4,096 model, set up the standard way, wants a learning rate about 16 times smaller. Using 3e-4 there would put it far up the right side of its curve.

Re-tuning at every size is expensive. A failed run on a large model can cost more than all the small experiments together.

![μ-Transfer scaling rules](images/mu-transfer-rules.png)

μ-Transfer changes how layers scale with width so the best settings stay put. Tune once on a narrow model, then scale.

The main rules: multiply the learning rate by base width ÷ width, multiply the init std by √(base width ÷ width), and scale the output layer by base width ÷ width.

Going from width 256 to 4,096, the multiplier is 0.0625, so a learning rate of 3e-4 becomes about 1.9e-5. Going from 512 to 8,192, it's 1/16, so 6e-4 becomes about 3.75e-5.

![Stay inside the fitted range](images/fitted-range.png)

A scaling law is a curve fitted to the runs you made. Outside those runs, it's an educated guess.

The Chinchilla coefficients come from models up to about 70B. Going to 1T parameters assumes the same curve keeps going. Data quality limits, architecture changes or new abilities can all bend it.

Labs fit their own laws on many small runs first, then use them to choose the big run. They check the big run early against the prediction, and stop if it drifts.

---

## Summary

- Loss = A ÷ N^α + B ÷ D^β + C. The floor C (about 1.69 here) never moves.
- Training compute ≈ 6 × N × D.
- Compute-optimal is about 20 tokens per parameter. Both N and D grow with √compute.
- If serving cost dominates, train a smaller model on more tokens.
- Under μ-Transfer, scale lr by base width ÷ width. 256 → 4,096 turns 3e-4 into about 1.9e-5.

---

**Previous:** [Part 6: Initialization and Residual Connections](../06-initialization-and-residual-connections/README.md) · **Next:** [Part 8: Bandwidth and Profiling](../08-bandwidth-and-profiling/README.md) · [All parts](../README.md)
