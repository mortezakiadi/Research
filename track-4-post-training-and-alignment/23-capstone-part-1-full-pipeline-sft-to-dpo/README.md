# Capstone Part 1: Full Pipeline, SFT to DPO

Run SFT with LoRA and then DPO on a small model, end to end on one GPU.

![Cover](images/cover.png)

*Track 4: Post-Training and Alignment · Part 23 of 24 · [All parts](../README.md)*

---

## The big idea

The capstone fine-tunes a ~1B model with LoRA, builds preference pairs, runs DPO and evaluates against the base. LoRA keeps it on one GPU, and checks at each stage catch data problems early.

---

## SFT to DPO on one GPU

![The capstone pipeline](images/plan.png)

The capstone runs the whole track on a small model: SFT with LoRA, then DPO, then evaluation.

Start from a roughly 1B open model, fine-tune it with LoRA on coding instructions, build preference pairs of better and worse answers, run one epoch of DPO, and compare against the base on held-out tasks. It fits on a single GPU in a few hours.

![Why it fits](images/memory.png)

LoRA is what makes this fit on a modest GPU.

A full fine-tune would need about 18 GB of training state for 1.1B parameters. With LoRA the frozen FP16 base is about 2.2 GB. DPO needs the reference model too, roughly doubling that, which still fits comfortably.

![Checks along the way](images/checks.png)

Check each stage before moving to the next.

Most failures come from data: chosen answers that aren't better, or a chat template that doesn't match. Spot-checking a sample at each stage catches them cheaply.

---

## Summary

- SFT with LoRA, then DPO, then evaluate against the base.
- LoRA keeps a 1B pipeline on one GPU.
- DPO needs the reference model in memory too.
- Spot-check data at every stage.

---

**Previous:** [Part 22: Iteration and Deployment: The Alignment Feedback Loop](../22-iteration-and-deployment-the-alignment-feedback-loop/README.md) · **Next:** [Part 24: Capstone Part 2: Evaluate and Iterate](../24-capstone-part-2-evaluate-and-iterate/README.md) · [All parts](../README.md)
