# Practical RLHF

The RLHF training loop, the settings that matter, and what to watch while it runs.

![Cover](images/cover.png)

*Track 4: Post-Training and Alignment · Part 14 of 24 · [All parts](../README.md)*

---

## The big idea

RLHF loops through sampling, scoring, computing advantages and PPO updates, with four models in memory. Learning rates are tiny, batches large. Watch reward, KL, length and an independent eval together.

---

## Running RLHF

![The RLHF loop](images/loop.png)

Each RLHF iteration samples responses, scores them, computes advantages and runs a few PPO updates.

That means four models: the policy being trained, the frozen reference, the reward model and the value model. Generating samples is often the slowest part, because it's decoding, not training.

![Typical settings](images/hyperparams.png)

RLHF uses even smaller learning rates than SFT.

Every update changes all the parameters and the next batch is sampled from the result, so mistakes compound. Hundreds of responses per iteration keep the gradient from being too noisy.

![What to watch](images/dashboard.png)

Watch reward, KL, response length and an independent evaluation together.

Rising reward with rising length and falling evaluation scores is the classic sign of reward hacking. Check samples by eye regularly; numbers alone can hide it.

---

## Summary

- Sample → score → advantages → PPO updates.
- Policy, reference, reward and value models are all needed.
- Policy LR around 1e-6 to 5e-6.
- Rising reward and length with falling evals means hacking.

---

**Previous:** [Part 13: KL Penalty and Reference Models](../13-kl-penalty-and-reference-models/README.md) · **Next:** [Part 15: DPO Derivation: The Closed-Form Solution](../15-dpo-derivation-the-closed-form-solution/README.md) · [All parts](../README.md)
