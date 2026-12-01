# Path Patching

Isolating one route from a component to another, to turn important parts into a circuit.

![Cover](images/cover.png)

*Track 6: Mechanistic Interpretability · Part 15 of 24 · [All parts](../README.md)*

---

## The big idea

Activation patching shows a component matters. Path patching swaps its clean contribution into just one downstream receiver, showing whether it matters through that route. That gives the edges of a circuit.

---

## Which route?

![One output, many routes](images/paths.png)

A component's output feeds every later component. Path patching isolates one route.

Activation patching a head changes everything downstream at once. Path patching changes the head's contribution only on the path into one chosen receiver, keeping all other routes at their corrupted values.

![How it works](images/how.png)

Path patching works by editing only what one receiver sees.

Because the residual stream is a sum, you can compute what A added on the clean and corrupted runs, and swap just that piece in B's input while freezing everything else. The effect on the output measures the A → B route.

![Why it's needed](images/why.png)

Path patching turns 'this head matters' into 'this head matters because of this connection'.

That's what you need to draw a circuit diagram: edges, not just important nodes. The IOI circuit in [Part 18](../18-the-ioi-circuit/README.md) was mapped this way.

---

## Summary

- Activation patching changes everything downstream.
- Path patching changes one route only.
- Additivity of the stream makes it possible.
- It finds circuit edges, not just nodes.

---

**Previous:** [Part 14: Activation Patching](../14-activation-patching/README.md) · **Next:** [Part 16: Ablations and Knockouts](../16-ablations-and-knockouts/README.md) · [All parts](../README.md)
