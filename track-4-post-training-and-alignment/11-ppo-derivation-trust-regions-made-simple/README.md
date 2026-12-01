# PPO Derivation: Trust Regions Made Simple

How PPO reuses samples safely by clipping how far each update can move the policy.

![Cover](images/cover.png)

*Track 4: Post-Training and Alignment · Part 11 of 24 · [All parts](../README.md)*

---

## The big idea

PPO weights old samples by the ratio of new to old probabilities, and clips that ratio to [1 − ε, 1 + ε]. That removes any reward for moving too far in one update. Value and entropy terms complete the loss.

---

## Small, safe steps

![Reusing samples with a ratio](images/ratio.png)

PPO reuses each batch of samples for a few updates by weighting them with a probability ratio.

The ratio compares how likely the new policy is to produce a token with how likely the old one was. Near 1, the old samples still represent the new policy well. Far from 1, the estimate becomes unreliable.

![The clipped objective](images/clip.png)

PPO caps how much credit an update can get for moving the ratio away from 1.

When the advantage is positive, the objective stops rising once r passes 1 + ε, so there's no reward for pushing further. When it's negative, it stops improving once r falls below 1 − ε. With ε = 0.2, each update has little incentive to move any token's probability by more than about 20%. It's a simple stand-in for TRPO's explicit trust region.

![The full PPO loss](images/ppo-loss.png)

PPO's loss has three parts.

The clipped term improves the policy. A value-function loss trains the baseline used to compute advantages. A small entropy bonus discourages the policy from becoming too certain too fast. Removing the clip, or setting ε too large, usually makes training unstable.

---

## Summary

- r = π_new ÷ π_old lets PPO reuse a batch.
- Clipping at 1 ± ε removes reward for big moves.
- ε = 0.2 is a common default.
- Loss = clipped term − value loss + entropy bonus.

---

**Previous:** [Part 10: Policy Gradient Fundamentals](../10-policy-gradient-fundamentals/README.md) · **Next:** [Part 12: Advantage Estimation: GAE](../12-advantage-estimation-gae/README.md) · [All parts](../README.md)
