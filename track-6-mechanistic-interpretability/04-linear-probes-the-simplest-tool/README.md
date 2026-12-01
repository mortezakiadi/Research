# Linear Probes: The Simplest Tool

Training a tiny classifier on frozen activations to find where information lives.

![Cover](images/cover.png)

*Track 6: Mechanistic Interpretability · Part 4 of 24 · [All parts](../README.md)*

---

## The big idea

A linear probe is logistic regression on a layer's activations. Training one per layer shows where a property becomes linearly readable. Keeping it linear is what makes success meaningful.

---

## The simplest tool

![A linear probe](images/probe.png)

A linear probe is a small classifier trained to read a property from a model's activations.

Freeze the model, collect activations at some layer, label them with the property (part of speech, sentiment, a country's capital), and fit a linear classifier. High held-out accuracy means the property can be read off linearly from that layer.

![Probing every layer](images/by-layer.png)

Training one probe per layer shows where information appears.

In a typical pattern, accuracy is near the baseline in early layers, rises through the middle, and levels off. The layer where it first rises is where the model starts to represent that property in a linearly readable way.

![Why linear](images/linear-why.png)

Probes are kept simple on purpose.

A linear probe can only succeed if the information is laid out in a way later layers could easily use. A powerful probe can learn the task on its own, which makes its success hard to interpret. [Part 6](../06-the-limits-of-probing/README.md) goes further.

---

## Summary

- A probe is a small classifier on frozen activations.
- One probe per layer shows where information appears.
- Linear probes test whether info is directly readable.
- Compare against a baseline.

---

**Previous:** [Part 3: TransformerLens Deep Dive](../03-transformerlens-deep-dive/README.md) · **Next:** [Part 5: Probing Methodology](../05-probing-methodology/README.md) · [All parts](../README.md)
