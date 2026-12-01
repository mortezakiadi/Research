# Quantization Scaling Laws

How quality changes as weights lose bits, and when a big quantized model beats a small full one.

![Cover](images/cover.png)

*Track 3: Scaling Laws and Compute · Part 16 of 23 · [All parts](../README.md)*

---

## The big idea

Quantization cuts memory and bytes per token in proportion to bits. Quality holds up to about 4 bits, then falls sharply. For a fixed memory budget, a large 4-bit model often beats a smaller full-precision one.

---

## Fewer bits

![Memory by precision](images/memory.png)

Quantization stores weights in fewer bits, cutting memory and the bytes read per token.

A 70B model is 140 GB in FP16, 70 GB in INT8 and 35 GB in INT4. Since decoding is limited by memory bandwidth, fewer bytes also means faster tokens.

![The quality knee](images/knee.png)

Quality holds up well down to about 4 bits, then falls quickly.

INT8 is usually close to lossless. Good 4-bit methods such as GPTQ and AWQ typically lose a few percent. Below 4 bits, quality drops sharply for most models, and small models suffer more than large ones. These are typical patterns; measure on your own tasks.

![Bigger quantized or smaller full?](images/big-quantized.png)

With a fixed memory budget, a larger model quantized to 4 bits often beats a smaller model at full precision.

This is the usual result for 4-bit quantization of well-trained large models, but check your workload. Remember the KV cache too: quantized weights with an FP16 cache can still use a lot of memory.

---

## Summary

- 70B weights: 140 GB FP16, 70 GB INT8, 35 GB INT4.
- INT8 is usually near-lossless; good INT4 loses a few percent.
- Below 4 bits, quality usually falls sharply.
- A big 4-bit model often beats a small FP16 model at the same memory.

---

**Previous:** [Part 15: Test-Time Compute: Inference Scaling Laws](../15-test-time-compute-inference-scaling-laws/README.md) · **Next:** [Part 17: Emergent Capabilities: The Claim](../17-emergent-capabilities-the-claim/README.md) · [All parts](../README.md)
