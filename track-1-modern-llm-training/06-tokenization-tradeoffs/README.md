# Tokenization Trade-offs

How the way text is cut into tokens sets compute cost, fairness across languages, and embedding memory.

![Cover](images/cover.png)

*Track 1: Modern LLM Training · Part 6 of 11 · [All parts](../README.md)*

---

## The big idea

A tokenizer compresses text into integer IDs. Better compression means fewer tokens and less compute per request, but a bigger vocabulary costs embedding memory. Text the tokenizer wasn't built for, such as other languages or code, costs more for the same meaning.

---

## Tokens are compression

![Three ways to cut text into tokens](images/three-ways-to-cut.png)

Before a model sees text, a tokenizer turns it into a list of integer IDs. How it cuts the text decides how much work every request costs.

Cutting into characters gives a tiny vocabulary but many tokens: "Hello world" is 11. Cutting into whole words gives few tokens but an enormous vocabulary, and new words have no ID. Subwords sit in between. Common words are one token, rare ones are a few pieces.

Every token is a step through the model, so fewer tokens means less compute. Tokenization is really a compression problem.

![The embedding table's size](images/embedding-size.png)

The price of a bigger vocabulary is a bigger embedding table.

Each token ID maps to a vector as wide as the model. The input table and the output layer each hold one row per token, so memory is vocab × width × bytes × 2. At width 4,096 in FP16 that's about 0.52 GB for 32K tokens and 2.1 GB for 128K.

If the input and output share one table, which is called tying, halve these numbers.

![A big vocabulary is cheap only for big models](images/vocab-share.png)

Whether a big vocabulary is affordable depends on the model's size.

At 128K tokens, a 7B model with width 4,096 spends about 2.1 GB of its 14 GB on embeddings, around 15%. A 70B model with width 8,192 spends about 4.2 GB of 140 GB, around 3%.

That's part of why Llama 3 grew its vocabulary from Llama 2's 32K to 128K. Fewer tokens per request across many languages and code outweighed the extra memory at that size.

---

## Who pays

![The multilingual tax](images/multilingual-tax.png)

Tokenizers trained mostly on English cut other languages and code into more pieces. Those users pay more for the same content.

If a greeting is 6 tokens in English and 18 in Korean, Korean users pay 3× the compute for the same meaning, and they get less text into the same context window. Compute per request is about 2 × parameters × tokens.

For a 7B model at 500 tokens and a million requests a day, that's about 7e18 FLOPs. Triple the tokens and it's 2.1e19. It's a direct cost, not just a quality issue.

![Byte fallback](images/byte-fallback.png)

When a character isn't in the vocabulary, byte-level tokenizers fall back to its raw UTF-8 bytes. One character can become several tokens.

Plain ASCII letters are usually in the vocabulary already. Accented Latin letters take 1-2 bytes. Chinese, Japanese and Korean characters take 3. An emoji takes 4, so it can cost up to 4 tokens.

If Japanese output looks garbled even though Japanese was in the training data, a likely cause is that the tokenizer splits it into bytes, so each character's meaning is spread across several pieces.

---

## Diagnosing and choosing

![Three tokenizer failures](images/tokenizer-failures.png)

When a model behaves oddly, the tokens are often the hidden cause.

**Some phrases fail:** check how they split. A common term in 5 or more pieces is hard to learn. **Non-English quality is worse:** compare tokens per character with English. A 2-3× penalty means a multilingual tokenizer is worth it. **Strange artifacts after deployment:** the training and serving tokenizers may differ. Version-lock the tokenizer, store it with the model checkpoint, and add a test that checks exact token IDs.

![Choosing a vocabulary size](images/choose-vocab.png)

Pick the vocabulary from the model's size and its users.

A small English-only model does well around 32K tokens. A large multilingual model can afford 100K or more. Heavy code or math use needs at least 50K, so common symbols and keywords get their own tokens. If embedding memory is tight, go smaller.

[Part 7](../07-bpe-vocab-sizing/README.md) shows how these vocabularies are built and how compression changes with size.

---

## Summary

- Tokenization is compression: fewer tokens means less compute per request.
- Embedding memory = vocab × width × bytes × 2. At width 4,096: 0.52 GB for 32K, 2.1 GB for 128K.
- A big vocabulary is cheap for big models and expensive for small ones.
- Text the tokenizer wasn't built for can cost 2-3× more tokens.
- Version-lock the tokenizer and test exact token IDs.

---

**Previous:** [Part 5: Rotary Position Embeddings](../05-rotary-position-embeddings/README.md) · **Next:** [Part 7: BPE Vocab Sizing](../07-bpe-vocab-sizing/README.md) · [All parts](../README.md)
