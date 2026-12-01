# The Scaling Hypothesis

How smooth power laws turned model sizing from a gamble into a prediction.

![Cover](images/cover.png)

*Track 3: Scaling Laws and Compute · Part 1 of 23 · [All parts](../README.md)*

---

## The big idea

Loss falls along a smooth power law as parameters, data and compute grow. Fit it on small runs and you can predict a large run's loss before paying for it.

---

## From guessing to predicting

![Before and after scaling laws](images/before-after.png)

Before 2020, nobody could say how much better a 3B model would be than a 1B one. Scaling laws turned that into arithmetic.

Kaplan et al. (2020) trained dozens of models from about 10M to 1.3B parameters and found that loss falls along a smooth power law in parameters, data and compute. If the curve holds, you can fit it on cheap runs and predict an expensive one.

![Loss falls smoothly with scale](images/smooth-curve.png)

The key observation is that loss doesn't jump around as models grow. It falls along a smooth curve toward a floor.

Using the Chinchilla fit at 20 tokens per parameter, loss goes from about 3.49 at 100M parameters to 2.58 at 1B, 2.13 at 10B and 1.91 at 100B. Each 10× buys less than the last, and the curve never goes below about 1.69.

![Compute is about 6ND](images/six-nd.png)

Scaling laws are stated in terms of compute, and compute is about six times parameters times tokens.

That one equation ties the three quantities together. Fix any two and the third follows. [Part 7](../07-flops-estimation-the-6nd-rule/README.md) derives it and shows when it's off.

---

## Summary

- Loss falls along a smooth power law in parameters, data and compute.
- That lets you fit cheap runs and predict expensive ones.
- Gains shrink with each 10× and approach a floor.
- Compute ≈ 6 × parameters × tokens.

---

**Previous:** [Level 2, Part 21: Capstone: Simulate 7B Training](../../track-2-distributed-training/21-capstone-simulate-7b-training/README.md) · **Next:** [Part 2: Fitting Power Laws from Data](../02-fitting-power-laws-from-data/README.md) · [All parts](../README.md)
