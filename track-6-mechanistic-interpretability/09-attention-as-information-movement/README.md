# Attention as Information Movement

The residual stream as a shared channel, and how its additivity makes models decomposable.

![Cover](images/cover.png)

*Track 6: Mechanistic Interpretability · Part 9 of 24 · [All parts](../README.md)*

---

## The big idea

Every block reads the residual stream and adds its output back. That additivity lets you measure each component's direct contribution to the answer, and lets later components build on earlier ones.

---

## The residual stream

![Read, compute, write](images/stream.png)

The residual stream is a shared channel that every component reads from and writes to.

Attention reads the stream, computes, and adds its output back. The MLP does the same. Nothing is overwritten; each block's output is added. The final stream is the sum of the embedding and every component's contribution.

![Why additivity helps](images/additive.png)

Because everything is added, the output can be split into contributions.

You can project each component's output onto the direction of the correct answer's logit, called direct logit attribution, to see who pushed toward it. And later heads can read what earlier heads wrote, which is how heads compose into circuits.

![Attention moves information](images/movement.png)

A handy way to think about it: attention moves information across positions, MLPs process it in place.

That's a simplification, but it gives a good first guess about where to look: if information has to travel from one token to another, look at heads; if it's transformed or recalled, look at MLPs.

---

## Summary

- Each component reads the stream and adds its output.
- The output is a sum, so contributions can be separated.
- Direct logit attribution measures who pushed the answer.
- Attention moves information; MLPs transform it.

---

**Previous:** [Part 8: QK and OV Circuits](../08-qk-and-ov-circuits/README.md) · **Next:** [Part 10: Neurons and Features](../10-neurons-and-features/README.md) · [All parts](../README.md)
