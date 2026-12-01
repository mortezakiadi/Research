# Data Quality vs Quantity

Why cleaner data can beat more data, and when data work stops paying off.

![Cover](images/cover.png)

*Track 3: Scaling Laws and Compute · Part 12 of 23 · [All parts](../README.md)*

---

## The big idea

A token of clean, novel text teaches more than a token of duplicated spam. Deduplication and filtering often improve the model at the same compute. Returns shrink once the data is clean, and over-filtering removes diversity.

---

## Better tokens

![Quality beats quantity](images/quality-over-quantity.png)

Not every token is worth the same. Cleaner data gives more improvement per FLOP.

Web crawls contain large amounts of duplicated and near-duplicated text. Removing it costs a little compute and often improves the model, because the training budget goes to new information.

![A filtering pipeline](images/filter-pipeline.png)

Most labs use a pipeline of deduplication, quality filtering and rebalancing.

Large open datasets are often a fraction of their raw sources after filtering. [Track 1's data part](../../track-1-modern-llm-training/08-data-mixtures-and-contamination/README.md) covers the methods. The key is to audit what you remove, because over-filtering can delete whole capabilities.

![When to invest in quality](images/when-invest.png)

Data work pays off most when the data starts out noisy.

Once data is clean, more filtering has smaller returns and can remove useful diversity. When data is scarce, filter gently.

---

## Summary

- Clean, novel tokens teach more per FLOP.
- Deduplication often improves the model and saves compute.
- Audit what filters remove.
- Returns shrink once data is clean. Filter gently when data is scarce.

---

**Previous:** [Part 11: Epoch Degradation: The Cost of Repetition](../11-epoch-degradation-the-cost-of-repetition/README.md) · **Next:** [Part 13: Training vs Inference Cost](../13-training-vs-inference-cost/README.md) · [All parts](../README.md)
