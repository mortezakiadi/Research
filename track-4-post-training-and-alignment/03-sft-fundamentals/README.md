# SFT Fundamentals

How supervised fine-tuning teaches format and behaviour with small, careful updates.

![Cover](images/cover.png)

*Track 4: Post-Training and Alignment · Part 3 of 24 · [All parts](../README.md)*

---

## The big idea

SFT trains next-token prediction on the response part of good examples. It uses far less data and a learning rate 10-100 times lower than pretraining, because the goal is to change behaviour, not to add knowledge.

---

## Supervised fine-tuning

![The SFT loss](images/sft-loss.png)

SFT uses the same next-token loss as pretraining, but only on good answers.

The model is shown a prompt and a good response and trained to predict the response one token at a time. The loss mask from [Part 2](../02-data-formats-and-collection/README.md) makes sure only the response is counted.

![SFT vs pretraining](images/sft-vs-pretrain.png)

SFT uses a learning rate 10-100 times lower than pretraining.

The model already knows most of what it needs. SFT should change how it behaves without overwriting that knowledge, so updates must be small. A few epochs over a modest dataset is usually enough.

![SFT failures](images/sft-failures.png)

SFT goes wrong in three common ways.

If the data is too uniform, every answer looks alike. Too many epochs or too high a learning rate make the model memorize answers instead of learning the pattern. And skills that aren't in the SFT data can fade, which is the subject of [Part 4](../04-catastrophic-forgetting/README.md).

---

## Summary

- SFT is next-token loss on good responses only.
- Use learning rates around 1e-6 to 1e-5.
- 1-3 epochs over thousands of examples is typical.
- Watch for format collapse, memorization and forgetting.

---

**Previous:** [Part 2: Data Formats and Collection](../02-data-formats-and-collection/README.md) · **Next:** [Part 4: Catastrophic Forgetting](../04-catastrophic-forgetting/README.md) · [All parts](../README.md)
