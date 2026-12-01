# Induction Heads

How two heads compose to copy repeated patterns, and why that matters for in-context learning.

![Cover](images/cover.png)

*Track 6: Mechanistic Interpretability · Part 17 of 24 · [All parts](../README.md)*

---

## The big idea

An induction head sees 'A', attends to whatever followed an earlier 'A', and copies it. It relies on a previous-token head in an earlier layer. Induction heads form suddenly in training, alongside a jump in in-context learning.

---

## Copying patterns

![What an induction head does](images/pattern.png)

An induction head completes repeated patterns: if it saw 'A B' earlier and now sees 'A', it predicts 'B'.

At the second A, the head attends to the token that followed the first A, which is B, and copies it into the prediction. That works even for random tokens the model has never seen together, so it's a general copying mechanism (Olsson et al., 2022).

![Two heads working together](images/two-heads.png)

Induction needs two heads in different layers.

A previous-token head in an earlier layer writes, at each position, which token came just before. The induction head's keys read that, so it can find 'the position after an earlier A'. Its OV circuit then copies that token. This is K-composition: one head's output shapes another's keys.

![Why it matters](images/why-matters.png)

Induction heads seem to be an important part of in-context learning.

Olsson et al. found they appear abruptly during training, at the same point the model gets much better at using earlier context. A simple test for them is a repeated random sequence: the model's loss on the second copy drops sharply once induction heads exist.

---

## Summary

- Induction: after A … A, predict what followed the first A.
- Needs a previous-token head in an earlier layer.
- Works on random tokens: a general copy mechanism.
- Forms suddenly, alongside better in-context learning.

---

**Previous:** [Part 16: Ablations and Knockouts](../16-ablations-and-knockouts/README.md) · **Next:** [Part 18: The IOI Circuit](../18-the-ioi-circuit/README.md) · [All parts](../README.md)
