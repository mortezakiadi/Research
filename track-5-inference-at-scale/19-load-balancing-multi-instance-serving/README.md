# Load Balancing: Multi-Instance Serving

How to route requests across replicas while keeping prefix caches useful and load even.

![Cover](images/cover.png)

*Track 5: Inference at Scale · Part 19 of 24 · [All parts](../README.md)*

---

## The big idea

Routing across replicas balances load against cache reuse. Prefix-aware routing raises hit rates; consistent hashing keeps them when replicas change. Cap affinity so hot prefixes don't overload one replica.

---

## Many copies of the model

![Routing policies](images/policies.png)

With several copies of a model, a router decides which one handles each request.

Round robin is simple but ignores how big each request is. Least-loaded routing balances real work. Prefix-aware routing sends requests with the same prefix to the same replica so its cache is reused, at the risk of overloading that replica.

![Consistent hashing](images/consistent.png)

Consistent hashing keeps most requests on the same replica when you add or remove one.

With plain hash-mod-N routing, going from 4 to 5 replicas moves about 80% of prefixes, throwing away their caches. Consistent hashing moves only about 1 ÷ N of them, around 20%.

![Hot prefixes](images/hot.png)

Cache affinity and load balance pull against each other.

A popular prefix can overload the one replica that owns it. Routers usually prefer the replica with the cache but send requests elsewhere when it's above a load threshold, or replicate the hottest prefixes.

---

## Summary

- Least-loaded routing balances real work.
- Prefix-aware routing reuses caches.
- Consistent hashing moves only ~1 ÷ N of prefixes when scaling.
- Bound affinity so hot prefixes spill over.

---

**Previous:** [Part 18: Pipeline Serving: When TP Doesn't Scale](../18-pipeline-serving-when-tp-doesnt-scale/README.md) · **Next:** [Part 20: Cost Modeling: The Business of Serving](../20-cost-modeling-the-business-of-serving/README.md) · [All parts](../README.md)
