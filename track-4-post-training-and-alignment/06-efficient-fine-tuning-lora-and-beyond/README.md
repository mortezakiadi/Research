# Efficient Fine-Tuning: LoRA and Beyond

How training two thin matrices instead of the full weights makes fine-tuning cheap.

![Cover](images/cover.png)

*Track 4: Post-Training and Alignment · Part 6 of 24 · [All parts](../README.md)*

---

## The big idea

LoRA freezes the base model and learns a low-rank update B × A. For a 4,096-wide layer at rank 8 that's 256× fewer trainable numbers. The frozen base needs no optimizer state, and QLoRA shrinks it further to 4 bits.

---

## Low-rank updates

![The LoRA idea](images/lora-idea.png)

LoRA freezes the original weights and learns a small low-rank correction instead.

Fine-tuning changes tend to live in a low-dimensional space, so the update can be written as the product of two thin matrices. For a 4,096 × 4,096 layer with rank 8, that's 65,536 trainable numbers instead of 16.8M, about 256× fewer. B starts at zero, so training begins exactly at the original model.

![Why LoRA fits on one GPU](images/lora-memory.png)

Because the base is frozen, it needs no gradients or optimizer state.

Full fine-tuning of a 7B model needs about 112 GB of training state. With LoRA, the frozen base is just 14 GB of FP16 weights, and the adapter's own state is tiny. QLoRA stores the frozen base in 4 bits, about 3.5 GB, which is how very large models can be fine-tuned on a single GPU.

![Choosing the rank](images/rank-choice.png)

A few settings decide how well LoRA works.

Ranks of 8-64 cover most tasks. Applying LoRA to the MLP layers as well as attention usually helps. Too low a rank for a task far from pretraining can leave quality on the table.

---

## Summary

- LoRA: W′ = W + (α ÷ r) × B × A, with W frozen.
- Rank 8 on a 4,096 × 4,096 layer: 65,536 trainable numbers, 256× fewer.
- The frozen base needs no gradients or optimizer state.
- QLoRA keeps the base in 4 bits.

---

**Previous:** [Part 5: Data Quality for SFT](../05-data-quality-for-sft/README.md) · **Next:** [Part 7: Reward Model Architecture](../07-reward-model-architecture/README.md) · [All parts](../README.md)
