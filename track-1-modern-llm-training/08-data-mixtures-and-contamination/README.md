# Data Mixtures and Contamination

How the blend of training data shapes a model, how to clean it at scale, and how to keep benchmarks honest.

![Cover](images/cover.png)

*Track 1: Modern LLM Training · Part 8 of 11 · [All parts](../README.md)*

---

## The big idea

The data mixture decides most of a model's behaviour, and it's zero-sum: more of one source means less of another. Cleaning shrinks raw data by about half and pays for itself. And if test data leaks into training, the benchmark stops measuring ability.

---

## Mixtures

![A data mixture](images/data-mixture.png)

A language model trains on a blend of sources. The weights of that blend shape its behaviour as much as the architecture does.

A typical example: 60% web, 15% code, 10% books, 5% Wikipedia and 10% other sources such as papers and forums. Too much web makes output noisy and reasoning weaker. Too much code weakens prose. Too much from books makes the style formal and dated.

Two teams can train the same architecture and ship very different models, just from their mixtures and filters.

![The mixture is zero-sum](images/zero-sum-mixture.png)

Mixture weights must add up to 100%, so raising one source always lowers the others.

Pushing web from 60% to 85% leaves only 15% for everything else. Code falls from 15% to about 5%, and coding ability falls with it.

Teams find good ratios by training many small models with different mixtures and comparing them. Small models sometimes behave differently from large ones, so the best ratios are checked again at scale.

---

## Cleaning

![Where the data goes](images/data-funnel.png)

Raw crawl data shrinks a lot on its way to training. Each filter removes a share of what's left.

Starting from 100 TB: exact deduplication removes 4%, leaving 96 TB. Near-duplicate removal takes 9% of that, leaving 87.4 TB. Quality filtering takes 18%, leaving 71.6 TB. Removing other languages takes 30%, leaving 50.1 TB.

About half the raw data survives. The percentages multiply, they don't add.

![Near-duplicates at scale](images/near-duplicates.png)

Web crawls are full of near-copies. Finding them by comparing every pair of documents is impossible at this size.

MinHash gives each document a short fingerprint, so that similar documents get similar fingerprints. Locality-sensitive hashing (LSH) splits each fingerprint into bands and drops each band into a bucket. Only documents that land in the same bucket get compared.

On 100 TB, comparing every pair would mean around 10¹⁶ comparisons. The buckets cut that down to a tiny fraction.

![Deduplication pays for itself](images/dedup-roi.png)

Removing duplicates saves compute and usually improves the model.

Say a 7B model trains on 2T tokens for about $500K of compute. Deduplication removes 18% of the tokens, so training costs about $410K. The dedup pipeline costs about $5K, so you save $90K, roughly 18× what you spent.

The model also memorizes less, which helps with privacy, and sees less skew toward content copied all over the web.

![Filtering can fail both ways](images/filter-both-ways.png)

Quality filters remove spam, boilerplate and junk. Set them too loose or too strict and the model suffers either way.

Accepting everything means noisy training and more memorization. Removing 99% leaves too little variety. Filtering one source much harder than the others can wipe out a capability. A balanced filter that removes around 30% tends to work best across tasks.

Watch for hidden bias. Filtering only by a general model's perplexity can reject good technical writing, and blunt toxicity filters can remove important topics.

---

## Honest evaluation

![Four kinds of contamination](images/contamination-types.png)

Contamination means benchmark test data has leaked into training data. Then the benchmark measures memory, not ability.

**Direct** leaks are exact questions and answers, caught by n-gram overlap. **Paraphrased** leaks are reworded items, caught by embedding similarity. **Task-level** leaks share a format with different items and are hard to catch. **Time-based** leaks happen when test data was published before the training cutoff.

![Catching direct leaks with n-grams](images/ngram-check.png)

The basic check slides a window of n words over both the test set and the training data and looks for shared windows.

If a long run of words from a test item appears in a training document, that item is flagged. Real checks use 8 to 13 words, so ordinary phrases don't trigger false alarms.

A common rule: if more than about 0.1% of a benchmark overlaps, rebuild the training data with that benchmark removed before trusting any score. If you find 2.1% overlap with a benchmark, that score can't be reported as is.

![Running out of good data](images/data-wall.png)

High-quality text is limited. At some point you can't just add more.

**Synthetic data** from other models can fill the gap, but repeated rounds can drift or lose quality. **Repeating** the best sources 2-3 times helps, but too much leads to memorization. **Augmenting** with paraphrases adds variety cheaply but can shift the distribution. **Filtering harder** gets more out of each FLOP, with shrinking returns.

Whatever you choose, version every dataset snapshot and link it to every training run. That way, when a model is weak at something, you can trace whether the data caused it.

---

## Summary

- Mixture weights shape behaviour and must add to 100%: raising one lowers the rest.
- Filters multiply. 100 TB through four typical filters leaves about 50 TB.
- MinHash with LSH finds near-duplicates without comparing every pair.
- Dedup often returns many times its cost and reduces memorization.
- Above about 0.1% benchmark overlap, rebuild the data before trusting the score.

---

**Previous:** [Part 7: BPE Vocab Sizing](../07-bpe-vocab-sizing/README.md) · **Next:** [Part 9: Grouped Query Attention](../09-grouped-query-attention/README.md) · [All parts](../README.md)
