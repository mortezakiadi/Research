# TransformerLens Deep Dive

A library that names every activation in a transformer so you can read and edit it.

![Cover](images/cover.png)

*Track 6: Mechanistic Interpretability · Part 3 of 24 · [All parts](../README.md)*

---

## The big idea

TransformerLens exposes named hook points for the residual stream, Q, K, V, attention patterns, head and MLP outputs. One cached run gives all of them. GPT-2 small is the usual starting model.

---

## A library built for this

![Hook points everywhere](images/hooked.png)

TransformerLens wraps models like GPT-2 so every internal activation has a name you can read or edit.

GPT-2 small has 12 layers, each with about a dozen hook points: the residual stream before and after each block, queries, keys, values, attention patterns, head outputs and MLP outputs.

![Reading the cache](images/cache.png)

A single cached run gives you every activation you need.

You can look up the residual stream after any layer, any head's attention pattern, or any MLP's output by name and layer number.

![GPT-2 small at a glance](images/gpt2.png)

Most of the examples in this track use GPT-2 small.

It's small enough to study on a laptop and large enough to show real circuits like induction heads and IOI. [Part 21](../21-scaling-interpretability-gpt-2-to-gpt-4/README.md) asks how far its lessons carry to larger models.

---

## Summary

- Every activation gets a named hook point.
- One cached run returns all activations.
- GPT-2 small: 12 layers, width 768, 12 heads, MLP 3,072.
- Small enough to study, rich enough to have circuits.

---

**Previous:** [Part 2: Hooks and Activation Access](../02-hooks-and-activation-access/README.md) · **Next:** [Part 4: Linear Probes: The Simplest Tool](../04-linear-probes-the-simplest-tool/README.md) · [All parts](../README.md)
