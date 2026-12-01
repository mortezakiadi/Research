# Track 6: Mechanistic Interpretability

Short guides, full of pictures, on mechanistic interpretability: hooks and TransformerLens, linear probes and their limits, attention patterns, QK and OV circuits, the residual stream, neurons, features and superposition, sparse autoencoders, activation and path patching, ablations, induction heads, the IOI circuit, validation, limits and research frontiers. Each part explains one idea in simple words.

| Part | Topic | What it covers |
|---|---|---|
| [1](01-why-mechanistic-interpretability/README.md) | **Why Mechanistic Interpretability?** | Behaviour vs representation vs mechanism, the reasons to look inside, and a preview of the IOI circuit |
| [2](02-hooks-and-activation-access/README.md) | **Hooks and Activation Access** | Forward hooks, capture/ablate/patch patterns, and removing hooks safely |
| [3](03-transformerlens-deep-dive/README.md) | **TransformerLens Deep Dive** | Named hook points, reading the activation cache, and GPT-2 small's dimensions |
| [4](04-linear-probes-the-simplest-tool/README.md) | **Linear Probes: The Simplest Tool** | The probing recipe, accuracy across layers, and why linear probes are preferred |
| [5](05-probing-methodology/README.md) | **Probing Methodology** | Majority and word-identity baselines, control tasks and selectivity, and a probing checklist |
| [6](06-the-limits-of-probing/README.md) | **The Limits of Probing** | Why readable doesn't mean used, linear vs MLP probes, and the path from probing to patching |
| [7](07-attention-patterns/README.md) | **Attention Patterns** | Previous-token, sink, duplicate and induction patterns, weight vs value, and attention sinks |
| [8](08-qk-and-ov-circuits/README.md) | **QK and OV Circuits** | W_Q W_Kᵀ and W_V W_O, rank at most 64 in GPT-2 small, and reading copying and induction heads |
| [9](09-attention-as-information-movement/README.md) | **Attention as Information Movement** | The residual stream view, direct logit attribution and composition, and attention vs MLP roles |
| [10](10-neurons-and-features/README.md) | **Neurons and Features** | Neurons in GPT-2 small, directions as features, and three ways to interpret a direction |
| [11](11-superposition/README.md) | **Superposition** | More features than dimensions, typical cosine of random directions, and why sparsity makes interference tolerable |
| [12](12-polysemanticity/README.md) | **Polysemanticity** | Monosemantic and polysemantic neurons, six features in three dimensions, and why neuron analysis breaks |
| [13](13-sparse-autoencoders/README.md) | **Sparse Autoencoders** | Encode-sparse code-decode, reconstruction vs sparsity, and results from Anthropic's SAE work |
| [14](14-activation-patching/README.md) | **Activation Patching** | Clean/corrupted/patched runs, logit-difference recovery, and interaction and redundancy traps |
| [15](15-path-patching/README.md) | **Path Patching** | Patching one route, editing a receiver's input, and a worked example of finding an edge |
| [16](16-ablations-and-knockouts/README.md) | **Ablations and Knockouts** | Ways to remove a component, interpreting effect sizes, and self-repair by backup heads |
| [17](17-induction-heads/README.md) | **Induction Heads** | The A B … A → B pattern, previous-token plus induction composition, and the link to in-context learning |
| [18](18-the-ioi-circuit/README.md) | **The IOI Circuit** | The IOI task, duplicate detection to name moving, and what the circuit teaches |
| [19](19-circuit-validation/README.md) | **Circuit Validation** | Faithfulness, completeness and minimality, a circuit-only check, and predictive tests |
| [20](20-what-interpretability-cant-tell-you/README.md) | **What Interpretability Can't Tell You** | The unexplained share, why manual analysis doesn't scale, and what explanations can't promise |
| [21](21-scaling-interpretability-gpt-2-to-gpt-4/README.md) | **Scaling Interpretability: GPT-2 to GPT-4** | Studied vs deployed model sizes, which findings carry over, and approaches for large models |
| [22](22-research-frontiers-in-mechanistic-interpretability/README.md) | **Research Frontiers in Mechanistic Interpretability** | Why methods get expensive, five research directions, and a path into research |
| [23](23-capstone-project-end-to-end-circuit-discovery/README.md) | **Capstone Project: End-to-End Circuit Discovery** | The greater-than task, the attribute-patch-trace workflow, and testable hypotheses |
| [24](24-capstone-project-validate-and-document-like-a-research-paper/README.md) | **Capstone Project: Validate and Document Like a Research Paper** | From attention plots to predictive tests, a five-check protocol, and a paper-style write-up |

All diagrams are original and live in each part's `images/` folder, with editable SVG versions in `images/src/`.

[Back to the series](../README.md)
