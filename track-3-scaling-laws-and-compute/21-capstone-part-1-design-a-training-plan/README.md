# Capstone Part 1: Design a Training Plan

Turn a budget and a target into a full training plan with sizes, tokens and risks.

![Cover](images/cover.png)

*Track 3: Scaling Laws and Compute · Part 21 of 23 · [All parts](../README.md)*

---

## The big idea

A good plan starts from the budget and the target evaluation, picks size and tokens with scaling laws and serving needs, and writes down the response to each likely failure before starting.

---

## A full plan

![From budget to plan](images/budget-to-plan.png)

The capstone turns the track into one plan: a small model with a fixed budget and a quality target.

Start from the compute and dollar budget. Define the target on the evaluation that matters. Choose model size and token count from scaling laws and serving needs. Then plan pilots, milestones and a reserve for things going wrong.

![Three ways to spend the same compute](images/three-options.png)

The same compute can be split in very different ways.

The Chinchilla split gives the lowest training loss. The smaller, longer-trained model is cheaper to serve. The bigger model is under-trained. If you don't have 80B tokens of good code, the data limit decides for you.

![Pilots and risks](images/pilot-design.png)

Write down the responses to likely problems before the run starts.

If a pilot comes in well worse than predicted, adjust size or data before the main run. If the run crashes, resume from a checkpoint; the reserve exists for this. If data runs short, repeat it a few times or shrink the model.

---

## Summary

- Start from budget and target evaluation.
- The same compute can mean 3B × 27B, 2B × 40B or 1B × 80B.
- Serving needs and data limits often decide the split.
- Plan responses to likely problems before the run.

---

**Previous:** [Part 20: Beyond Text: Scaling New Domains](../20-beyond-text-scaling-new-domains/README.md) · **Next:** [Part 22: Capstone Part 2: Analyze a Real Paper](../22-capstone-part-2-analyze-a-real-paper/README.md) · [All parts](../README.md)
