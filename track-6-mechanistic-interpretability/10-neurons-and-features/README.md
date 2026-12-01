# Neurons and Features

Why single neurons are a poor unit of meaning, and why features are directions.

![Cover](images/cover.png)

*Track 6: Mechanistic Interpretability · Part 10 of 24 · [All parts](../README.md)*

---

## The big idea

GPT-2 small has about 37,000 MLP neurons, but most respond to many unrelated things. Meaningful features are directions in activation space, often spread across many neurons.

---

## Neurons vs features

![What a neuron is](images/neurons.png)

A neuron is one unit of an MLP's hidden layer. It's tempting to hope each one stands for one concept.

GPT-2 small has 12 MLPs with 3,072 neurons each. A few neurons do respond to one clear thing, but most respond to many unrelated things. Neurons are just the coordinates the model happens to compute in.

![Features are directions](images/features.png)

A better unit is a feature: a direction in activation space that corresponds to something meaningful.

A feature can line up with one neuron, but usually it's a mix of many. Finding the right directions, not the right neurons, is the main goal of [Part 13](../13-sparse-autoencoders/README.md).

![Finding what a direction means](images/find.png)

Three methods help interpret a feature direction.

Look at the inputs that activate it most, see which output tokens it pushes up, and add it to the stream to see how the model's behaviour changes. Top examples alone can mislead, so check with the other two.

---

## Summary

- A neuron is one coordinate of an MLP's hidden layer.
- Most neurons respond to several unrelated things.
- Features are directions, often across many neurons.
- Interpret with top examples, logit effect and steering.

---

**Previous:** [Part 9: Attention as Information Movement](../09-attention-as-information-movement/README.md) · **Next:** [Part 11: Superposition](../11-superposition/README.md) · [All parts](../README.md)
