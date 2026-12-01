# Hoffmann / Chinchilla: The Revision

Why the compute-optimal model is smaller and trained much longer: about 20 tokens per parameter.

![Cover](images/cover.png)

*Track 3: Scaling Laws and Compute · Part 5 of 23 · [All parts](../README.md)*

---

## The big idea

Chinchilla found that parameters and tokens should grow together, each as √C, which gives about 20 tokens per parameter. A 70B model on 1.4T tokens beat the 280B Gopher at the same compute.

---

## Chinchilla 2022

![The 50/50 split](images/chinchilla-split.png)

Hoffmann et al. (2022) found that parameters and tokens should grow at the same rate.

Ten times the compute should go into about 3.2× the parameters and 3.2× the tokens. That works out to roughly 20 tokens per parameter.

![IsoFLOP curves](images/isoflop.png)

Their main method fixed a compute budget, trained many model sizes at that budget, and found the size with the lowest loss.

For each budget, a small model sees many tokens and a big model sees few, because 6ND is fixed. Loss is lowest somewhere in between. Repeating this at several budgets traces where the minimum moves as compute grows. Two other methods in the paper gave consistent answers.

![GPT-3 vs Chinchilla](images/gpt3-vs-chinchilla.png)

Chinchilla tested the claim directly against Gopher, DeepMind's earlier model.

Chinchilla used about the same compute as the 280B Gopher but was 4× smaller and trained on about 4.7× more tokens. It beat Gopher on most benchmarks. Models of that era had been heavily undertrained.

---

## Summary

- Chinchilla: N ∝ C^0.5 and D ∝ C^0.5.
- That's about 20 tokens per parameter.
- IsoFLOP curves find the best size at each fixed budget.
- Chinchilla (70B) beat Gopher (280B) at the same compute.

---

**Previous:** [Part 4: Kaplan et al.: The Original Scaling Laws](../04-kaplan-et-al-the-original-scaling-laws/README.md) · **Next:** [Part 6: Kaplan vs Hoffmann: The Full Comparison](../06-kaplan-vs-hoffmann-the-full-comparison/README.md) · [All parts](../README.md)
