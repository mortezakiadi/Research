# Ablations and Knockouts

Removing components to test their role, and why the way you remove them matters.

![Cover](images/cover.png)

*Track 6: Mechanistic Interpretability · Part 16 of 24 · [All parts](../README.md)*

---

## The big idea

Zero ablation can push the model off its normal range and exaggerate effects. Mean or resample ablation is safer. Backup components can take over, so single ablations may understate importance.

---

## Removing components

![Zero vs mean ablation](images/zero-mean.png)

Ablation removes a component's contribution, and how you remove it matters.

Setting an output to zero can push the model into states it never sees, so large effects may reflect that, not the component's role. Replacing it with its average over many inputs removes what's specific to this input while keeping activations realistic. Resampling from another input is another option.

![Reading the effect](images/effect-size.png)

A rough guide to ablation effects.

A small effect means the component plays little role or is backed up by others. A large effect suggests it's important for this behaviour, though zero-ablation results should be checked with mean ablation.

![Backup components](images/backups.png)

Models can partly repair themselves when a component is removed.

In the IOI circuit, removing the main name-moving heads caused backup heads to take over some of the work. That's why ablating one component at a time can understate its importance.

---

## Summary

- Zero ablation can be off-distribution.
- Mean or resample ablation is safer.
- Small effects can mean redundancy.
- Backup heads can partly repair removed functions.

---

**Previous:** [Part 15: Path Patching](../15-path-patching/README.md) · **Next:** [Part 17: Induction Heads](../17-induction-heads/README.md) · [All parts](../README.md)
