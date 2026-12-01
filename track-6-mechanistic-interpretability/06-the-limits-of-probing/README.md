# The Limits of Probing

Why a successful probe shows information is present, not that the model uses it.

![Cover](images/cover.png)

*Track 6: Mechanistic Interpretability · Part 6 of 24 · [All parts](../README.md)*

---

## The big idea

Probes show correlation, not use. Powerful probes can learn the task themselves. To show the model relies on information, intervene with ablation and patching.

---

## What probes can't show

![Readable is not used](images/correlation.png)

A probe shows information is present, not that the model uses it.

Some information is carried along without affecting the output. To show the model relies on it, you have to intervene: change that information and see whether the output changes. That's what patching and ablation do, from [Part 14](../14-activation-patching/README.md) on.

![Probe power](images/power.png)

The more powerful the probe, the less its success says about the model.

In 768 or more dimensions, a flexible probe can separate almost any labels. Linear probes make the strongest, most interpretable claims.

![From probes to interventions](images/next.png)

Interpretability moves from probing to intervening.

Each step down the line gives stronger evidence: ablation shows a component matters, patching shows what information it carries, and path patching shows which route it takes.

---

## Summary

- A probe shows information is present.
- It doesn't show the model uses it.
- More powerful probes prove less.
- Intervene to show cause: ablate, patch, path-patch.

---

**Previous:** [Part 5: Probing Methodology](../05-probing-methodology/README.md) · **Next:** [Part 7: Attention Patterns](../07-attention-patterns/README.md) · [All parts](../README.md)
