# BPE Vocab Sizing

How BPE builds a vocabulary by merging pairs, how compression grows with vocab size, and why it depends on the corpus.

![Cover](images/cover.png)

*Track 1: Modern LLM Training · Part 7 of 11 · [All parts](../README.md)*

---

## The big idea

BPE starts from characters and keeps merging the most common neighbouring pair until it hits a target size. Bigger vocabularies compress better, but each step helps less and costs embedding memory. And a tokenizer only compresses well the kind of text it was trained on.

---

## How BPE builds a vocabulary

![The BPE loop](images/bpe-loop.png)

Byte Pair Encoding, BPE, is a simple greedy compressor. It starts with single characters and keeps merging the most common neighbouring pair.

Each round counts every adjacent pair in the training text, turns the most frequent one into a new token, and rewrites the text using it. It stops when the vocabulary reaches the target size.

The merges are kept in the order they were learned, and tokenizing new text replays them in that order. Change the order and you get different tokens, which is why a trained tokenizer must be shipped exactly as it was.

![BPE on a tiny corpus](images/bpe-tiny.png)

Here is BPE run on one short sentence, so you can see the merges happen.

The first merge joins "a" and "t", the most common pair, seen 6 times. Later merges build on earlier ones, so frequent words like "the" and "cat" become single tokens within a few rounds.

Words that appear often get compact tokens quickly. Rare words stay in pieces. That's the whole reason tokenizers favour whatever their training text had most of.

---

## Compression vs size

![Compression ratio](images/compression-ratio.png)

Compression ratio is characters divided by tokens. Higher means fewer tokens for the same text.

"the cat sat on the mat" has 22 characters. If it becomes 6 tokens, the ratio is 22 ÷ 6 ≈ 3.67×. Real English with a 32K-128K vocabulary usually lands around 4-5×.

Fewer tokens means shorter sequences, less memory and faster training. The question is how much vocabulary that costs.

![Compression flattens as the vocabulary grows](images/compression-curve.png)

Each extra merge helps less than the one before. Compression grows slowly once the vocabulary is large.

Approximate figures for English: about 4.0× at 32K, 4.3× at 50K, 4.8× at 100K and 5.0× at 128K. Quadrupling the vocabulary from 32K to 128K buys about 25% better compression.

Reaching 10× compression would need an enormous vocabulary. That's why most models sit between 32K and 128K.

![Is the bigger vocabulary worth it](images/is-it-worth-it.png)

Weigh the tokens saved against the embedding memory spent.

For 10 billion characters of English, a 32K vocabulary at 4.0× gives 2.5B tokens, and a 128K vocabulary at 5.0× gives 2.0B, 20% fewer. Training compute drops by about the same 20%. One embedding table grows from about 262 MB to 1.05 GB at width 4,096.

For a 7B model, embeddings are a small share and the trade is good. For a 350M model they could be 15% or more of the parameters, which is expensive.

---

## Domains and languages

![Tokenizers are tuned to their corpus](images/tuned-to-corpus.png)

BPE learns the patterns of whatever it was trained on. Text from a different domain compresses worse.

A tokenizer trained only on English might reach about 4.5× on English but only about 2.5× on Python. A 1,000-character code snippet then becomes about 400 tokens instead of 222, 80% more. Indentation runs, brackets, operators and long identifiers never got merges of their own.

Those extra tokens cost memory and compute on every pass. Train the tokenizer on roughly the same mix as the model's data.

![Same characters, different bills](images/different-bills.png)

No single tokenizer compresses every language equally. Some users will always need more tokens.

Processing a million characters a day, English at 4.0× is 250K tokens. Chinese at 1.5× is about 667K tokens, 2.7× more for the same amount of text. Larger vocabularies trained on multilingual data narrow the gap, but they don't close it.

Plan serving budgets by language, not just by request count.

![Diagnosing token blow-ups](images/diagnose-blowups.png)

When text produces far more tokens than expected, the pattern usually points to the cause.

Common words splitting into letters means the tokenizer was trained on the wrong domain. Numbers and symbols exploding means few digit merges or no byte fallback, so use byte-level BPE. Repeated characters producing many tokens means repeats were rare in training, so normalize the input. A word splitting differently mid-sentence is a space-handling issue. Twice-worse compression on a new language means that language was missing from the tokenizer's training text.

A URL like https://api.example.com/v2/users turning into 12 tokens is normal for a prose tokenizer. Byte-level BPE trained with some code and URLs cuts that down.

---

## Summary

- BPE greedily merges the most frequent adjacent pair, in a fixed order.
- Compression ratio = characters ÷ tokens. English is about 4-5× at 32K-128K.
- Quadrupling vocab from 32K to 128K buys about 25% better compression and 4× embedding memory.
- A tokenizer compresses its own domain best. Code can need 80% more tokens.
- Train the tokenizer on the same mix as the model's data.

---

**Previous:** [Part 6: Tokenization Trade-offs](../06-tokenization-tradeoffs/README.md) · **Next:** [Part 8: Data Mixtures and Contamination](../08-data-mixtures-and-contamination/README.md) · [All parts](../README.md)
