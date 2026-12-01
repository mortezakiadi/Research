# Track 3: Scaling Laws and Compute

Short guides, full of pictures, on predicting quality and cost at scale: fitting power laws with honest error bars, Kaplan vs Chinchilla, 6ND and dollars, data limits and repetition, inference-optimal training, test-time compute, quantization, emergence, and new domains. Each part explains one idea in simple words.

| Part | Topic | What it covers |
|---|---|---|
| [1](01-the-scaling-hypothesis/README.md) | **The Scaling Hypothesis** | Before and after scaling laws, the smooth loss curve, and the compute equation |
| [2](02-fitting-power-laws-from-data/README.md) | **Fitting Power Laws from Data** | Why log-log, uncertainty in α, and how to spread pilots |
| [3](03-uncertainty-and-prediction-intervals/README.md) | **Uncertainty and Prediction Intervals** | Confidence vs prediction intervals, the 10× extrapolation rule, and validating during the main run |
| [4](04-kaplan-et-al-the-original-scaling-laws/README.md) | **Kaplan et al.: The Original Scaling Laws** | Kaplan's N ∝ C^0.73 split, the fitted exponents, and the setup that shaped the result |
| [5](05-hoffmann-chinchilla-the-revision/README.md) | **Hoffmann / Chinchilla: The Revision** | N and D both ∝ √C, the IsoFLOP method, and GPT-3, Gopher and Chinchilla compared |
| [6](06-kaplan-vs-hoffmann-the-full-comparison/README.md) | **Kaplan vs Hoffmann: The Full Comparison** | Kaplan vs Hoffmann compared, and four situations where neither split is right |
| [7](07-flops-estimation-the-6nd-rule/README.md) | **FLOPs Estimation: The 6ND Rule** | Deriving 6ND, converting to GPU-hours, and three corrections |
| [8](08-cost-modeling-from-flops-to-dollars/README.md) | **Cost Modeling: From FLOPs to Dollars** | From GPU-hours to dollars, costs beyond the final run, and cloud vs on-premises |
| [9](09-budget-planning-allocating-limited-compute/README.md) | **Budget Planning: Allocating Limited Compute** | Pilot, tuning, main and reserve shares, early-stopping checks, and compute-optimal size from a budget |
| [10](10-data-constrained-scaling/README.md) | **Data-Constrained Scaling** | Two regimes, the value of repeated epochs, and what to do when data is short |
| [11](11-epoch-degradation-the-cost-of-repetition/README.md) | **Epoch Degradation: The Cost of Repetition** | How the value of each epoch falls, reporting unique tokens, and a planning check |
| [12](12-data-quality-vs-quantity/README.md) | **Data Quality vs Quantity** | Why quality wins, a deduplication and filtering pipeline, and where data work pays off |
| [13](13-training-vs-inference-cost/README.md) | **Training vs Inference Cost** | Training vs inference cost, when serving overtakes training, and the inputs that matter |
| [14](14-inference-optimal-training/README.md) | **Inference-Optimal Training** | Inference-optimal objectives, tokens per parameter in Llama models, and the limits of shrinking |
| [15](15-test-time-compute-inference-scaling-laws/README.md) | **Test-Time Compute: Inference Scaling Laws** | Two places to spend compute, best-of-N with a verifier, and choosing between them |
| [16](16-quantization-scaling-laws/README.md) | **Quantization Scaling Laws** | Weight memory by precision, the quality knee near 4 bits, and choosing model size under a memory budget |
| [17](17-emergent-capabilities-the-claim/README.md) | **Emergent Capabilities: The Claim** | The emergence claim, the classic plot, and the measurement choices that made it persuasive |
| [18](18-debunking-emergence-the-reality/README.md) | **Debunking Emergence: The Reality** | Why multi-step tasks look sudden, re-scoring with continuous metrics, and checking a claim |
| [19](19-multimodal-scaling-laws/README.md) | **Multimodal Scaling Laws** | Text vs image scaling, three ways to build a vision-language model, and what transfers |
| [20](20-beyond-text-scaling-new-domains/README.md) | **Beyond Text: Scaling New Domains** | Exponents by domain, fitting a law for a new domain, and splitting tokens across domains |
| [21](21-capstone-part-1-design-a-training-plan/README.md) | **Capstone Part 1: Design a Training Plan** | The planning flow, three ways to split one budget, and planned responses to problems |
| [22](22-capstone-part-2-analyze-a-real-paper/README.md) | **Capstone Part 2: Analyze a Real Paper** | Classifying scaling papers and a five-question critical-reading checklist |
| [23](23-capstone-part-3-build-a-cost-estimator/README.md) | **Capstone Part 3: Build a Cost Estimator** | The estimator chain, three worked runs, and which inputs move the answer most |

All diagrams are original and live in each part's `images/` folder, with editable SVG versions in `images/src/`.

[Back to the series](../README.md)
