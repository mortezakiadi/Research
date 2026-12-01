# DPO vs RLHF: Trade-offs in Practice

When DPO's simplicity wins and when RLHF's online learning is worth its cost.

![Cover](images/cover.png)

*Track 4: Post-Training and Alignment · Part 16 of 24 · [All parts](../README.md)*

---

## The big idea

DPO needs two models and ordinary supervised training. RLHF needs four models and RL, but learns from fresh samples. Start with DPO; move to RLHF or iterated DPO if quality stalls.

---

## Choosing

![DPO vs RLHF](images/compare.png)

DPO is simpler and cheaper. RLHF is more flexible and, when tuned well, often slightly better.

RLHF samples fresh responses from the current policy and scores them, so it can keep improving on its own outputs. DPO learns from a fixed set of pairs, which makes it stable and simple but limits it to what that data covers. Many reports put tuned RLHF a few points ahead.

![A decision guide](images/decide.png)

The choice depends mostly on compute, team experience and whether you need online learning.

A common path is to start with DPO, then move to RLHF or repeated rounds of DPO on fresh samples if quality stalls.

---

## Summary

- DPO: 2 models, supervised, stable.
- RLHF: 4 models, RL, learns from fresh samples.
- Tuned RLHF is often a little ahead.
- Start with DPO; escalate if quality stalls.

---

**Previous:** [Part 15: DPO Derivation: The Closed-Form Solution](../15-dpo-derivation-the-closed-form-solution/README.md) · **Next:** [Part 17: The Preference Optimization Zoo](../17-the-preference-optimization-zoo/README.md) · [All parts](../README.md)
