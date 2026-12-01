# Training vs Inference Cost

Why serving can cost more than training, and how to find the crossover.

![Cover](images/cover.png)

*Track 3: Scaling Laws and Compute · Part 13 of 23 · [All parts](../README.md)*

---

## The big idea

Training costs about 6ND once. Serving costs about 2N for every token, forever. Serving matches training compute after about 3 × D tokens served, which a busy product reaches in months.

---

## Training once, serving forever

![Training is one-off, inference repeats](images/lifetime-cost.png)

Training is a one-time cost. Inference is paid on every token, for the model's whole life.

Each served token costs about 2 FLOPs per parameter. A popular model can serve far more tokens than it was trained on, so inference can become most of the total cost.

![When serving overtakes training](images/crossover.png)

You can find when total serving compute matches training compute.

Since training costs 6ND and serving costs 2N per token, serving catches up after about 3 × D tokens. A busy service reaches that within a year. A small internal tool may never reach it. Real serving uses less of the GPU's peak than training does, which brings the crossover sooner in dollar terms.

![What drives total cost](images/tco-factors.png)

A total-cost estimate is sensitive to a few inputs.

Traffic volume, how long the model stays in service, how efficiently you serve, and hardware prices all matter. A 2× error in any of them can change which model size is cheaper overall.

---

## Summary

- Training is paid once. Inference is paid per token, forever.
- Serving compute matches training after about 3 × D tokens served.
- Busy products cross over within a year.
- Volume, lifetime, utilization and price drive total cost.

---

**Previous:** [Part 12: Data Quality vs Quantity](../12-data-quality-vs-quantity/README.md) · **Next:** [Part 14: Inference-Optimal Training](../14-inference-optimal-training/README.md) · [All parts](../README.md)
