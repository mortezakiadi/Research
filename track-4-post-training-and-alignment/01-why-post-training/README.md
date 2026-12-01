# Why Post-Training: The Gap Between Capable and Useful

Why a pretrained model isn't an assistant, and the three stages that make it one.

![Cover](images/cover.png)

*Track 4: Post-Training and Alignment · Part 1 of 24 · [All parts](../README.md)*

---

## The big idea

A pretrained model continues documents instead of answering. SFT, a reward model and RL or DPO teach it to respond helpfully. InstructGPT showed that a small post-trained model can be preferred to a base model over 100× larger.

---

## Capable is not useful

![A base model continues documents](images/base-vs-chat.png)

A pretrained model has learned to continue text, not to help. Asked a question, it often writes more questions.

Its training data is documents: web pages, books and code. Lists of questions are common in those, so continuing the list is a natural guess. It also drifts off topic and has no sense of what it shouldn't help with.

![The post-training pipeline](images/pipeline.png)

Post-training turns a base model into an assistant in three stages.

Supervised fine-tuning (SFT) shows the model examples of good responses. A reward model learns from pairs of answers which one people prefer. Reinforcement learning, or a direct method like DPO, then pushes the model toward answers people prefer.

![InstructGPT](images/instructgpt.png)

InstructGPT showed that a little post-training can matter more than a lot of scale for usefulness.

The data was small compared with pretraining: tens of thousands of examples, not trillions of tokens. Yet raters preferred a 1.3B post-trained model over the 175B base model. Every major assistant since has used some version of this recipe.

---

## Summary

- Base models continue documents; they don't answer.
- Post-training: SFT, then a reward model, then RL or DPO.
- InstructGPT used tens of thousands of examples, not trillions of tokens.
- People preferred 1.3B InstructGPT over 175B GPT-3.

---

**Previous:** [Level 3, Part 23: Capstone Part 3: Build a Cost Estimator](../../track-3-scaling-laws-and-compute/23-capstone-part-3-build-a-cost-estimator/README.md) · **Next:** [Part 2: Data Formats and Collection](../02-data-formats-and-collection/README.md) · [All parts](../README.md)
