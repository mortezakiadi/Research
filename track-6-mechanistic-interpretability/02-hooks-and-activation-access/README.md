# Hooks and Activation Access

How hooks let you read and change any activation inside a model.

![Cover](images/cover.png)

*Track 6: Mechanistic Interpretability · Part 2 of 24 · [All parts](../README.md)*

---

## The big idea

A hook runs when a module produces output. It can save a copy or return a changed one. Capture, ablation and patching hooks underlie most interpretability experiments. Always remove hooks to avoid memory leaks.

---

## Reading and changing activations

![What a hook does](images/hooks.png)

Hooks let you read or change any intermediate activation during a forward pass.

A forward hook is a function attached to a module. When the module produces its output, the hook receives it. It can store a copy for analysis, or return a modified version to change what the rest of the model sees.

![Common hook patterns](images/patterns.png)

A handful of hook patterns cover almost every experiment in this track.

Capturing builds datasets for probes. Ablation removes a component's contribution. Patching swaps in an activation from a different input. Wrapping hooks in a context manager makes sure they're removed afterwards.

![Remove your hooks](images/leak.png)

A hook that stores activations and is never removed is a memory leak.

Each forward pass appends more tensors, so memory grows until something crashes. Always remove hooks when an experiment ends, and store detached copies, on the CPU if possible.

---

## Summary

- A forward hook sees a module's output.
- It can store it, or return a modified one.
- Capture, ablation and patching are all hooks.
- Remove hooks and detach stored tensors.

---

**Previous:** [Part 1: Why Mechanistic Interpretability?](../01-why-mechanistic-interpretability/README.md) · **Next:** [Part 3: TransformerLens Deep Dive](../03-transformerlens-deep-dive/README.md) · [All parts](../README.md)
