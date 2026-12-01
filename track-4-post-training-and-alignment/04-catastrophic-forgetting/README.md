# Catastrophic Forgetting

Why fine-tuning erases skills it doesn't cover, and how to keep them.

![Cover](images/cover.png)

*Track 4: Post-Training and Alignment · Part 4 of 24 · [All parts](../README.md)*

---

## The big idea

Fine-tuning can overwrite the features that old skills depend on. Lower learning rates, replaying general data, EWC and LoRA all reduce the damage. Measure general skills before and after every fine-tune.

---

## Losing old skills

![Why models forget](images/why-forget.png)

Fine-tuning on a new task can damage skills the data doesn't cover. This is called catastrophic forgetting.

The updates that help the new task can push against what the old tasks need, and the features both rely on get repurposed. A rough rule: a skill that's missing from the SFT data can drop by several percent or more.

![Ways to forget less](images/mitigations.png)

Several methods reduce forgetting, and they can be combined.

The simplest is a lower learning rate and stopping early. Replay mixes some general data back into fine-tuning. Elastic weight consolidation (EWC) penalizes moves in weights that mattered for old tasks. LoRA leaves the original weights untouched and trains a small add-on instead, which tends to forget much less.

![Measure before and after](images/measure.png)

You can only manage forgetting if you measure it.

Keep a fixed set of general evaluations and run it before and after every fine-tune. Any drop beyond a few percent on a skill you care about calls for replay, a lower learning rate or LoRA.

---

## Summary

- Fine-tuning can erase skills missing from the new data.
- Lower LR and early stopping are the simplest fix.
- Replay and EWC protect old skills.
- LoRA freezes the base and forgets much less.

---

**Previous:** [Part 3: SFT Fundamentals](../03-sft-fundamentals/README.md) · **Next:** [Part 5: Data Quality for SFT](../05-data-quality-for-sft/README.md) · [All parts](../README.md)
