# Epoch Degradation: The Cost of Repetition

Why each pass over the same data teaches less, and how to report and plan around it.

![Cover](images/cover.png)

*Track 3: Scaling Laws and Compute · Part 11 of 23 · [All parts](../README.md)*

---

## The big idea

Each repeat of the data teaches the model less than the one before, and too many repeats lead to memorization. Report unique tokens and epochs separately, and treat more than about 4 epochs as a warning sign.

---

## The cost of repetition

![Each pass teaches less](images/diminishing.png)

The first pass over the data teaches the most. Each later pass teaches less, because the model has already seen those examples.

Repeats also raise the risk of memorization, so validation loss can start to rise while training loss keeps falling. Watch the gap between them.

![Report unique tokens](images/report-effective.png)

Always report how many tokens were unique and how many times they were repeated.

2T tokens made of 40 passes over 50B is a very different run from 2T unique tokens. Without the breakdown, nobody can compare results or apply scaling laws.

![A quick epoch check](images/epoch-check.png)

Divide the planned tokens by your unique tokens to get the epoch count, then check it against these bands.

These bands follow Muennighoff et al.'s findings. Exact values depend on the data and the model.

---

## Summary

- Each pass over the same data teaches less.
- Too many repeats cause memorization: watch validation loss.
- Report unique tokens and epochs, not just tokens seen.
- Above about 4 epochs, plan carefully. Above 16, get more data.

---

**Previous:** [Part 10: Data-Constrained Scaling](../10-data-constrained-scaling/README.md) · **Next:** [Part 12: Data Quality vs Quantity](../12-data-quality-vs-quantity/README.md) · [All parts](../README.md)
