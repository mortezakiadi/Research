# Circuit Validation

How to test a proposed circuit for faithfulness, completeness and minimality.

![Cover](images/cover.png)

*Track 6: Mechanistic Interpretability · Part 19 of 24 · [All parts](../README.md)*

---

## The big idea

A circuit should reproduce the behaviour on its own, leave nothing important out, and contain nothing unnecessary. The strongest test is whether it predicts behaviour on new and adversarial inputs.

---

## Is the circuit real?

![Three criteria](images/criteria.png)

A proposed circuit should be checked on three criteria.

Faithfulness: running only the circuit, with everything else ablated, should reproduce the behaviour. Completeness: there shouldn't be important parts outside it. Minimality: every part in it should matter.

![Run the circuit alone](images/circuit-only.png)

Test faithfulness by ablating everything outside the circuit.

If the circuit alone keeps most of the full model's performance, it's faithful. Then remove its parts one at a time to check minimality, and look for parts outside it that matter to check completeness.

![Make predictions](images/predict.png)

The strongest test is whether the explanation predicts something new.

If the circuit is right, you should be able to predict behaviour on new prompts, design inputs that fool the model in predictable ways, and forecast what an edit will do. Claims like 'head X copies the indirect object' may turn out to be 'head X copies whichever name is most active'.

---

## Summary

- Faithful: the circuit alone reproduces the behaviour.
- Complete: nothing important outside it.
- Minimal: every part matters.
- Best test: predict new and adversarial cases.

---

**Previous:** [Part 18: The IOI Circuit](../18-the-ioi-circuit/README.md) · **Next:** [Part 20: What Interpretability Can't Tell You](../20-what-interpretability-cant-tell-you/README.md) · [All parts](../README.md)
