# Track 0: Foundations

Short guides, full of pictures, on the mental models research engineers use every day: where GPU memory goes, why numbers break, how optimizers move, how gradients flow, how to scale, and how to debug a run. Each part explains one idea in simple words.

| Part | Topic | What it covers |
|---|---|---|
| [1](01-the-memory-wall/README.md) | **The Memory Wall** | The memory ladder, the roofline and ridge point, the five memory buckets, KV cache growth, why backward OOMs, and an ordered list of fixes |
| [2](02-gradient-flow-under-pressure/README.md) | **Gradient Flow Under Pressure** | The three float formats, range vs precision, why gradients underflow with depth, static and dynamic loss scaling, and choosing BF16 |
| [3](03-sgd-and-momentum/README.md) | **SGD and Momentum** | Sharp vs wide valleys, the noise rule, plain SGD vs momentum, the 1/(1−β) multiplier, Nesterov, three failure modes, and optimizer memory |
| [4](04-adam-warmup-and-scheduling/README.md) | **Adam, Warmup and Scheduling** | Per-weight step sizes, the five lines of Adam, bias correction, AdamW, warmup and cosine decay, the linear scaling rule, and a common recipe |
| [5](05-backprop-as-graph-transformation/README.md) | **Backprop as Graph Transformation** | Forward builds a graph, backward walks it in reverse, why gradients add up, detach, a not-learning checklist, gradient checks, and checkpointing |
| [6](06-initialization-and-residual-connections/README.md) | **Initialization and Residual Connections** | Why variance compounds, std 1.0 blowing up, Xavier and He, ReLU halving, residual highways, pre-norm vs post-norm, and residual scaling |
| [7](07-scaling-laws-and-mu-transfer/README.md) | **Scaling Laws and μ-Transfer** | The Chinchilla law, 6ND compute, 20 tokens per parameter, splitting a budget, over-training for serving, and μ-Transfer rules |
| [8](08-bandwidth-and-profiling/README.md) | **Bandwidth and Profiling** | The H100 ridge point, arithmetic intensity worked out for GELU, the roofline, kernel fusion, reading a profile, and how the bottleneck moves with scale |
| [9](09-the-debugging-flowchart/README.md) | **The Debugging Flowchart** | The master flowchart, four loss-curve shapes, divergence, plateau and instability worked through, a quick reference card, and monitoring |

All diagrams are original and live in each part's `images/` folder, with editable SVG versions in `images/src/`.

[Back to the series](../README.md)
