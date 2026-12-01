# Alignment Evaluation: Measuring HHH

How to measure helpful, honest and harmless behaviour, including the tension between them.

![Cover](images/cover.png)

*Track 4: Post-Training and Alignment · Part 21 of 24 · [All parts](../README.md)*

---

## The big idea

Helpfulness and harmlessness trade against each other, so measure both, plus honesty and false refusals. Red teaming finds what benchmarks miss, and every failure found becomes a new test.

---

## Measuring helpful, honest, harmless

![Helpfulness vs harmlessness](images/tradeoff.png)

Helpfulness and harmlessness pull against each other, so measure both.

A model that refuses everything scores perfectly on harm and terribly on help. Evaluate refusals on harmful prompts and false refusals on safe ones that look risky.

![An eval suite](images/suite.png)

A useful suite covers each property with its own tests.

Track each score over time and alert on regressions, for example a drop of more than a few percent between versions.

![Red teaming](images/red-team.png)

Benchmarks miss what nobody thought to test. Red teaming looks for it on purpose.

Human red teamers and automated attackers try to make the model misbehave. Each failure found becomes a test case, so the suite grows with every round. Benchmarks can also leak into training data, which is another reason to keep fresh tests.

---

## Summary

- Measure refusals and false refusals together.
- Cover helpfulness, harmlessness, honesty and false refusals.
- Alert on regressions between versions.
- Red-team findings become permanent tests.

---

**Previous:** [Part 20: Scaling Oversight: Beyond Human Feedback](../20-scaling-oversight-beyond-human-feedback/README.md) · **Next:** [Part 22: Iteration and Deployment: The Alignment Feedback Loop](../22-iteration-and-deployment-the-alignment-feedback-loop/README.md) · [All parts](../README.md)
