# Data Quality for SFT

Why a thousand excellent examples can beat a hundred thousand mediocre ones.

![Cover](images/cover.png)

*Track 4: Post-Training and Alignment · Part 5 of 24 · [All parts](../README.md)*

---

## The big idea

SFT mostly teaches format and style, so a small set of consistent, excellent examples goes a long way. Contradictory examples hurt more than their share. Filter hard, including synthetic data, but not so hard the set becomes narrow.

---

## Quality beats quantity

![LIMA](images/lima.png)

The LIMA paper showed that a small set of excellent examples can go a long way in SFT.

It fine-tuned a large base model on just 1,000 curated examples. The idea behind it: the model already knows most things from pretraining, and SFT mostly teaches the format and style of a good answer.

![Contradictions cost more than their share](images/one-bad-apple.png)

In SFT data, inconsistency hurts more than its size suggests.

Each example is a small share of the signal, but examples that contradict the rest teach the model that the rule is optional. That's why curated, consistent data matters so much in small datasets.

![Filtering SFT data](images/filters.png)

Filtering is how you get from raw data to a LIMA-style set, but it can go too far.

Throwing away almost everything can leave a set so narrow that the model overfits. Synthetic data from a strong model is cheap, but it needs filtering as hard as any other source, and it can't teach more than the model that wrote it knows.

---

## Summary

- LIMA: 1,000 curated examples made a strong assistant.
- SFT mostly teaches format and style.
- Contradictory examples teach the model that rules are optional.
- Filter hard, but keep enough variety.

---

**Previous:** [Part 4: Catastrophic Forgetting](../04-catastrophic-forgetting/README.md) · **Next:** [Part 6: Efficient Fine-Tuning: LoRA and Beyond](../06-efficient-fine-tuning-lora-and-beyond/README.md) · [All parts](../README.md)
