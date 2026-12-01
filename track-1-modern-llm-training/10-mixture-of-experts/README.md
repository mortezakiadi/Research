# Mixture of Experts

How routing each token to a few experts grows model capacity without growing compute per token.

![Cover](images/cover.png)

*Track 1: Modern LLM Training · Part 10 of 11 · [All parts](../README.md)*

---

## The big idea

A mixture-of-experts layer replaces one feed-forward block with many experts and a router that picks a few per token. You store all the experts but only run the chosen ones. The hard parts are keeping the load balanced and paying for the communication.

---

## How MoE works

![A mixture-of-experts layer](images/moe-layer.png)

In a dense model, every token uses every weight. A mixture-of-experts (MoE) layer swaps the single feed-forward block for several expert blocks and a small router.

The router is one linear layer that gives each expert a score for this token. The top 2 experts run, and their outputs are combined using the router's softmax weights. The other 6 do nothing for this token.

With 8 experts and top-2 routing, you store 8× the feed-forward weights but only run 2× the feed-forward compute per token.

![Mixtral 8x7B: stored vs used](images/mixtral-accounting.png)

Always look at two numbers for an MoE model: total parameters, which you must store, and active parameters, which you pay for per token.

Mistral AI reports that Mixtral 8x7B has 46.7B parameters in total but uses only 12.9B per token. That's about 28% of the weights working on any one token.

So it costs about the same per token as a 13B dense model, while having much more capacity to store knowledge. But all 46.7B parameters still have to sit in GPU memory.

![Three ways to route](images/three-routes.png)

The routing choice decides who picks, and how balanced the load is.

With **top-k** routing, each token picks its best k experts, usually 2. It's simple but needs a balancing loss. **Switch** routing is top-1: simpler, but more fragile. With **expert choice**, each expert picks the tokens it wants, so the load is perfectly balanced, but each expert ends up with a different number of tokens, which is hard to batch efficiently on GPUs.

That's why most production systems, Mixtral included, use top-k token choice.

---

## Keeping experts busy

![Expert collapse](images/expert-collapse.png)

Left alone, routing tends to collapse onto a few experts.

If one expert happens to be slightly better early on, the router sends it more tokens. It gets more updates and improves faster, so the router sends it even more. The other experts get few tokens and little gradient, and they stay weak.

The sign in monitoring is one or two experts handling over 80% of tokens while training loss stalls.

![The balancing loss](images/balancing-loss.png)

The standard fix adds a small extra loss that rewards even routing.

The loss is N times the sum over experts of fᵢ × pᵢ, where fᵢ is the share of tokens sent to expert i and pᵢ is the router's average probability for it. If routing is perfectly even, it equals exactly 1.0. Any imbalance pushes it higher, so the gradient nudges the router toward balance.

Its weight is usually small, around 0.01. If utilization looks like 45%, 30%, 8%, 5%, 4%, 3%, 3% and 2%, the spread is far too wide. Raise the weight toward 0.05.

![Capacity and dropped tokens](images/capacity-and-drops.png)

Each expert has a capacity: the most tokens it will take per batch. Tokens beyond that are dropped.

Capacity = tokens × k ÷ experts × capacity factor. With 1,024 tokens, top-2 and 8 experts at factor 1.0, that's 256. If one expert attracts 40% of the 2,048 routing choices, it's asked to take 819 and drops 563.

A dropped token skips the expert and only passes through the residual connection, so it loses that layer's contribution and its gradient. A factor of 1.25 is a common start. If more than 5-10% of tokens are dropped, raise it or strengthen the balancing loss.

---

## Systems cost

![All-to-all communication](images/all-to-all.png)

When experts live on different GPUs, every token has to travel to its expert's GPU and back. That's an all-to-all exchange.

Unlike the all-reduce used to sum gradients, the traffic pattern changes every batch, because it depends on the routing. Over NVLink inside one node it's fast. Across nodes over InfiniBand or Ethernet it can take a large share of the step.

If all-to-all takes more than about 30% of step time, keep experts inside one node, use larger batches so each message carries more tokens, or both.

![When MoE pays off](images/when-moe.png)

MoE trades simplicity for capacity per FLOP. It's worth it only in some settings.

MoE makes sense for very large target capacity, multi-GPU machines with fast links, workloads that span many domains or languages, and a team that can debug routing and communication. A dense model is the better choice for smaller sizes, single GPUs or slow networks, narrow tasks, and strict latency targets.

Experts do specialize a little, for example math tokens clustering in one or two experts, but most experts stay generalists. The model doesn't need clean specialization to benefit.

---

## Summary

- An MoE layer has many expert feed-forward blocks and a router that picks the top k per token.
- Total parameters cost memory. Active parameters cost compute. Mixtral: 46.7B vs 12.9B.
- Without a balancing loss, routing collapses onto a few experts.
- Capacity = tokens × k ÷ experts × factor. Overflowing tokens are dropped.
- All-to-all communication is the systems price. Keep experts on fast links.

---

**Previous:** [Part 9: Grouped Query Attention](../09-grouped-query-attention/README.md) · **Next:** [Part 11: Capstone: Design a 120M LLM](../11-capstone-design-a-120m-llm/README.md) · [All parts](../README.md)
