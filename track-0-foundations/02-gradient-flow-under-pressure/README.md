# Gradient Flow Under Pressure

Why small gradients vanish in 16-bit numbers, and how loss scaling and BF16 keep them alive.

![Cover](images/cover.png)

*Track 0: Foundations · Part 2 of 9 · [All parts](../README.md)*

---

## The big idea

In FP16, a gradient that gets too small doesn't shrink. It becomes exactly zero, and the layer silently stops learning. Either scale the gradients up before they get that small, or use BF16, which has FP32's range.

---

## How numbers are stored

![FP32, FP16 and BF16 bit layouts](images/three-formats.png)

Every floating-point number has a sign bit, some exponent bits and some mantissa bits. The three formats split their bits differently.

FP32 uses 32 bits: 8 for the exponent and 23 for the mantissa, which gives about 7 significant digits. FP16 uses 16 bits: 5 exponent and 10 mantissa, about 3 digits. BF16 also uses 16 bits, but it keeps FP32's 8 exponent bits and drops the mantissa to 7, about 2 digits.

So FP16 and BF16 are the same size but make opposite trade-offs. FP16 keeps a bit more precision. BF16 keeps the full range.

![Range matters more than precision](images/range-beats-precision.png)

For gradients, the range matters more than the precision. A small rounding error is harmless. Being rounded to zero is not.

On the left, a gradient of 1.23456e-6 loses a few digits and becomes 1.23e-6. The weight still moves almost exactly the right amount. On the right, a gradient of 3e-8 is below what FP16 can hold, so it is stored as 0.0. The weight doesn't move at all.

There is no error message and no warning. The layer just stops learning.

![Where small numbers disappear](images/where-numbers-vanish.png)

FP16's smallest positive number is about 6e-8. BF16 and FP32 go all the way down to about 1.2e-38.

The green band shows the range BF16 and FP32 share, from about 1.2e-38 up to 3.4e38. The orange band shows FP16, from about 6e-8 (counting the special tiny 'subnormal' values) up to 65,504.

Everything left of the red line becomes exactly zero in FP16. In BF16 a gradient would have to be thirty orders of magnitude smaller before it disappeared, which almost never happens in training.

---

## How gradients vanish

![Gradients shrink layer by layer](images/gradients-shrink.png)

During backprop, each layer scales the gradient by some factor. If that factor is a bit below 1, the gradient shrinks exponentially with depth.

The chart shows a^k for three factors. With a = 0.8, the gradient 50 layers back is 0.8^50 ≈ 1.4e-5. That's small, but well above the FP16 floor. With a = 0.7 it's 0.7^50 ≈ 1.8e-8, below the floor.

Solving 0.7^k = 6e-8 gives k ≈ 46.6, so from layer 47 onward every gradient is zero in FP16. Those weights are frozen. The same math says a 96-layer model with a = 0.82 loses its gradients from about layer 84.

![Loss scaling](images/loss-scaling.png)

The fix for FP16 is simple. Multiply the loss by a big number before the backward pass, then divide the gradients by the same number afterwards.

A true gradient of 1e-8 would be lost in FP16. Multiply by 65,536 first and it becomes about 6.6e-4, comfortably inside FP16's range. Once the backward pass is done, convert to FP32 and divide by 65,536 to get back to 1e-8.

Because the loss is scaled, the chain rule scales every gradient by the same amount. With a scale of 65,536, values as small as about 1e-12 survive (6e-8 ÷ 65,536 ≈ 9e-13). With 32,768, the smallest safe gradient is about 1.8e-12.

![A dynamic loss scaler](images/dynamic-scaler.png)

A fixed scale is fragile. Too small and gradients still vanish. Too big and they overflow. A dynamic scaler adjusts itself as training goes.

This trace starts at 65,536. Overflows at steps 3 and 7 halve it to 32,768 and then 16,384, and those two updates are skipped. After 5 clean steps in a row it doubles, back to 32,768 at step 12 and 65,536 at step 17.

Real scalers use a much longer clean streak, often 2,000 steps. PyTorch's GradScaler follows this same pattern.

---

## Choosing and checking

![FP16 or BF16](images/fp16-or-bf16.png)

If your hardware supports BF16, use it. You get FP32's range at 16-bit speed, and you don't need loss scaling.

BF16 has about 2 to 3 significant digits, which is enough for most training. Keep sums and the master copy of the weights in FP32, so tiny updates don't get rounded away.

Use FP16 with dynamic loss scaling only when the hardware lacks BF16, like a V100, or when a specific kernel requires FP16. For a 30-layer model on V100s, that's the right pick. Plain FP16 risks silent underflow, and FP32 is much slower.

![Three numerical symptoms](images/three-symptoms.png)

Precision problems show up as three different symptoms. Each one points to a different first check.

**Loss stalls and early layers show exactly 0.0 gradients:** underflow. Print the gradient norm of every layer. Zeros in the early layers confirm it. Turn on loss scaling or switch to BF16.

**Loss jumps to NaN or inf now and then:** overflow, because something passed 65,504. Look at the scaler's overflow count. Start with a smaller scale or switch to BF16.

**Training works but ends a little worse than FP32:** rounding errors are adding up. Keep an FP32 master copy of the weights. Watch per-layer gradient norms as well as overflow counts. A steady overall loss can hide one layer that has stopped getting gradients.

---

## Summary

- Exponent bits set the range. Mantissa bits set the precision. For gradients, range matters more.
- FP16 can't store anything smaller than about 6e-8. Smaller gradients become exactly zero.
- If each layer scales the gradient by a, layer k gets about aᵏ. Deep networks reach the floor.
- Loss scaling multiplies before backward and divides after. A dynamic scaler halves on overflow and grows back.
- On A100, H100 or TPU, use BF16 by default. It needs no loss scaling.

---

**Previous:** [Part 1: The Memory Wall](../01-the-memory-wall/README.md) · **Next:** [Part 3: SGD and Momentum](../03-sgd-and-momentum/README.md) · [All parts](../README.md)
