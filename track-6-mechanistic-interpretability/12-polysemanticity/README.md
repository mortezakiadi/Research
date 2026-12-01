# Polysemanticity

Why most neurons respond to several unrelated things, and what that means for analysis.

![Cover](images/cover.png)

*Track 6: Mechanistic Interpretability · Part 12 of 24 · [All parts](../README.md)*

---

## The big idea

Because features are stored in superposition, most neurons respond to several unrelated features. That makes neuron labels and single-neuron ablations misleading, and motivates finding feature directions directly.

---

## One neuron, many meanings

![Monosemantic vs polysemantic](images/mono-poly.png)

Most neurons are polysemantic: they respond to several unrelated things.

This follows from superposition. If many features share a space, each neuron's coordinate picks up pieces of several of them, so the neuron fires for all of them.

![A small example](images/toy.png)

Picture six features stored in just three neurons.

Spreading six directions evenly in 3D means none lines up with an axis, and each axis overlaps several of them. Reading one neuron then mixes several features, which is polysemanticity in miniature.

![Why it matters](images/why-matters.png)

Polysemanticity is why neuron-by-neuron analysis often fails.

Labelling a neuron by its top examples misses its other jobs, and ablating it damages several features at once. The fix is to find the feature directions directly, which is what sparse autoencoders do.

---

## Summary

- Most neurons are polysemantic.
- It follows from superposition.
- Neuron labels and single-neuron ablations mislead.
- Find feature directions instead.

---

**Previous:** [Part 11: Superposition](../11-superposition/README.md) · **Next:** [Part 13: Sparse Autoencoders](../13-sparse-autoencoders/README.md) · [All parts](../README.md)
