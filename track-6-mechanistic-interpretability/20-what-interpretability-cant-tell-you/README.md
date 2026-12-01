# What Interpretability Can't Tell You

The unexplained remainder, the scaling problem, and why findings aren't guarantees.

![Cover](images/cover.png)

*Track 6: Mechanistic Interpretability · Part 20 of 24 · [All parts](../README.md)*

---

## The big idea

Circuits usually leave some behaviour unexplained, manual methods don't scale to large models, and explaining one behaviour proves nothing about others. Findings are testable hypotheses, not guarantees.

---

## Limits

![The unexplained remainder](images/missing.png)

Even good circuits usually leave part of the behaviour unexplained.

If a circuit explains 85% of a behaviour, the other 15% might be noise, components that were missed, redundant pathways, or computation that's spread out too thinly to fit the circuit picture. You often can't tell which.

![Manual analysis doesn't scale](images/scale.png)

Methods that work on GPT-2 small don't simply scale up.

Large models have far more components and behaviours, and patching costs at least one forward pass per component tested. That's why automation is a major research direction ([Part 22](../22-research-frontiers-in-mechanistic-interpretability/README.md)).

![What it can't tell you](images/cant.png)

Interpretability findings are partial and shouldn't be read as guarantees.

Finding how a model does one thing doesn't show it can't do something else. Explanations may hold only on the inputs studied. They're still valuable as testable hypotheses and practical tools.

---

## Summary

- Good circuits still leave a remainder unexplained.
- Manual analysis can't cover large models.
- Patching cost grows with the number of components.
- Explanations are partial, not safety guarantees.

---

**Previous:** [Part 19: Circuit Validation](../19-circuit-validation/README.md) · **Next:** [Part 21: Scaling Interpretability: GPT-2 to GPT-4](../21-scaling-interpretability-gpt-2-to-gpt-4/README.md) · [All parts](../README.md)
