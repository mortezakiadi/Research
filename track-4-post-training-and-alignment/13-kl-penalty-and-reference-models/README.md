# KL Penalty and Reference Models

Why RLHF penalizes drift from the SFT model, and how to set that penalty.

![Cover](images/cover.png)

*Track 4: Post-Training and Alignment · Part 13 of 24 · [All parts](../README.md)*

---

## The big idea

RLHF maximizes reward minus β times the KL divergence from a frozen reference model. Without it, the policy games the reward model. β must match the reward's scale, and adaptive control can keep KL near a target.

---

## Staying close to the start

![The KL-regularized objective](images/objective.png)

RLHF doesn't just maximize reward. It subtracts a penalty for moving away from the original SFT model.

The penalty is β times the KL divergence between the policy and a frozen reference copy. Without it, the policy finds outputs the reward model overrates, such as long repetitive text, and drifts into nonsense. KL is summed over tokens, so longer responses carry more of it.

![Choosing β](images/beta.png)

β sets the balance between chasing reward and staying close to the reference.

Too small and the policy exploits the reward model. Too large and it hardly learns. The right value depends on the reward model's scale: if rewards span only 0-0.1, a penalty tuned for rewards spanning ±5 will swamp them.

![Adaptive KL](images/adaptive.png)

Instead of fixing β, many setups pick a target KL and adjust β to stay near it.

If the measured KL rises above the target, β goes up. If it falls below, β comes down. That keeps the drift steady even as the reward model's scores change over training.

---

## Summary

- RLHF maximizes reward − β × KL(policy ‖ reference).
- Small β → reward hacking. Large β → no learning.
- Match β to the reward model's scale.
- Adaptive control adjusts β to hit a target KL.

---

**Previous:** [Part 12: Advantage Estimation: GAE](../12-advantage-estimation-gae/README.md) · **Next:** [Part 14: Practical RLHF](../14-practical-rlhf/README.md) · [All parts](../README.md)
