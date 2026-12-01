# Activation Patching

Swapping in a component's clean activation to see whether it carries the deciding information.

![Cover](images/cover.png)

*Track 6: Mechanistic Interpretability · Part 14 of 24 · [All parts](../README.md)*

---

## The big idea

Run clean and minimally corrupted inputs, then patch one component's clean activation into the corrupted run and measure how much of the right answer returns. Watch for interactions, redundancy and over-strong corruptions.

---

## Swap and see

![Clean, corrupted, patched](images/setup.png)

Activation patching asks: if I give one component the activation it had on a clean input, does the right answer come back?

Run a clean input that produces the behaviour and a corrupted input that changes it as little as possible. Then rerun the corrupted input, but replace one component's activation with its clean value. If the clean answer largely returns, that component carries the deciding information.

![Measuring recovery](images/metric.png)

Patching effects are usually reported as the share of the clean behaviour recovered.

Using the difference between the correct and incorrect answer's logits, recovery is (patched − corrupted) ÷ (clean − corrupted). 0% means the component doesn't matter for this change; 100% means patching it alone restores the behaviour.

![Traps](images/traps.png)

Single-component patching can miss or exaggerate effects.

If two components only matter together, patching each alone shows little. If backups take over, every component looks unimportant on its own. And a corruption that changes too much makes many components look important. Choose minimal corruptions and test combinations.

---

## Summary

- Patch clean activations into a corrupted run.
- Recovery = (patched − corrupted) ÷ (clean − corrupted).
- Use minimal corruptions.
- Single patches miss interactions and redundancy.

---

**Previous:** [Part 13: Sparse Autoencoders](../13-sparse-autoencoders/README.md) · **Next:** [Part 15: Path Patching](../15-path-patching/README.md) · [All parts](../README.md)
