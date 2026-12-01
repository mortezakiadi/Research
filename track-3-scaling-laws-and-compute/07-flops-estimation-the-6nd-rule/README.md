# FLOPs Estimation: The 6ND Rule

Where 6 × parameters × tokens comes from, how to turn it into GPU-hours, and when it's off.

![Cover](images/cover.png)

*Track 3: Scaling Laws and Compute · Part 7 of 23 · [All parts](../README.md)*

---

## The big idea

Training costs about 6 FLOPs per parameter per token: 2 forward and 4 backward. Divide by what the GPU actually delivers (peak × MFU) to get GPU-hours. Long sequences, recomputation and MoE need corrections.

---

## Counting FLOPs

![Why 6](images/why-six.png)

Each weight does one multiply and one add per token in forward. Backward does that work twice.

Backward computes gradients for the layer's input, so they can flow to earlier layers, and gradients for the weights themselves. Each costs about as much as the forward pass. So training costs about 6 FLOPs per parameter per token, and inference about 2.

![From FLOPs to GPU-hours](images/to-gpu-hours.png)

Divide FLOPs by what a GPU actually delivers to get GPU-hours.

Model FLOPs utilization (MFU) is the share of peak a run really achieves, usually 30-50%. A 7B model on 1T tokens is about 4.2e22 FLOPs. At 40% of an H100's 989 TFLOP/s that's about 29,461 GPU-hours.

![When 6ND is off](images/when-6nd-breaks.png)

6ND counts only the matrix multiplies with the weights.

It leaves out attention's score computations, which matter at long context. Recomputing activations adds about another forward pass. For mixture-of-experts models, N should be the parameters used per token, not the total.

---

## Summary

- Forward 2, backward 4: 6 FLOPs per parameter per token.
- GPU-hours = FLOPs ÷ (peak × MFU) ÷ 3,600.
- MFU is usually 30-50%.
- Add attention at long context, recomputation, and use active params for MoE.

---

**Previous:** [Part 6: Kaplan vs Hoffmann: The Full Comparison](../06-kaplan-vs-hoffmann-the-full-comparison/README.md) · **Next:** [Part 8: Cost Modeling: From FLOPs to Dollars](../08-cost-modeling-from-flops-to-dollars/README.md) · [All parts](../README.md)
