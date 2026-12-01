# Inference-Optimal Training

Why widely served models are smaller and trained far longer than Chinchilla suggests.

![Cover](images/cover.png)

*Track 3: Scaling Laws and Compute · Part 14 of 23 · [All parts](../README.md)*

---

## The big idea

If a model will be served heavily, minimize training plus serving cost. That favours a smaller model trained on far more than 20 tokens per parameter, as the Llama models were. Over-training has limits, so don't shrink below the size the task needs.

---

## Train small, train long

![A different objective](images/objective.png)

If a model will serve a lot of traffic, you should minimize total cost, not training cost alone.

A smaller model is cheaper on every request. Training it on more tokens recovers much of the quality lost by shrinking it. The extra training cost is paid once. The savings are paid on every request.

![Tokens per parameter in practice](images/overtraining.png)

Models built to be served widely are often trained far past 20 tokens per parameter.

Llama 1 7B saw 1T tokens, about 143 per parameter. Llama 2 7B saw 2T. Llama 3 8B saw about 15T, nearly 1,900 per parameter. These small models are cheap to run and still get better with more data.

![Don't go too small](images/capability-floor.png)

Over-training has limits. Some tasks need a model of a certain size.

The data term of the loss falls slowly, so each doubling of tokens helps less. And some abilities need enough parameters regardless of how long you train. Pick the smallest model that clears your quality bar and fits your serving hardware, then train it as long as the budget allows.

---

## Summary

- Minimize training + serving cost, not training loss alone.
- Smaller models trained longer are cheaper to serve.
- Llama 3 8B saw about 1,900 tokens per parameter.
- Don't go below the size the task needs.

---

**Previous:** [Part 13: Training vs Inference Cost](../13-training-vs-inference-cost/README.md) · **Next:** [Part 15: Test-Time Compute: Inference Scaling Laws](../15-test-time-compute-inference-scaling-laws/README.md) · [All parts](../README.md)
