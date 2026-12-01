# Capstone Part 2: Evaluate and Iterate

Evaluate the capstone model with numbers and by reading, then improve it one change at a time.

![Cover](images/cover.png)

*Track 4: Post-Training and Alignment · Part 24 of 24 · [All parts](../README.md)*

---

## The big idea

Combine quantitative scores with read-and-rate analysis, group failures by type, then fix the biggest category with targeted data and compare against the last version.

---

## Evaluate and iterate

![Two layers of evaluation](images/two-layers.png)

Evaluate with numbers and by reading outputs. Each catches what the other misses.

Numbers say how much better the model is. Reading a sample of outputs, scored on a simple rubric such as correctness and code quality from 1 to 5, says why it fails.

![Categorize failures](images/categorize.png)

Group failures by type, so you fix the biggest category first.

If a quarter of failures are file-handling tasks, for example, that points to a gap in the SFT data that a few hundred targeted examples could fill.

![Iterate](images/iterate.png)

Improve in cycles, changing one thing at a time.

Find the biggest failure category, add or fix data aimed at it, retrain, and compare against the previous version on the same tests. That's the same loop as [Part 22](../22-iteration-and-deployment-the-alignment-feedback-loop/README.md), in miniature.

---

## Summary

- Measure with numbers and by reading outputs.
- Score a sample on a rubric and group the failures.
- Fix the biggest category with targeted data.
- Change one thing per cycle and compare to the last version.

---

**Previous:** [Part 23: Capstone Part 1: Full Pipeline, SFT to DPO](../23-capstone-part-1-full-pipeline-sft-to-dpo/README.md) · **Next:** [Level 5, Part 1: Why Inference Is Different from Training](../../track-5-inference-at-scale/01-why-inference-is-different-from-training/README.md) · [All parts](../README.md)
