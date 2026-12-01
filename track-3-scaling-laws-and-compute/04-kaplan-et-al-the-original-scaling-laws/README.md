# Kaplan et al.: The Original Scaling Laws

The 2020 laws that said to grow models faster than data, and why that advice was revised.

![Cover](images/cover.png)

*Track 3: Scaling Laws and Compute · Part 4 of 23 · [All parts](../README.md)*

---

## The big idea

Kaplan et al. found that loss follows power laws and concluded that most extra compute should go to parameters: N ∝ C^0.73. That shaped GPT-3, a large model trained on relatively few tokens.

---

## Kaplan 2020

![Kaplan's split of compute](images/kaplan-split.png)

Kaplan et al. concluded that extra compute should mostly go into a bigger model.

Their fit says the best model size grows as C^0.73 and the token count as C^0.27. Ten times the compute means about 5.4× the parameters but only 1.9× the tokens. That's the logic behind GPT-3: 175B parameters trained on only 300B tokens.

![Kaplan's exponents](images/kaplan-exponents.png)

The exponents are small, which means loss falls slowly with scale.

With α_N ≈ 0.076, doubling parameters cuts the parameter term of the loss by only about 5%. The fits came from models up to about 1.3B, so the big-model advice was an extrapolation.

![Why the answer came out that way](images/why-kaplan.png)

Later work traced Kaplan's conclusion to how the runs were set up.

Hoffmann et al. (2022) pointed to learning-rate schedules that weren't matched to each run's length as a key reason. With matched schedules, the balance shifted strongly toward more data. [Part 5](../05-hoffmann-chinchilla-the-revision/README.md) covers that revision.

---

## Summary

- Kaplan: N ∝ C^0.73, D ∝ C^0.27.
- 10× compute → about 5.4× parameters, 1.9× tokens.
- GPT-3 followed this: 175B parameters, 300B tokens.
- Unmatched learning-rate schedules pushed the result toward bigger models.

---

**Previous:** [Part 3: Uncertainty and Prediction Intervals](../03-uncertainty-and-prediction-intervals/README.md) · **Next:** [Part 5: Hoffmann / Chinchilla: The Revision](../05-hoffmann-chinchilla-the-revision/README.md) · [All parts](../README.md)
