# Policy Gradient Fundamentals

How models learn from rewards on sampled text, and why baselines and step limits are needed.

![Cover](images/cover.png)

*Track 4: Post-Training and Alignment · Part 10 of 24 · [All parts](../README.md)*

---

## The big idea

Sampling isn't differentiable, so policy gradients raise the log-probability of samples in proportion to their reward. Subtracting a baseline cuts the noise. Limiting step size keeps one bad update from wrecking the policy.

---

## Learning from rewards

![Why you can't just backprop](images/problem.png)

Rewards come from sampled text, and sampling isn't differentiable. The log-derivative trick gets around that.

Instead of differentiating through sampling, it nudges up the log-probability of each sampled response by an amount proportional to its reward. Averaged over many samples, that points in the direction that raises expected reward. This is REINFORCE, the basis of PPO and other RL methods.

![The variance problem](images/variance.png)

Plain REINFORCE gives very noisy gradients.

Subtracting a baseline, such as the average reward in the batch or a learned value estimate, doesn't change the expected gradient but cuts the noise a lot. The reward minus the baseline is called the advantage.

![Big steps break things](images/no-trust-region.png)

Even with a baseline, a single large update can ruin a language model policy.

Because the next batch is sampled from the updated policy, a bad step feeds itself. That's why practical methods limit how far each update can move the policy. [Part 11](../11-ppo-derivation-trust-regions-made-simple/README.md) shows PPO's version.

---

## Summary

- ∇ E[R] = E[R × ∇ log π(y)].
- Subtract a baseline to get the advantage and cut noise.
- Policy gradients need large batches.
- Limit step size, or one bad update can spiral.

---

**Previous:** [Part 9: Evaluating Reward Models](../09-evaluating-reward-models/README.md) · **Next:** [Part 11: PPO Derivation: Trust Regions Made Simple](../11-ppo-derivation-trust-regions-made-simple/README.md) · [All parts](../README.md)
