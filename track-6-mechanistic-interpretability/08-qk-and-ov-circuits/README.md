# QK and OV Circuits

Splitting each attention head into where it looks (QK) and what it writes (OV).

![Cover](images/cover.png)

*Track 6: Mechanistic Interpretability · Part 8 of 24 · [All parts](../README.md)*

---

## The big idea

Each head has a QK circuit that decides where to attend and an OV circuit that decides what to write. Both are low-rank, at most the head width, which makes them possible to analyse directly.

---

## Two circuits per head

![QK and OV](images/qk-ov.png)

Each attention head does two separate jobs, and each can be studied on its own.

The QK circuit, built from the query and key weights, scores how much each position should attend to each other. The OV circuit, built from the value and output weights, decides what gets written into the residual stream from the attended positions.

![They're low-rank](images/low-rank.png)

These combined matrices look big but are low-rank.

In GPT-2 small, W_QK is 768 × 768, about 590,000 entries, but because it's the product of two 768 × 64 matrices, its rank is at most 64. That structure is what makes it possible to analyse them, for example by looking at their top singular directions.

![Reading the circuits](images/examples.png)

Reading QK and OV separately reveals what kind of head you're looking at.

A copying head's OV circuit maps tokens to themselves, so it raises the probability of tokens it attends to. A previous-token head's QK circuit depends on position, not content. Induction heads combine both with help from an earlier head, as [Part 17](../17-induction-heads/README.md) shows.

---

## Summary

- QK = where to look. OV = what to write.
- W_QK in GPT-2 small: 768 × 768 but rank ≤ 64.
- Copying heads map tokens to themselves.
- Induction needs a QK match built with an earlier head.

---

**Previous:** [Part 7: Attention Patterns](../07-attention-patterns/README.md) · **Next:** [Part 9: Attention as Information Movement](../09-attention-as-information-movement/README.md) · [All parts](../README.md)
