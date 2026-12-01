# The Preference Optimization Zoo

IPO, KTO, ORPO, SimPO and friends: what each fixes about DPO.

![Cover](images/cover.png)

*Track 4: Post-Training and Alignment · Part 17 of 24 · [All parts](../README.md)*

---

## The big idea

DPO variants each address one weakness: IPO limits overfitting, KTO uses unpaired labels, ORPO and SimPO drop the reference model, and SimPO normalizes for length. Pick by the problem you see.

---

## Variants

![The preference optimization zoo](images/zoo.png)

After DPO, several variants appeared, each aimed at one of its weaknesses.

IPO targets a fixed margin so the loss can't keep pushing forever. KTO works with simple thumbs-up/thumbs-down labels instead of pairs. ORPO and SimPO drop the reference model to save memory, and SimPO normalizes by length to reduce length bias.

![Picking one](images/pick.png)

Choose a variant by the problem you're seeing.

If none of these problems applies, plain DPO is a fine default, and it's the best studied.

---

## Summary

- IPO: bounded target, less overfitting.
- KTO: single good/bad labels.
- ORPO, SimPO: no reference model.
- Default to DPO unless a specific problem shows up.

---

**Previous:** [Part 16: DPO vs RLHF: Trade-offs in Practice](../16-dpo-vs-rlhf-tradeoffs-in-practice/README.md) · **Next:** [Part 18: Constitutional AI: Anthropic's Approach](../18-constitutional-ai-anthropics-approach/README.md) · [All parts](../README.md)
