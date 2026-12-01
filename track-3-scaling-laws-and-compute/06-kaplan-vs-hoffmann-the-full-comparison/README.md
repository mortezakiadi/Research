# Kaplan vs Hoffmann: The Full Comparison

Why the two scaling laws disagree, and when neither is the right guide.

![Cover](images/cover.png)

*Track 3: Scaling Laws and Compute · Part 6 of 23 · [All parts](../README.md)*

---

## The big idea

Kaplan says grow parameters faster. Hoffmann says grow both equally. The difference comes mostly from matched learning-rate schedules and larger models. Both answer only one question: lowest training loss per FLOP.

---

## Two laws, one reason

![Kaplan vs Hoffmann side by side](images/side-by-side.png)

The two papers disagree about how to split compute, mainly because of how their runs were set up.

Hoffmann et al. matched each run's learning-rate schedule to its length and trained larger models. That changed the measured trade-off between parameters and data. Most labs now plan with the Chinchilla numbers, then adjust.

![When neither applies](images/when-neither.png)

Both laws answer one narrow question: the lowest training loss for a fixed amount of training compute.

If serving costs dominate, if you can't get enough data, if your domain is different, or if you're far outside the fitted range, the right split differs. Fit your own law on your own data when the stakes are high.

---

## Summary

- Kaplan: N ∝ C^0.73. Hoffmann: N ∝ C^0.5.
- Matched schedules and bigger models explain most of the gap.
- Both optimize only training loss per FLOP.
- Serving cost, limited data or a new domain change the answer.

---

**Previous:** [Part 5: Hoffmann / Chinchilla: The Revision](../05-hoffmann-chinchilla-the-revision/README.md) · **Next:** [Part 7: FLOPs Estimation: The 6ND Rule](../07-flops-estimation-the-6nd-rule/README.md) · [All parts](../README.md)
