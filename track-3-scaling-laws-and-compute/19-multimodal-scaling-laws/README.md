# Multimodal Scaling Laws

How scaling changes when models see images as well as text, and how to split capacity.

![Cover](images/cover.png)

*Track 3: Scaling Laws and Compute · Part 19 of 23 · [All parts](../README.md)*

---

## The big idea

Images and text scale differently, and paired data is scarce. Vision-language models split parameters very differently, from small adapters on a language model to full joint training. Text-only scaling laws don't transfer directly.

---

## Images and text together

![Different scaling per modality](images/different-regimes.png)

Scaling laws fitted on text don't carry over directly to images or mixed models.

Images are made of many patches with a lot of repetition between them, and paired image-text data is far scarcer than text. So the exponents and the best split of compute differ.

![Where the parameters go](images/allocation.png)

Labs split parameters between modalities in very different ways.

A common cheap approach adds a vision encoder and a small projection to a pretrained language model, so most parameters stay in the language side. Other designs add cross-attention layers or train everything together. Keep the parts balanced: a huge encoder paired with a tiny language model wastes capacity.

![Cross-modal transfer](images/transfer.png)

The strongest lever for many vision-language tasks is a strong language model.

Much of what a vision-language model knows comes from its language side. The limit is often the amount of good paired data. Fit scaling curves on your own mix rather than reusing text-only numbers.

---

## Summary

- Images and text have different scaling behaviour.
- Paired image-text data is the scarce input.
- Designs range from small adapters to full joint training.
- Fit scaling curves on your own mix.

---

**Previous:** [Part 18: Debunking Emergence: The Reality](../18-debunking-emergence-the-reality/README.md) · **Next:** [Part 20: Beyond Text: Scaling New Domains](../20-beyond-text-scaling-new-domains/README.md) · [All parts](../README.md)
