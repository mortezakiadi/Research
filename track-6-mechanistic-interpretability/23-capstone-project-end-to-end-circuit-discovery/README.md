# Capstone Project: End-to-End Circuit Discovery

Use the whole toolkit to find a circuit for a simple behaviour in GPT-2 small.

![Cover](images/cover.png)

*Track 6: Mechanistic Interpretability · Part 23 of 24 · [All parts](../README.md)*

---

## The big idea

Pick a crisp behaviour like greater-than, build clean and corrupted prompts and a metric, then use logit attribution, activation patching and path patching to propose a circuit as testable claims.

---

## Find a circuit end to end

![Pick a task](images/task.png)

The capstone finds a circuit for a simple, measurable behaviour.

The greater-than task is a good choice: the model should prefer years after the start year. The metric is the probability mass on later years minus the mass on earlier ones.

![The workflow](images/phases.png)

The workflow uses every tool from the track in order.

Build clean and corrupted prompts and a metric. Use direct logit attribution to see which components write toward the answer. Activation-patch to find the important ones, path-patch to find how they connect, then write down the hypothesized circuit.

![Write testable hypotheses](images/hypotheses.png)

End with specific, testable claims, not just a list of important components.

Each claim names a component and what it does, and comes with a test that could prove it wrong. [Part 24](../24-capstone-project-validate-and-document-like-a-research-paper/README.md) runs those tests and writes it up.

---

## Summary

- Pick a crisp behaviour with a clear metric.
- Attribute → patch → path-patch → hypothesize.
- Compare with prior work where it exists.
- Write claims that could be proven wrong.

---

**Previous:** [Part 22: Research Frontiers in Mechanistic Interpretability](../22-research-frontiers-in-mechanistic-interpretability/README.md) · **Next:** [Part 24: Capstone Project: Validate and Document Like a Research Paper](../24-capstone-project-validate-and-document-like-a-research-paper/README.md) · [All parts](../README.md)
