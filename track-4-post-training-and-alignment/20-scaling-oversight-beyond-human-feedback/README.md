# Scaling Oversight: Beyond Human Feedback

How to keep supervising models once their work is too hard for people to check directly.

![Cover](images/cover.png)

*Track 4: Post-Training and Alignment · Part 20 of 24 · [All parts](../README.md)*

---

## The big idea

Human feedback breaks down when people can't verify the answers. AI feedback, debate, recursive reward modeling, amplification and weak-to-strong generalization all try to extend oversight, and all must guard against compounding errors.

---

## When humans can't judge

![The evaluation gap](images/gap.png)

Human feedback works only while people can judge the outputs. As models improve, that gets harder.

For long proofs, large code changes or specialist topics, a careful human may not be able to tell a subtly wrong answer from a right one. Scalable oversight is the research area that tries to keep supervision reliable past that point.

![Approaches to scalable oversight](images/approaches.png)

Several approaches try to extend human oversight to tasks people can't check directly.

Debate has two models argue so a human only has to judge which argument holds up. Recursive reward modeling and amplification break hard evaluations into checkable pieces. Weak-to-strong generalization studies how much a strong model learns from a weaker supervisor.

![Errors compound](images/compounding.png)

Methods that chain many steps of help can let small errors add up.

If each step preserves 95% of what the human intended, ten steps keep only about 60%. That's why these methods need checks at every level, not just at the end.

---

## Summary

- Human labels get unreliable on tasks people can't check.
- Debate, amplification and recursive RM split hard checks into easy ones.
- Weak-to-strong studies learning from a weaker supervisor.
- Chained steps compound errors: 0.95¹⁰ ≈ 60%.

---

**Previous:** [Part 19: RLAIF: AI Feedback at Scale](../19-rlaif-ai-feedback-at-scale/README.md) · **Next:** [Part 21: Alignment Evaluation: Measuring HHH](../21-alignment-evaluation-measuring-hhh/README.md) · [All parts](../README.md)
