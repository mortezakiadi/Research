# Research Frontiers in Mechanistic Interpretability

Why interpretability is compute-hungry, what's being worked on, and how to start.

![Cover](images/cover.png)

*Track 6: Mechanistic Interpretability · Part 22 of 24 · [All parts](../README.md)*

---

## The big idea

Interpretability methods scale poorly with model size, so research is moving toward automation, better feature dictionaries, cheap attribution and universality. Start by reproducing a known result, then extend it.

---

## Open problems

![Compute is a bottleneck](images/cost.png)

Interpretability methods get expensive fast as models grow.

Each patching experiment needs forward passes, and large models have many more components and far more features than their width. That's pushed research toward cheaper approximations and automation.

![Active directions](images/directions.png)

Several directions are active.

Automating circuit discovery, improving feature dictionaries, estimating patching effects with gradients instead of many runs, testing whether structures are universal across models, and putting the tools to work on real problems.

![How to start](images/start.png)

A good way in is to reproduce a known result, then extend it.

Choose a behaviour a small model does reliably, reproduce induction heads or IOI with the tools from this track, then ask one new question and validate the answer carefully. The capstone that follows does exactly that.

---

## Summary

- Patching costs grow with model size.
- Directions: automation, better SAEs, attribution, universality.
- Gradient-based attribution approximates patching.
- Start by reproducing induction heads or IOI.

---

**Previous:** [Part 21: Scaling Interpretability: GPT-2 to GPT-4](../21-scaling-interpretability-gpt-2-to-gpt-4/README.md) · **Next:** [Part 23: Capstone Project: End-to-End Circuit Discovery](../23-capstone-project-end-to-end-circuit-discovery/README.md) · [All parts](../README.md)
