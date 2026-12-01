# Fitting Power Laws from Data

How to fit a scaling law on small runs, and how to tell how much to trust it.

![Cover](images/cover.png)

*Track 3: Scaling Laws and Compute · Part 2 of 23 · [All parts](../README.md)*

---

## The big idea

A power law is a straight line on log-log axes, so you can fit it by regression. The real question is how uncertain the exponent is, which depends on how many pilots you run and how wide a range of sizes they cover.

---

## Fitting the curve

![Power laws are lines in log space](images/log-log.png)

A power law becomes a straight line when you take the log of both axes. That makes fitting it simple.

The slope of the line is −α, the exponent. With a floor C in the law, you subtract the floor first or fit all three numbers directly with nonlinear least squares.

![How sure is the slope?](images/ci-width.png)

A fitted exponent is only as good as its error bars.

The standard error of the slope shrinks with more points, less noise, and a wider spread of model sizes. A 95% interval is roughly the estimate ± 1.96 standard errors. A few pilots over a narrow size range can leave the exponent so uncertain that predictions at 100× scale are meaningless.

![Spread the pilots](images/spread-out.png)

Good pilots are spread evenly on a log scale and cover as wide a range as the budget allows.

The biggest pilot has the most influence on where the line points, so it's worth spending a large share of the pilot budget there. Re-running a few sizes with new seeds tells you how noisy each point is.

---

## Summary

- A power law is a straight line in log-log space with slope −α.
- The exponent's error shrinks with more pilots, less noise and a wider size range.
- Spread pilots evenly in log space and make the largest one count.

---

**Previous:** [Part 1: The Scaling Hypothesis](../01-the-scaling-hypothesis/README.md) · **Next:** [Part 3: Uncertainty and Prediction Intervals](../03-uncertainty-and-prediction-intervals/README.md) · [All parts](../README.md)
