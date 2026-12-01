# Constitutional AI: Anthropic's Approach

How a written set of principles lets a model critique and revise itself, replacing many human labels.

![Cover](images/cover.png)

*Track 4: Post-Training and Alignment · Part 18 of 24 · [All parts](../README.md)*

---

## The big idea

Constitutional AI has the model critique and revise its own answers against written principles, then compare answer pairs by those principles to make AI preference labels for RL. Principles must be specific, broad and checkable.

---

## Principles instead of labels

![The Constitutional AI pipeline](images/cai-pipeline.png)

Constitutional AI replaces many human harmlessness labels with a written list of principles that the model applies to itself.

In the first stage, the model drafts an answer, critiques it against a principle, and rewrites it. The rewrites become SFT data. In the second stage, the model compares pairs of answers according to the principles, and those AI preferences train a reward model for RL.

![Writing good principles](images/principles.png)

The constitution is a design artifact, and its wording matters.

Principles should be specific enough to apply but general enough to transfer, cover a range of situations, leave room to be helpful, and be something a model can check. Positive principles (what to do) work alongside prohibitions.

![Where self-critique fails](images/cai-limits.png)

Self-critique is only as good as the model doing it.

Mistakes the model can't recognize pass through. That's why the labels are still checked against human judgments, and why the approach works best when the critic is capable.

---

## Summary

- Stage 1: draft, critique against a principle, revise, then SFT.
- Stage 2: AI compares pairs by the principles, then RL.
- Good principles are specific, broad, nuanced and checkable.
- Check AI labels against humans; self-critique has blind spots.

---

**Previous:** [Part 17: The Preference Optimization Zoo](../17-the-preference-optimization-zoo/README.md) · **Next:** [Part 19: RLAIF: AI Feedback at Scale](../19-rlaif-ai-feedback-at-scale/README.md) · [All parts](../README.md)
