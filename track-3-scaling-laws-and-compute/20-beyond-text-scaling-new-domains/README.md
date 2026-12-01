# Beyond Text: Scaling New Domains

How code, math and other domains scale, and how to measure a domain's own law.

![Cover](images/cover.png)

*Track 3: Scaling Laws and Compute · Part 20 of 23 · [All parts](../README.md)*

---

## The big idea

Different domains can have different scaling exponents, and some of the difference comes from tokenization. Fit your own law with pilots on held-out domain data, and use it to set token budgets and mixtures.

---

## New domains

![Domains have their own exponents](images/domain-exponents.png)

Different kinds of data can have different scaling exponents.

A larger exponent means loss falls faster with scale. Some studies report that code improves faster with scale than prose. Part of that difference can come from tokenization rather than real capability, so measure per character or per task, not just per token.

![Measure your own exponent](images/measure-your-own.png)

For a new domain, fit the law yourself.

Use the same method as [Part 2](../02-fitting-power-laws-from-data/README.md): several pilot sizes, a held-out evaluation set from the domain, and a fit with error bars. Then work out the token budget from your exponent instead of borrowing Chinchilla's 20 tokens per parameter.

![Mixing domains](images/mix-domains.png)

When mixing domains, the exponents suggest where extra tokens help most.

A domain that improves faster with data may deserve more tokens. But general text supports everything else, so don't starve it. Test mixtures on small models before committing.

---

## Summary

- Domains can have different scaling exponents.
- Tokenization can make exponents look different.
- Fit your own law with pilots on held-out domain data.
- Use exponents to guide mixtures, but keep general text.

---

**Previous:** [Part 19: Multimodal Scaling Laws](../19-multimodal-scaling-laws/README.md) · **Next:** [Part 21: Capstone Part 1: Design a Training Plan](../21-capstone-part-1-design-a-training-plan/README.md) · [All parts](../README.md)
