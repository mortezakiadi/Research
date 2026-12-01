# Advantage Estimation: GAE

How advantages measure 'better than expected', and how GAE trades bias against noise.

![Cover](images/cover.png)

*Track 4: Post-Training and Alignment · Part 12 of 24 · [All parts](../README.md)*

---

## The big idea

The advantage is the return minus what was expected. One-step estimates are biased; full returns are noisy. GAE blends them with λ, and in RLHF it spreads the end-of-response reward back over every token.

---

## Advantage estimates

![Why advantages](images/why-advantage.png)

The advantage measures how much better an action did than expected.

It's the return minus a value estimate V(s), the predicted return from that state. Using it instead of raw reward removes the part of the reward that would have come anyway.

![TD vs Monte Carlo](images/bias-variance.png)

One-step estimates rely on the value function and are biased. Full-return estimates are unbiased but noisy.

Generalized advantage estimation (GAE) blends them. It sums the one-step errors δ = r + γV(s′) − V(s) into the future, each weighted by (γλ)^l. λ = 0 gives the one-step estimate, λ = 1 the full return. Values around 0.95 are common.

![Advantages in RLHF](images/rlhf-gae.png)

In RLHF, each generated token is an action and the reward mostly arrives at the end.

The reward model scores the finished response, and a KL penalty is applied at each token (see [Part 13](../13-kl-penalty-and-reference-models/README.md)). A value head predicts the expected final reward from each prefix, and GAE spreads credit back over the tokens.

---

## Summary

- Advantage = return − expected return.
- λ = 0: low noise, high bias. λ = 1: unbiased, noisy.
- GAE weights one-step errors by (γλ)^l; λ ≈ 0.95 is common.
- In RLHF the reward arrives at the end and GAE spreads it back.

---

**Previous:** [Part 11: PPO Derivation: Trust Regions Made Simple](../11-ppo-derivation-trust-regions-made-simple/README.md) · **Next:** [Part 13: KL Penalty and Reference Models](../13-kl-penalty-and-reference-models/README.md) · [All parts](../README.md)
