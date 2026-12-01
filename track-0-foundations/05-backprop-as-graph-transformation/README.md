# Backprop as Graph Transformation

Backprop is a walk through a graph in reverse. Seeing the graph explains the bugs that silently stop learning.

![Cover](images/cover.png)

*Track 0: Foundations · Part 5 of 9 · [All parts](../README.md)*

---

## The big idea

Every tensor remembers how it was made and where it came from. Backward walks that graph in reverse and adds (+=) a gradient into every weight it reaches. Missing gradients and stale gradients are both just questions about the graph.

---

## The graph

![The forward pass builds a graph](images/forward-builds-graph.png)

When you run a forward pass, the framework quietly records a graph. Each tensor remembers which operation made it and which tensors went in.

This small network multiplies the input x by W1, applies ReLU, multiplies by W2 and sums to a loss. Every box is a node in a directed graph with no loops. W1 and W2 are marked as needing gradients.

That record is what makes backward possible. It also costs memory, because the graph keeps the tensors each operation will need later.

![Backward walks the graph in reverse](images/backward-reverse.png)

Backprop is a walk through that graph in reverse. It starts at the loss and pushes a gradient back along every edge.

The walk starts with the gradient of the loss with respect to itself, which is 1. Each node knows its own local rule: how to turn the gradient of its output into gradients for its inputs. The matmul, ReLU and matmul rules are applied in reverse order until the gradients reach W2 and W1.

So you can predict which tensors get gradients just by looking at the graph: every tensor on a path from the loss back to a weight that needs one. Here that's the loss, both matmul outputs, the ReLU output, W2 and W1.

---

## Gradients add up

![Gradients add up](images/gradients-add-up.png)

Calling backward adds to .grad. It never overwrites it.

If the true gradient for one batch is [0.5, −0.3] and for the next is [0.1, 0.2], and you never clear in between, .grad holds [0.6, −0.1]. The update mixes two batches. After many steps the stored gradients keep piling up, so the real step keeps growing and training oscillates or diverges.

Adding is a deliberate feature. It's how gradient accumulation lets you simulate a big batch with several small ones. It just becomes a bug when you forget to clear.

![The training loop in the right order](images/training-loop-order.png)

The safe order is: clear the gradients, run forward, run backward, take the step. Then repeat.

Clearing first means .grad only ever holds this step's gradient. Forward builds a fresh graph. Backward fills .grad. The optimizer step reads .grad and updates the weights.

If you are accumulating on purpose, clear once every N small batches instead of every batch.

---

## Cutting the graph

![Detach cuts the graph](images/detach-cuts.png)

Detaching gives you a tensor with the same values but no link back into the graph. Gradients stop at the cut.

Here h = h.detach() is placed right after the ReLU. Backward still reaches W2, because W2 comes after the cut. But nothing flows back past the cut, so W1 gets no gradient and stops learning.

There is no error. The loss still goes down a little, because W2 still learns. That's what makes an accidental detach hard to spot.

![When to detach on purpose](images/when-to-detach.png)

Sometimes you want a value but not its gradient. Then cutting is exactly right.

In the REINFORCE method, a reward baseline lowers the noise of the policy gradient, but it shouldn't itself be trained by that gradient. In reinforcement learning, target networks give fixed targets while the main network learns. And numbers you compute only for logging should never change training.

In all three cases you detach to say clearly: use this value, but don't learn through it.

---

## Debugging

![A weight that isn't learning](images/not-learning-checklist.png)

When a weight isn't changing, four quick checks find the cause almost every time.

**First**, check that it requires a gradient. A plain tensor defaults to not requiring one unless you wrap it as a parameter. **Second**, run one forward and backward and check that its .grad isn't empty. If it's empty, the graph never reached it. **Third**, look upstream for .detach() or .data. Using .data skips autograd without any warning. **Fourth**, make sure gradients are cleared every step.

![Check gradients with a nudge](images/gradient-check.png)

To check a backward pass you wrote yourself, compare it with a finite difference. Nudge a weight up and down and measure how the loss changes.

The central difference is (f(w + ε) − f(w − ε)) ÷ 2ε. With ε around 1e-4, in 64-bit floats, it should match autograd to several digits. If one weight disagrees, walk the graph to find the first operation where the two answers part ways.

It's slow, because you run two forward passes per weight, so use a tiny model. It's the quickest way to trust a custom layer.

![Gradient checkpointing](images/gradient-checkpointing.png)

The graph keeps activations alive for backward. Checkpointing keeps only some of them and recomputes the rest when they're needed.

In the picture, every other layer's output is kept and the rest are dropped. During backward, each dropped activation is rebuilt by rerunning its layer forward from the kept one before it.

Typical numbers are about 30-40% less activation memory for about 20-30% more compute. That trade is used in almost every large training run, because memory is usually the harder limit. Checkpointing every other layer of a 32-layer model drops half the stored activations and adds roughly one extra forward pass over those layers.

---

## Summary

- The forward pass records a graph. Backward walks it in reverse from the loss.
- A tensor gets a gradient only if it lies on a path from the loss back to a weight that needs one.
- Backward adds to .grad. Clear it every step, or on purpose every N steps.
- Detach and .data cut the graph silently. Weights before the cut stop learning.
- Checkpointing trades about a quarter more compute for about a third less activation memory.

---

**Previous:** [Part 4: Adam, Warmup and Scheduling](../04-adam-warmup-and-scheduling/README.md) · **Next:** [Part 6: Initialization and Residual Connections](../06-initialization-and-residual-connections/README.md) · [All parts](../README.md)
