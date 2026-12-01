# Superposition

How models store more features than they have dimensions, using nearly perpendicular directions.

![Cover](images/cover.png)

*Track 6: Mechanistic Interpretability · Part 11 of 24 · [All parts](../README.md)*

---

## The big idea

Models represent more features than dimensions by packing them as nearly perpendicular directions. In 768 dimensions random directions overlap only about 0.036. It works because features are sparse, so collisions are rare.

---

## More features than dimensions

![Too many features](images/problem.png)

Models need to represent far more features than they have dimensions. Superposition is how they do it.

Instead of giving each feature its own axis, the model packs many features into the same space as directions that are nearly, but not exactly, perpendicular. Each feature interferes a little with others.

![High dimensions have room](images/orthogonal.png)

In high dimensions, random directions are almost perpendicular.

Two random directions in d dimensions typically have a cosine of about 1 ÷ √d. In 3D that's large, about 0.58. In 768 dimensions it's about 0.036. So a model can fit far more than 768 nearly independent directions, with small overlaps.

![Sparsity makes it work](images/sparsity.png)

Superposition works because most features are rarely active.

If any input only uses a handful of features, two overlapping ones are seldom active at the same time, so the interference rarely matters. Toy models show models switch to superposition as features get sparser.

---

## Summary

- Models need more features than dimensions.
- They store features as nearly perpendicular directions.
- Random directions overlap about 1 ÷ √d: 0.036 at d = 768.
- Sparse features make the interference tolerable.

---

**Previous:** [Part 10: Neurons and Features](../10-neurons-and-features/README.md) · **Next:** [Part 12: Polysemanticity](../12-polysemanticity/README.md) · [All parts](../README.md)
