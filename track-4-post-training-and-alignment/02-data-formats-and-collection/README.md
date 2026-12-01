# Data Formats and Collection

The three shapes of post-training data, chat templates, and why only the assistant's tokens are trained.

![Cover](images/cover.png)

*Track 4: Post-Training and Alignment · Part 2 of 24 · [All parts](../README.md)*

---

## The big idea

Post-training uses instruction pairs, preference pairs and multi-turn conversations. Conversations are turned into tokens with a chat template, and a loss mask trains only on the assistant's tokens.

---

## Three kinds of data

![Three kinds of post-training data](images/data-kinds.png)

Post-training uses three shapes of data.

Instruction data pairs a prompt with a good answer. Preference data gives two answers to the same prompt and says which is better. Conversation data has many turns, so the model learns to keep context across a chat.

![Chat templates](images/chat-templates.png)

Before training, each conversation is turned into a single token sequence using a chat template.

The template adds special tokens that mark each speaker's turn. Formats differ between model families. The most common bug is using one template in training and another in serving, which quietly hurts quality.

![Loss masking](images/loss-mask.png)

The model reads the whole conversation, but is only trained to produce the assistant's parts.

Each token gets a mask. User and system tokens get 0, so the model isn't taught to write the user's side. Assistant tokens get 1. Without this, the model learns to imitate users as well as answer them.

---

## Summary

- Instruction pairs for SFT, preference pairs for reward models and DPO.
- Chat templates mark each speaker with special tokens.
- Train and serve with exactly the same template.
- Mask the loss so only assistant tokens are trained.

---

**Previous:** [Part 1: Why Post-Training: The Gap Between Capable and Useful](../01-why-post-training/README.md) · **Next:** [Part 3: SFT Fundamentals](../03-sft-fundamentals/README.md) · [All parts](../README.md)
