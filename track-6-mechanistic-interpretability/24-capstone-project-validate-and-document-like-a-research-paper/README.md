# Capstone Project: Validate and Document Like a Research Paper

Test the circuit thoroughly and write it up with claims, evidence, limits and code.

![Cover](images/cover.png)

*Track 6: Mechanistic Interpretability · Part 24 of 24 · [All parts](../README.md)*

---

## The big idea

Order your evidence from suggestive to predictive, run faithfulness, minimality, completeness, baseline and generalization checks, and write up precise claims with their evidence, limits and everything needed to reproduce them.

---

## Validate and write up

![Levels of evidence](images/hierarchy.png)

Different methods give different strength of evidence. A write-up should say which it has.

Plots and probes suggest. Ablation shows a part is necessary. Patching shows it carries the deciding information, and path patching shows the route. An explanation that correctly predicts new and adversarial cases is the strongest evidence.

![A validation protocol](images/protocol.png)

Run the checks from [Part 19](../19-circuit-validation/README.md), plus baselines and generalization.

Compare against random sets of components of the same size, and against different ablation methods, so you know the circuit's effect isn't an artefact. Test new prompts and phrasings to see how far it generalizes.

![Write it like a paper](images/writeup.png)

Document the work like a research paper.

State each claim precisely, attach the evidence and its strength, be clear about what's unexplained and where the circuit fails, and share everything needed to reproduce it. That last part is what lets others build on it.

---

## Summary

- Evidence ranges from suggestive plots to correct predictions.
- Check faithfulness, minimality and completeness.
- Compare with random baselines and other ablations.
- Write precise claims, evidence, limits and reproduction details.

---

**Previous:** [Part 23: Capstone Project: End-to-End Circuit Discovery](../23-capstone-project-end-to-end-circuit-discovery/README.md) · [All parts](../README.md)
