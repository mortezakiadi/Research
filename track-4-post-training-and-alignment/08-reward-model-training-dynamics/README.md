# Reward Model Training Dynamics

What reward values mean, where labels come from, and why reward models overfit fast.

![Cover](images/cover.png)

*Track 4: Post-Training and Alignment · Part 8 of 24 · [All parts](../README.md)*

---

## The big idea

Rewards only mean something relative to each other. Labels can come from experts, crowds or AI judges at very different costs. Reward models overfit quickly, so train about one epoch and split by prompt.

---

## Training dynamics

![What a reward value means](images/reward-meaning.png)

A single reward number has no meaning on its own. Only comparisons do.

With rewards of 0.7 and 0.2, the model predicts A wins about 62% of the time. Shift both by any amount and nothing changes. That's why rewards are often normalized before RL.

![Where preferences come from](images/label-sources.png)

Preference labels come from experts, crowd workers or AI judges, at very different costs.

A common pattern is a small, high-quality human set as the gold standard and a larger AI-labelled set for scale. Measure how often your labellers agree with each other; that agreement is roughly the ceiling on reward model accuracy.

![Reward models overfit fast](images/overfit.png)

Reward models overfit quickly, so they're usually trained for about one epoch.

Split train and validation by prompt, not by pair, or the validation score will be inflated. Look for contradictory label cycles and remove them.

---

## Summary

- Only reward differences have meaning.
- Mix a small human gold set with larger AI-labelled data.
- Labeller agreement caps reward model accuracy.
- Train about one epoch and split by prompt.

---

**Previous:** [Part 7: Reward Model Architecture](../07-reward-model-architecture/README.md) · **Next:** [Part 9: Evaluating Reward Models](../09-evaluating-reward-models/README.md) · [All parts](../README.md)
