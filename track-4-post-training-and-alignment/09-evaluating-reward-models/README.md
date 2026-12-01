# Evaluating Reward Models

Why held-out accuracy isn't enough, and the tests a reward model must pass before RL.

![Cover](images/cover.png)

*Track 4: Post-Training and Alignment · Part 9 of 24 · [All parts](../README.md)*

---

## The big idea

Overall agreement can hide blind spots, overconfidence and shortcuts like length. Check calibration, accuracy by difficulty, length and edit robustness, and scores on the policy's own samples.

---

## Is it ready?

![Accuracy isn't enough](images/beyond-accuracy.png)

A reward model with 80% held-out agreement can still fail badly during RL.

If most test pairs are easy, overall accuracy hides near-random performance on hard ones. If it's overconfident, RL will chase its mistakes. And if it learned a shortcut like length, the policy will find and exploit it.

![Calibration](images/calibration.png)

A calibrated reward model is right 70% of the time when it says 70%.

Group predictions by confidence and compare with how often they're actually right. Points below the diagonal mean overconfidence. Calibration matters because RL treats confident rewards as more trustworthy.

![Stress tests](images/stress-tests.png)

Before RL, stress-test the reward model the way the policy will.

Report accuracy by difficulty and topic. Check that padding a response doesn't raise its reward. Make small edits that shouldn't change the score. And score samples from the policy itself, because RL moves the outputs away from the data the reward model saw.

---

## Summary

- 80% agreement can hide near-chance accuracy on hard pairs.
- Check calibration: 70% confident should mean 70% right.
- Test for length bias and brittle shortcuts.
- Score the policy's own samples, not just the training data.

---

**Previous:** [Part 8: Reward Model Training Dynamics](../08-reward-model-training-dynamics/README.md) · **Next:** [Part 10: Policy Gradient Fundamentals](../10-policy-gradient-fundamentals/README.md) · [All parts](../README.md)
