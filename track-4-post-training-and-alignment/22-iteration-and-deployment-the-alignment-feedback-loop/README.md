# Iteration and Deployment: The Alignment Feedback Loop

How alignment continues after launch: collecting feedback, choosing fixes, and testing with real users.

![Cover](images/cover.png)

*Track 4: Post-Training and Alignment · Part 22 of 24 · [All parts](../README.md)*

---

## The big idea

Users find problems evals missed. Collect and rank feedback, patch narrow issues quickly, retrain for broad ones, and confirm every change with an A/B test and safety monitoring.

---

## After launch

![The feedback loop](images/loop.png)

Real users find problems no evaluation suite predicted, so alignment continues after launch.

Collect feedback from ratings, reports and support tickets, filter out noise, rank issues by how common and how serious they are, then fix and test. The cycle repeats.

![Patch or retrain](images/patch-or-retrain.png)

Not every problem needs a new model.

Narrow issues can often be fixed with a system prompt change, a filter or a small fine-tune. Broad issues, such as a general shift in tone or many related failures, call for a new round of post-training.

![A/B testing](images/ab.png)

Confirm offline improvements with real users before a full rollout.

An eval suite can say a model is better while users prefer the old one. Split traffic, compare real outcomes, monitor safety during rollout, and be ready to roll back.

---

## Summary

- Alignment continues after launch.
- Rank issues by volume and severity.
- Patch narrow problems; retrain for broad ones.
- Confirm with A/B tests and safety monitoring.

---

**Previous:** [Part 21: Alignment Evaluation: Measuring HHH](../21-alignment-evaluation-measuring-hhh/README.md) · **Next:** [Part 23: Capstone Part 1: Full Pipeline, SFT to DPO](../23-capstone-part-1-full-pipeline-sft-to-dpo/README.md) · [All parts](../README.md)
