# Attention Patterns

Recognizable head patterns, and why where a head looks isn't the same as what it moves.

![Cover](images/cover.png)

*Track 6: Mechanistic Interpretability · Part 7 of 24 · [All parts](../README.md)*

---

## The big idea

Heads show recognizable patterns: previous token, first token, duplicate token, induction. But attention weight isn't information flow: a head can attend strongly to a tiny value. Heavy attention to the first token often means the head is idle.

---

## Looking at attention

![Common head patterns](images/patterns.png)

Plotting a head's attention pattern often reveals a recognizable job.

Some heads always look one token back. Some send most attention to the first token. Some look for earlier copies of the current token, and induction heads look at the token right after such a copy.

![Attention alone can mislead](images/not-enough.png)

A pattern shows where a head looks, not how much information it moves.

The output is attention weights times values. A head can attend strongly to a position whose value is tiny, moving almost nothing. Always weigh attention by the size of what's being moved, or test with interventions.

![Attention sinks](images/sink.png)

Many heads put a lot of attention on the first token.

Because softmax must sum to 1, a head with nothing useful to do needs somewhere harmless to put its weight. The first token often plays that role.

---

## Summary

- Patterns reveal jobs: previous token, duplicate, induction.
- Rows sum to 1, so idle heads park attention somewhere.
- Attention weight × value = what moves.
- Check with interventions, not just plots.

---

**Previous:** [Part 6: The Limits of Probing](../06-the-limits-of-probing/README.md) · **Next:** [Part 8: QK and OV Circuits](../08-qk-and-ov-circuits/README.md) · [All parts](../README.md)
