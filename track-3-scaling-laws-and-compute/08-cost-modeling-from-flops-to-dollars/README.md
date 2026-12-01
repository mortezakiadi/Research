# Cost Modeling: From FLOPs to Dollars

How to turn a FLOP count into a budget, and the costs that estimates usually miss.

![Cover](images/cover.png)

*Track 3: Scaling Laws and Compute · Part 8 of 23 · [All parts](../README.md)*

---

## The big idea

Training cost is GPU-hours times price, and GPU-hours come from FLOPs and MFU. Pilots, failures, storage and low utilization add a lot on top, so plan a 20-30% contingency.

---

## Dollars

![Compute cost](images/compute-cost.png)

Multiply GPU-hours by the hourly price to get the compute bill.

At about 29,461 H100-hours, the 7B run costs roughly $59K at $2 an hour and $118K at $4. Check current prices before planning; they move a lot.

![What the estimate leaves out](images/hidden-costs.png)

The final run is only part of the cost.

Failed runs, pilots, hyperparameter searches, storage and networking add up. A 20-30% contingency is a common rule. MFU is the most sensitive input: dropping from 40% to 30% raises the bill by a third.

![Rent or buy](images/cloud-vs-own.png)

Owning hardware only wins if you keep it busy.

Real utilization is often 50-70% once you count debugging and idle time. Ownership pays off for large, steady workloads over several years. Otherwise renting is usually the safer choice.

---

## Summary

- Cost = GPU-hours × price. GPU-hours depend heavily on MFU.
- Add pilots, failed runs, storage and networking.
- Plan 20-30% contingency.
- Owning GPUs only pays off at high, steady utilization.

---

**Previous:** [Part 7: FLOPs Estimation: The 6ND Rule](../07-flops-estimation-the-6nd-rule/README.md) · **Next:** [Part 9: Budget Planning: Allocating Limited Compute](../09-budget-planning-allocating-limited-compute/README.md) · [All parts](../README.md)
