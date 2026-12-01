# Track 4: Post-Training and Alignment

Short guides, full of pictures, on post-training: SFT and its data, LoRA, reward models, policy gradients, PPO and GAE, KL penalties, DPO and its variants, Constitutional AI and RLAIF, scalable oversight, alignment evaluation and iteration after launch. Each part explains one idea in simple words.

| Part | Topic | What it covers |
|---|---|---|
| [1](01-why-post-training/README.md) | **Why Post-Training: The Gap Between Capable and Useful** | How base models fail, the SFT → reward model → RL pipeline, and the InstructGPT result |
| [2](02-data-formats-and-collection/README.md) | **Data Formats and Collection** | Three kinds of data, chat templates and their pitfalls, and loss masking |
| [3](03-sft-fundamentals/README.md) | **SFT Fundamentals** | What SFT optimizes, SFT vs pretraining settings, and three failure modes |
| [4](04-catastrophic-forgetting/README.md) | **Catastrophic Forgetting** | Causes of forgetting, lower LR, replay, EWC and LoRA, and before-and-after evals |
| [5](05-data-quality-for-sft/README.md) | **Data Quality for SFT** | The LIMA result, why inconsistent examples hurt, and filtering methods and their risks |
| [6](06-efficient-fine-tuning-lora-and-beyond/README.md) | **Efficient Fine-Tuning: LoRA and Beyond** | W + BA, training state for full vs LoRA vs QLoRA, and rank, α and layer choices |
| [7](07-reward-model-architecture/README.md) | **Reward Model Architecture** | The scalar-head architecture, turning reward gaps into preferences, and the training loss |
| [8](08-reward-model-training-dynamics/README.md) | **Reward Model Training Dynamics** | Why rewards are relative, the cost and quality of label sources, and training pitfalls |
| [9](09-evaluating-reward-models/README.md) | **Evaluating Reward Models** | Why accuracy misleads, calibration plots, and four stress tests |
| [10](10-policy-gradient-fundamentals/README.md) | **Policy Gradient Fundamentals** | REINFORCE, the variance problem and baselines, and the need for trust regions |
| [11](11-ppo-derivation-trust-regions-made-simple/README.md) | **PPO Derivation: Trust Regions Made Simple** | Reusing samples with ratios, the clipped surrogate objective, and the three-term PPO loss |
| [12](12-advantage-estimation-gae/README.md) | **Advantage Estimation: GAE** | Reward vs advantage, the bias-variance trade in estimators, and how GAE works for language models |
| [13](13-kl-penalty-and-reference-models/README.md) | **KL Penalty and Reference Models** | The KL-regularized objective, too-small and too-large β, and adaptive control |
| [14](14-practical-rlhf/README.md) | **Practical RLHF** | One RLHF iteration, starting hyperparameters, and the signals that reveal reward hacking |
| [15](15-dpo-derivation-the-closed-form-solution/README.md) | **DPO Derivation: The Closed-Form Solution** | Deriving DPO in three steps, the loss in words, and the models it needs |
| [16](16-dpo-vs-rlhf-tradeoffs-in-practice/README.md) | **DPO vs RLHF: Trade-offs in Practice** | Models, stability, data and quality compared, plus when to choose each |
| [17](17-the-preference-optimization-zoo/README.md) | **The Preference Optimization Zoo** | DPO, IPO, KTO, ORPO and SimPO compared, and matching method to problem |
| [18](18-constitutional-ai-anthropics-approach/README.md) | **Constitutional AI: Anthropic's Approach** | Critique-revise SFT, AI preferences for RL, principle design, and the limits of self-critique |
| [19](19-rlaif-ai-feedback-at-scale/README.md) | **RLAIF: AI Feedback at Scale** | AI-labelled preferences, human vs AI vs hybrid cost, and where AI judges go wrong |
| [20](20-scaling-oversight-beyond-human-feedback/README.md) | **Scaling Oversight: Beyond Human Feedback** | Why human feedback stops scaling, approaches to scalable oversight, and how errors compound |
| [21](21-alignment-evaluation-measuring-hhh/README.md) | **Alignment Evaluation: Measuring HHH** | Over-refusal vs over-compliance, a four-part eval suite, and the red-teaming loop |
| [22](22-iteration-and-deployment-the-alignment-feedback-loop/README.md) | **Iteration and Deployment: The Alignment Feedback Loop** | Collect-filter-prioritize-fix, patching vs retraining, and testing with real users |
| [23](23-capstone-part-1-full-pipeline-sft-to-dpo/README.md) | **Capstone Part 1: Full Pipeline, SFT to DPO** | Base → LoRA SFT → preference pairs → DPO → evaluation, memory, and stage checks |
| [24](24-capstone-part-2-evaluate-and-iterate/README.md) | **Capstone Part 2: Evaluate and Iterate** | Quantitative and qualitative evaluation, failure breakdowns, and one-change-at-a-time cycles |

All diagrams are original and live in each part's `images/` folder, with editable SVG versions in `images/src/`.

[Back to the series](../README.md)
