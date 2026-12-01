# Why Mechanistic Interpretability?

Explaining how a model computes its answer, in terms of its parts, and why that's worth doing.

![Cover](images/cover.png)

*Track 6: Mechanistic Interpretability · Part 1 of 24 · [All parts](../README.md)*

---

## The big idea

Behavioural tests say what a model does and probes say what it knows. Mechanistic interpretability names the components and the algorithm, and tests the claim by intervening. It helps with debugging, safety and science.

---

## Explaining how, not just what

![Three levels of explanation](images/three-levels.png)

Mechanistic interpretability tries to explain how a model computes an answer, step by step, in terms of its parts.

Testing behaviour tells you what the model does. Probing tells you what information is present. A mechanistic explanation names the components and the algorithm they implement, and can be tested by intervening on those components.

![Why it matters](images/why.png)

Looking inside helps with debugging, safety and basic science.

Behavioural tests only show what you thought to test. Knowing the mechanism lets you predict behaviour on inputs you haven't tried, and spot capabilities or failure modes before they show up in use.

![A worked example](images/ioi-preview.png)

The best-known example is the IOI circuit in GPT-2 small.

Researchers traced how the model picks the indirect object to a set of 26 heads grouped by role. [Part 18](../18-the-ioi-circuit/README.md) walks through it. Most of this track builds the tools needed to find circuits like that one.

---

## Summary

- Behaviour → representation → mechanism.
- A mechanism names components and the algorithm they implement.
- Claims are tested by intervening on components.
- IOI in GPT-2 small: 26 heads in 7 groups.

---

**Previous:** [Level 5, Part 24: Capstone Part B: Optimize and Benchmark](../../track-5-inference-at-scale/24-capstone-part-b-optimize-and-benchmark/README.md) · **Next:** [Part 2: Hooks and Activation Access](../02-hooks-and-activation-access/README.md) · [All parts](../README.md)
