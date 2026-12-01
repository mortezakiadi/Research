# Sparse Autoencoders

How sparse autoencoders pull superposed features apart into interpretable directions.

![Cover](images/cover.png)

*Track 6: Mechanistic Interpretability · Part 13 of 24 · [All parts](../README.md)*

---

## The big idea

An SAE maps activations into a much wider, mostly-zero code and rebuilds them from it. The L1 penalty forces each input to use few features, which tends to make them interpretable. SAEs have found millions of meaningful features in large models.

---

## Pulling features apart

![A sparse autoencoder](images/sae.png)

A sparse autoencoder (SAE) learns a much larger set of feature directions, and rebuilds each activation from only a few of them.

It maps an activation into a wide code, often many times the model's width, then reconstructs the activation from that code. An L1 penalty keeps most code entries at zero, so each input uses only a few features.

![The training trade-off](images/loss.png)

The loss balances reconstruction against sparsity.

Too little sparsity and features stay mixed. Too much and reconstruction suffers, so the SAE misses part of what the model represents. Researchers check both how much of the model's loss is preserved when the SAE replaces the activation, and how interpretable the features are.

![What SAEs found](images/results.png)

SAEs have recovered interpretable features that neurons hid.

Anthropic's work found features for specific concepts, many of them consistent across languages and modalities, and showed that turning a feature up changes the model's behaviour accordingly. Some features still look mixed, and there's no guarantee an SAE finds every feature.

---

## Summary

- SAEs rebuild activations from a few of many features.
- Loss = reconstruction + λ × L1.
- Check both reconstruction quality and interpretability.
- Large-model SAEs found millions of steerable features.

---

**Previous:** [Part 12: Polysemanticity](../12-polysemanticity/README.md) · **Next:** [Part 14: Activation Patching](../14-activation-patching/README.md) · [All parts](../README.md)
