# Budget Planning: Allocating Limited Compute

How to split a fixed budget between pilots, tuning, the main run and a reserve.

![Cover](images/cover.png)

*Track 3: Scaling Laws and Compute · Part 9 of 23 · [All parts](../README.md)*

---

## The big idea

Spend 20-30% learning (pilots and tuning), 60-75% on the main run and keep about 10% in reserve. Check the main run against its prediction at milestones, and stop early if it's far off.

---

## Splitting a budget

![A starting split](images/budget-split.png)

A fixed budget has to cover pilots, tuning, the main run and a reserve.

A practical starting point: 10-15% for pilot runs that test data and infrastructure, 10-15% for hyperparameter search at medium scale, 60-75% for the main run, and about 10% held back for restarts and fixes.

![Stopping early](images/early-stop.png)

Set checkpoints in the budget where you compare the run to the prediction.

If the loss is well outside the predicted range at 10-30% of the budget, stopping and diagnosing is usually cheaper than finishing a run that will miss its target.

![From budget to model size](images/optimal-from-budget.png)

Once the main-run budget is set, the compute-optimal size follows.

With C = 120N², a 1e23-FLOP main run suggests about 29B parameters on 577B tokens. Adjust toward a smaller model if serving cost matters.

---

## Summary

- Start with 10-15% pilots, 10-15% tuning, 60-75% main run, ~10% reserve.
- Compare the main run to its prediction at milestones.
- Stop early if it's far outside the interval.
- C = 120N² gives the compute-optimal size from the main-run budget.

---

**Previous:** [Part 8: Cost Modeling: From FLOPs to Dollars](../08-cost-modeling-from-flops-to-dollars/README.md) · **Next:** [Part 10: Data-Constrained Scaling](../10-data-constrained-scaling/README.md) · [All parts](../README.md)
