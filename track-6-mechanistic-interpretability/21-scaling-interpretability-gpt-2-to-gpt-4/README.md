# Scaling Interpretability: GPT-2 to GPT-4

How far findings from small models carry to large ones, and how researchers study large models.

![Cover](images/cover.png)

*Track 6: Mechanistic Interpretability · Part 21 of 24 · [All parts](../README.md)*

---

## The big idea

Most circuit research is on models around a billion parameters or smaller, far below deployed models. Induction heads and superposition carry over; specific circuits are less certain. Large-model work relies on SAEs and automation.

---

## From small to large

![Studied vs deployed](images/gap.png)

Most of what we know about circuits comes from models of about a billion parameters or less.

Deployed frontier models are hundreds of times larger. Some findings, like induction heads, appear across sizes. Others may change or disappear with scale, and new behaviours may only exist in large models.

![What seems to transfer](images/what-transfers.png)

Some general findings carry over; specific circuits are less certain.

Induction heads and superposition appear across sizes, and SAEs have found interpretable features in large production models. Detailed circuits for specific tasks haven't been mapped as fully in large models.

![Studying large models](images/strategy.png)

Work on large models leans on automation and features rather than hand analysis.

Sparse autoencoders, fast approximations to patching, and checks of whether the same structures appear in different models are the main tools.

---

## Summary

- Most circuit work is on ≤ ~1B-parameter models.
- Induction heads and superposition appear across sizes.
- Specific circuits may not transfer directly.
- Large-model work uses SAEs and automated methods.

---

**Previous:** [Part 20: What Interpretability Can't Tell You](../20-what-interpretability-cant-tell-you/README.md) · **Next:** [Part 22: Research Frontiers in Mechanistic Interpretability](../22-research-frontiers-in-mechanistic-interpretability/README.md) · [All parts](../README.md)
