# DPO Derivation: The Closed-Form Solution

How DPO turns RLHF's objective into a simple loss on preference pairs, with no reward model or RL.

![Cover](images/cover.png)

*Track 4: Post-Training and Alignment · Part 15 of 24 · [All parts](../README.md)*

---

## The big idea

The best policy for RLHF's KL-regularized objective has a closed form. Rearranging it and plugging into Bradley-Terry cancels the hard term, leaving a classification loss on preference pairs: DPO.

---

## Skipping the reward model

![The optimal policy has a formula](images/closed-form.png)

DPO starts from the same objective as RLHF and notices that its best policy has a closed form.

That formula can be turned around to express the reward in terms of the policy. Substituting it into the Bradley-Terry preference model, the awkward normalizing term cancels because both responses share the same prompt. What's left is a loss on the policy alone.

![The DPO loss](images/dpo-loss.png)

The DPO loss is a simple classification loss on preference pairs.

It raises how much more likely the policy makes the preferred answer, compared with the reference model, and lowers the same for the rejected answer. No reward model, no sampling and no RL loop are needed. β plays the same role as in RLHF; 0.1-0.5 is common.

![Fewer models](images/dpo-vs-rlhf-models.png)

DPO needs two models instead of four, and ordinary supervised training instead of RL.

That roughly halves the memory and removes the hardest parts of RLHF to get right. [Part 16](../16-dpo-vs-rlhf-tradeoffs-in-practice/README.md) looks at what that simplicity costs.

---

## Summary

- The KL-regularized objective has a closed-form best policy.
- That makes the reward a log-ratio of policy to reference.
- Plugged into Bradley-Terry, it gives the DPO loss.
- DPO needs 2 models, RLHF with PPO needs 4.

---

**Previous:** [Part 14: Practical RLHF](../14-practical-rlhf/README.md) · **Next:** [Part 16: DPO vs RLHF: Trade-offs in Practice](../16-dpo-vs-rlhf-tradeoffs-in-practice/README.md) · [All parts](../README.md)
