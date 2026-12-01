# Uncertainty and Prediction Intervals

Why a scaling prediction needs error bars, and how far you can safely extrapolate.

![Cover](images/cover.png)

*Track 3: Scaling Laws and Compute · Part 3 of 23 · [All parts](../README.md)*

---

## The big idea

A scaling-law prediction without error bars can't support a decision. The prediction interval, which includes one run's own noise, is the one that matters, and it widens fast beyond about 10× your largest pilot.

---

## Error bars for predictions

![Confidence vs prediction intervals](images/ci-vs-pi.png)

A confidence interval says how well you know the curve. A prediction interval says where one actual run will land.

The prediction interval adds the noise of a single run on top of the uncertainty in the curve. When you're planning one big training run, the prediction interval is the one that matters.

![The 10× rule](images/ten-x-rule.png)

Error bars grow quickly the further you go beyond your largest pilot.

The (x₀ − x̄)² term in both intervals grows with the distance from the centre of your data. A common rule is not to extrapolate more than about 10× past your largest pilot. Going from 6.7B to 70B is about that. From 350M to 70B it's 200×, and the interval is too wide to plan on.

![Check the big run early](images/checkpoints.png)

Treat the prediction as a hypothesis you test as the run goes.

Predict the loss at several points during the main run, then compare. If the run falls outside the prediction interval early, stop and find out why before spending the rest of the budget. Bootstrapping, refitting on resampled pilots, is a simple way to get the intervals.

---

## Summary

- Confidence intervals bound the curve. Prediction intervals bound one run.
- Plan big runs with prediction intervals.
- Don't extrapolate more than about 10× past the largest pilot.
- Check the main run against the prediction early and often.

---

**Previous:** [Part 2: Fitting Power Laws from Data](../02-fitting-power-laws-from-data/README.md) · **Next:** [Part 4: Kaplan et al.: The Original Scaling Laws](../04-kaplan-et-al-the-original-scaling-laws/README.md) · [All parts](../README.md)
