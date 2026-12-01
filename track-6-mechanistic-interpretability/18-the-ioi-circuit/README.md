# The IOI Circuit

How GPT-2 small picks the non-repeated name, traced to 26 heads in 7 groups.

![Cover](images/cover.png)

*Track 6: Mechanistic Interpretability · Part 18 of 24 · [All parts](../README.md)*

---

## The big idea

In 'Mary and John … John gave a drink to', GPT-2 small predicts Mary. Early heads spot the duplicate, S-inhibition heads suppress it, and name movers copy the other name. 26 heads in 7 groups, with backups.

---

## A circuit in GPT-2 small

![The IOI task](images/task.png)

The IOI task asks the model to complete a sentence with the name that wasn't repeated.

GPT-2 small does it reliably. Wang et al. (2022) traced how, finding 26 attention heads in 7 functional groups.

![The main steps](images/circuit.png)

The circuit works in a few stages.

Early heads detect that one name is duplicated. Middle heads, including induction heads, reinforce that signal. S-inhibition heads then send a 'don't copy this name' signal. Finally name-mover heads attend to the names and copy the one that wasn't inhibited. Backup name movers and negative heads refine the answer.

![What it shows](images/lessons.png)

IOI shows that models implement readable algorithms, and how hard finding them is.

Even this simple task used 26 heads, with backups that complicate ablation studies. The method, path patching with careful corruptions, became a template for later circuit work.

---

## Summary

- IOI: complete with the non-repeated name.
- Detect duplicate → inhibit it → move the other name.
- 26 heads in 7 functional groups.
- Backup heads complicate ablation studies.

---

**Previous:** [Part 17: Induction Heads](../17-induction-heads/README.md) · **Next:** [Part 19: Circuit Validation](../19-circuit-validation/README.md) · [All parts](../README.md)
