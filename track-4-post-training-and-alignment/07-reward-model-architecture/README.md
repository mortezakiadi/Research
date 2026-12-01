# Reward Model Architecture

How a language model with a one-number head learns to score responses from pairwise preferences.

![Cover](images/cover.png)

*Track 4: Post-Training and Alignment · Part 7 of 24 · [All parts](../README.md)*

---

## The big idea

A reward model is a transformer with a linear head that outputs one score. It's trained with the Bradley-Terry model: the chance one response is preferred is the sigmoid of their reward difference.

---

## From preferences to a score

![A reward model's shape](images/rm-shape.png)

A reward model reads a prompt and a response and outputs one number.

It's usually built from the SFT model, with the next-token head replaced by a single linear layer on the last token's hidden state. The head starts with small weights so rewards begin near zero.

![The Bradley-Terry model](images/bradley-terry.png)

The reward model is trained so that the difference between two rewards predicts which response people prefer.

The probability that A beats B is the sigmoid of r_A − r_B. Equal rewards give 50%. A gap of 1 gives about 73%, and a gap of 4 about 98%. Only differences matter: adding the same number to every reward changes nothing.

![The training loss](images/rm-loss.png)

Training pushes the chosen response's reward above the rejected one's.

The loss is minus the log of σ(r_chosen − r_rejected). It's 0.69 when the rewards are equal and about 0.13 when the chosen one leads by 2. Noisy or contradictory preference labels set a ceiling on how well it can do, so data quality matters more than sheer volume.

---

## Summary

- A reward model is a transformer plus a one-number head.
- P(A preferred) = σ(r_A − r_B). Only differences matter.
- Loss = −log σ(r_chosen − r_rejected).
- Label noise caps reward model accuracy.

---

**Previous:** [Part 6: Efficient Fine-Tuning: LoRA and Beyond](../06-efficient-fine-tuning-lora-and-beyond/README.md) · **Next:** [Part 8: Reward Model Training Dynamics](../08-reward-model-training-dynamics/README.md) · [All parts](../README.md)
