# Quantization for Serving: Memory vs Quality

How fewer bits per weight let models fit on fewer GPUs and decode faster.

![Cover](images/cover.png)

*Track 5: Inference at Scale · Part 15 of 24 · [All parts](../README.md)*

---

## The big idea

Quantizing weights to 8 or 4 bits cuts memory in proportion and speeds up memory-bound decode. 8-bit is usually near-lossless; good 4-bit methods lose a few percent. Measure on your tasks.

---

## Smaller weights

![Fitting a 70B model](images/fit.png)

Quantization is often what lets a model fit on fewer GPUs.

A 70B model needs 140 GB in FP16, more than one 80 GB GPU. In 8-bit it's 70 GB, which fits but leaves little room for KV cache. In 4-bit it's 35 GB, leaving room for many concurrent requests.

![Fewer bytes, faster decode](images/speed.png)

Because decode is memory-bound, reading fewer bytes per weight speeds it up.

The gain is roughly proportional to the size reduction, minus some overhead to unpack and rescale the values. Prefill, which is compute-bound, benefits less unless the hardware has fast low-precision math, like FP8 on H100.

![Choosing a method](images/methods.png)

The method depends on hardware and how much quality you can give up.

FP8 and INT8 are usually close to lossless. Good 4-bit methods such as GPTQ and AWQ typically lose a few percent. GGUF formats target CPUs and consumer GPUs. Always test on your own tasks.

---

## Summary

- 70B: 140 GB FP16, 70 GB 8-bit, 35 GB 4-bit.
- Fewer bytes per weight → faster decode.
- 8-bit is usually near-lossless.
- 4-bit (GPTQ, AWQ) typically loses a few percent.

---

**Previous:** [Part 14: Prefix Caching: Shared Prompts, Shared Compute](../14-prefix-caching-shared-prompts-shared-compute/README.md) · **Next:** [Part 16: KV Cache Compression: Squeezing More Sequences](../16-kv-cache-compression-squeezing-more-sequences/README.md) · [All parts](../README.md)
