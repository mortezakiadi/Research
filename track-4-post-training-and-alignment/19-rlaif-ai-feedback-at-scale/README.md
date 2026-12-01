# RLAIF: AI Feedback at Scale

Using AI models to label preferences: why it's cheap, where it's good enough, and where it fails.

![Cover](images/cover.png)

*Track 4: Post-Training and Alignment · Part 19 of 24 · [All parts](../README.md)*

---

## The big idea

RLAIF replaces human preference labels with labels from a strong AI judge. It costs a small fraction as much and can come close to human quality, but judges have biases and blind spots. Hybrids keep humans on the hardest cases.

---

## AI labels at scale

![The RLAIF pipeline](images/pipeline.png)

RLAIF swaps human preference labels for labels from a strong AI model.

Everything else stays the same: train a reward model on the labels, then run RL. Studies have found AI labels can come close to human ones on many tasks, at a small fraction of the cost.

![Cost at scale](images/cost.png)

AI labels cost far less, which is the main reason labs use them.

At these illustrative prices, a million human labels costs about $1.5M and a million AI labels about $5K. A hybrid that uses AI for 80% and humans for the hardest 20% sits in between and keeps a human check where it matters.

![Where AI feedback fails](images/fails.png)

AI judges have their own biases and blind spots.

Measure how often the AI judge agrees with humans on a held-out set, aiming for agreement close to how often humans agree with each other. Keep humans on topics where the judge is weak.

---

## Summary

- RLAIF uses an AI judge instead of human labellers.
- It can be hundreds of times cheaper per label.
- Judges share biases and prefer long, confident answers.
- Validate against humans; keep humans on hard cases.

---

**Previous:** [Part 18: Constitutional AI: Anthropic's Approach](../18-constitutional-ai-anthropics-approach/README.md) · **Next:** [Part 20: Scaling Oversight: Beyond Human Feedback](../20-scaling-oversight-beyond-human-feedback/README.md) · [All parts](../README.md)
