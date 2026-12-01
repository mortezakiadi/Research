# Probing Methodology

Baselines and control tasks: how to tell whether a probe result means anything.

![Cover](images/cover.png)

*Track 6: Mechanistic Interpretability · Part 5 of 24 · [All parts](../README.md)*

---

## The big idea

A probe's accuracy matters only above baselines: majority class, word identity and an untrained model. Control tasks with random labels check that the probe isn't just memorizing.

---

## Is 90% impressive?

![Compare against baselines](images/baselines.png)

A probe's accuracy only means something next to the right baselines.

If 40% of tokens are nouns, always guessing 'noun' scores 40%. A lookup table that just memorizes each word's usual tag may score much higher. The probe's real contribution is the gap above those baselines, not the raw number.

![Control tasks](images/control.png)

A control task checks whether the probe is too powerful.

Assign each word a random but fixed label and train the same probe. If it does almost as well on nonsense, the probe is memorizing rather than reading the model. Good probes have high accuracy on the real task and low accuracy on the control. The gap is called selectivity.

![A probing checklist](images/checklist.png)

Run these checks before writing 'the model encodes X'.

Also try the same probe on an untrained model with the same architecture. If random activations work nearly as well, the property comes from the input, not from anything the model learned.

---

## Summary

- Report the gap over baselines, not raw accuracy.
- Word identity alone can explain a lot.
- Control tasks with random labels test the probe.
- Try an untrained model as another baseline.

---

**Previous:** [Part 4: Linear Probes: The Simplest Tool](../04-linear-probes-the-simplest-tool/README.md) · **Next:** [Part 6: The Limits of Probing](../06-the-limits-of-probing/README.md) · [All parts](../README.md)
