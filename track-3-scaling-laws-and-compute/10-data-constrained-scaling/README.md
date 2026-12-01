# Data-Constrained Scaling

What to do when there isn't enough unique data to follow Chinchilla.

![Cover](images/cover.png)

*Track 3: Scaling Laws and Compute · Part 10 of 23 · [All parts](../README.md)*

---

## The big idea

When unique data runs short, you have to repeat it. Up to about 4 epochs costs almost nothing, but returns fall quickly after that. Then a smaller model, more data, or careful synthetic data are the options.

---

## When data runs out

![Compute-limited vs data-limited](images/two-regimes.png)

Chinchilla assumes you have as many unique tokens as you want. Often you don't.

A 70B compute-optimal run wants about 1.4T tokens. For a specialized domain, or for very large models, there may not be enough unique, high-quality text. Then the question becomes how much repeating data costs.

![What repeated data is worth](images/repeat-value.png)

Repeating data helps, but each repeat is worth less.

Muennighoff et al. (2023) found that up to about 4 passes over the same data are nearly as good as fresh tokens. Around 16 passes, extra repeats are worth much less, and beyond about 40 they add almost nothing.

![Options when data is short](images/data-options.png)

When data is the limit, you have a few options.

Repeat the data a few times, which is nearly free. Use a smaller model, which needs fewer tokens. Collect more data, which often pays off once repetition stops helping. Synthetic data adds variety, but a model trained on another model's output is bounded by what that model knows.

---

## Summary

- Chinchilla assumes unlimited unique data.
- Up to about 4 epochs are nearly as good as new data.
- Returns drop sharply past about 16 epochs.
- Then use a smaller model, collect more data, or add careful synthetic data.

---

**Previous:** [Part 9: Budget Planning: Allocating Limited Compute](../09-budget-planning-allocating-limited-compute/README.md) · **Next:** [Part 11: Epoch Degradation: The Cost of Repetition](../11-epoch-degradation-the-cost-of-repetition/README.md) · [All parts](../README.md)
