# Capstone Part 3: Build a Cost Estimator

Chain 6ND, MFU, prices and the fitted loss law into one tool for planning runs.

![Cover](images/cover.png)

*Track 3: Scaling Laws and Compute · Part 23 of 23 · [All parts](../README.md)*

---

## The big idea

A cost estimator chains FLOPs, GPU-hours and price, and adds the predicted loss from a fitted law. MFU is the riskiest input, because cost grows as utilization falls.

---

## A reusable estimator

![What the estimator does](images/estimator.png)

A cost estimator chains the track's formulas together.

Given a model size and token count, compute FLOPs with 6ND, GPU-hours from peak and MFU, dollars from price, and predicted loss from the fitted law. Or work backward: given a target loss, search for the cheapest size and token count that reaches it.

![Worked examples](images/examples.png)

Here are a few runs pushed through the estimator.

A 7B model on 2T tokens comes to about 0.06M H100-hours and $0.15M. 70B on 2T is ten times that. A 405B model on 15.9T tokens, roughly Llama 3's largest, comes to about 27.13M H100-hours and $67.82M for compute alone at these assumptions. Real projects add pilots, failures and staff on top.

![What moves the answer most](images/sensitivity.png)

Cost is directly proportional to price, tokens and parameters, and inversely proportional to MFU.

That makes MFU the riskiest input: a quarter less utilization means a third more cost. Measure MFU on a short real run before trusting any estimate, and revisit hardware prices regularly.

---

## Summary

- Estimator: N, D → 6ND → GPU-hours → dollars, plus predicted loss.
- 7B × 2T on H100s at 40% MFU ≈ $0.15M of compute at $2.50/hour.
- Cost is proportional to price, tokens and size.
- MFU is the riskiest input. Measure it early.

---

**Previous:** [Part 22: Capstone Part 2: Analyze a Real Paper](../22-capstone-part-2-analyze-a-real-paper/README.md) · **Next:** [Level 4, Part 1: Why Post-Training: The Gap Between Capable and Useful](../../track-4-post-training-and-alignment/01-why-post-training/README.md) · [All parts](../README.md)
