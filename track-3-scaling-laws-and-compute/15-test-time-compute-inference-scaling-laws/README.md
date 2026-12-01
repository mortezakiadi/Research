# Test-Time Compute: Inference Scaling Laws

How spending more compute per answer can stand in for a bigger model, and when it pays off.

![Cover](images/cover.png)

*Track 3: Scaling Laws and Compute · Part 15 of 23 · [All parts](../README.md)*

---

## The big idea

Instead of training a bigger model, you can let a model think longer, or sample many answers and check them. It pays off for hard, low-volume questions with a good verifier, and wastes money on easy, high-volume ones.

---

## Spending compute at answer time

![Two places to spend compute](images/two-ways.png)

You can improve answers by training a better model, or by spending more compute on each answer.

Reasoning models spend extra tokens working through a problem before answering. For hard, low-volume questions, that can beat a larger model. For easy, high-volume ones, it's waste.

![Best-of-N](images/best-of-n.png)

Sampling several answers raises the chance that one of them is right.

If each sample is right 70% of the time and samples are independent, the chance that at least one of 10 is right is 1 − 0.3^10 ≈ 99.9%. But you still have to pick that one. A weak verifier will often choose a confident wrong answer, so the verifier's quality caps the gain.

![When test-time compute pays](images/when-test-time.png)

Test-time compute is worth it for hard questions where users can wait.

Some systems also decide per question how much to think, spending little on easy ones and a lot on hard ones. That adaptive budget is a large part of why reasoning models are efficient.

---

## Summary

- You can spend compute in training or at answer time.
- Best-of-N: 1 − (1 − p)^N chance one sample is right.
- The verifier caps the gain from sampling.
- Use test-time compute for hard, low-volume, latency-tolerant work.

---

**Previous:** [Part 14: Inference-Optimal Training](../14-inference-optimal-training/README.md) · **Next:** [Part 16: Quantization Scaling Laws](../16-quantization-scaling-laws/README.md) · [All parts](../README.md)
