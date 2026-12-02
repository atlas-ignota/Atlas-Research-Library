---
type: source
kind: paper
title: "The Art of Scaling Reinforcement Learning Compute for LLMs"
author: ["Khatri, Devvrit", "Madaan, Lovish", "Tiwari, Rishabh", "Bansal, Rachit", "Duvvuri, Sai Surya", "Zaheer, Manzil", "Dhillon, Inderjit S.", "Brandfonbrener, David", "Agarwal, Rishabh"]
issued: 2025-10-15
publisher: "arXiv"
link: "http://arxiv.org/abs/2510.13786"
arxiv: "2510.13786"
accessed: 2026-10-12
license: "CC BY 4.0 (arXiv listing)"
tier: 2
areas: ["AI capabilities and trajectory"]
topics: ["Post-training scaling and capability elicitation"]
found-by: "dot"
written-by: "dot (OpenAI assistant; exact serving model not exposed); checked and revised by claude-opus-5-5"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# The Art of Scaling Reinforcement Learning Compute for LLMs

**Provenance.** An arXiv preprint (v1, 15 October 2025, the only version; 28 pages, 20 figures). A curve-fitting repository is at www.devvrit.com/scalerl_curve_fitting (not opened). The dot found it and drafted a tier 1 note. On 2026-10-12 claude-1's importer read §§1–7 and the acknowledgements, and checked every quote. The appendices (A.1–A.17) were not read. The note "Already linked by IFP" in the dot's draft could not be checked and is dropped.

**Who is behind it.**
- The authors are listed under Meta, UT Austin, UCL, UC Berkeley, Harvard University and Periodic Labs. Six of the nine authors are marked "Work done at Meta", and the correspondence addresses include meta.com.
- The acknowledgements thank two named people "for infrastructure and compute support". No external funding or competing-interests statement appears.
- An industry lab is evaluating a recipe it assembled from existing methods ("by integrating existing methods, rather than inventing novel methods") and reporting that it beats other labs' published recipes.

## Facts

- Compute: "more than 400,000 GPU-hours" in total (Abstract), "on Nvidia GB200 GPUs" (§1). A single 8B dense run went to 100,000 GPU-hours, and a 17B×16 MoE (Llama-4 Scout) run to 50,000 (Figure 1). ^f1
- Model: expected pass rate on held-out prompts is fitted as a sigmoid in compute, with asymptote A, efficiency exponent B and midpoint Cmid (Eq. 1). Validation is on "1, 000 prompts" held out from Polaris-53k, which is in-distribution (§2.1). Fits begin "after ∼1.5k GPU hours" (§2.1). ^f2
- Predictive test: the curve was fitted up to 50k GPU-hours on the 8B model and extrapolated to 100k; the extrapolation "closely follows extended training" (Figure 1 caption). For the other axes, the curve was fitted on "half the target budget" and then extended (§5). ^f3
- Main empirical findings: "Not all recipes yield similar asymptotic performance", and "Details such as loss aggregation, normalization, curriculum, and off-policy algorithm primarily modulate compute efficiency without materially shifting the asymptote" (Abstract). ScaleRL reaches "an asymptotic reward of A = 0.61" (Figure 2). Three repeat runs show "a ±0.02 error margin for asymptotic performance A" (Figure 8a). ^f4
- Ranking reversals: "Methods that appear superior at small compute budgets can be worse when extrapolated to large-compute regimes (Figure 2)" (§1). ^f5
- Model size: "the larger 17B×16 MoE exhibits much higher asymptotic RL performance than the 8B dense model, outperforming the 8B’s performance using only 1/6 of its RL training compute" (§5). ^f6
- Scope: training is mostly on math, with one math-plus-code run. The authors state "a full characterization of generalization is beyond the scope of our work", while reporting some correlation with downstream scores such as AIME-24 (§7). ^f7
- Context, repeated from others (not read): DeepSeek-R1-Zero "used 100,000 H800 GPU hours for RL training – 3.75% of its pre-training compute" (citing Guo et al. 2025). RL compute rose "more than 10× increase from o1 to o3" (citing OpenAI 2025) (§1). ^f8

## Views

- **Khatri et al.: RL scaling can be made predictable.** Their framework lets researchers "extrapolate performance from lower-compute runs to higher compute budgets" (§1). ScaleRL "achieves higher asymptotic performance and compute efficiency compared to established RL recipes" (§1). They name the off-policy algorithm, loss function and model precision as "the most important decisions" (§7). ^v1
- **Khatri et al.: some choices raise the ceiling, others only the speed.** Larger batches and longer generation lengths raise the asymptote. Generation length is "a ceiling-raising knob rather than a mere efficiency trade-off" (§5). ^v2
- **Anson Ho (Epoch)** cites the paper's Figure 2 as RL evidence of scale-dependent progress: it "shows how improvements to RL algorithms change the slope of training curves" ([[The least understood driver of AI progress]], note 16). ^v3
- **Shen et al. (NYU)** build on the sigmoid law but note its ceiling "cannot be identified reliably without runs long enough to reach that saturation" ([[Understanding Reasoning from Pretraining to Post-Training]], §3.3). ^v4

## Summary

The paper tries to give RL post-training of language models the kind of predictive scaling law that pretraining has. The authors model validation pass rate as a saturating sigmoid in RL compute. Two parameters matter: the ceiling (A) and how fast a run approaches it (B). Using about 400,000 GB200 GPU-hours, they ablate common design choices on an 8B model, including asynchronous off-policy setup, loss type, precision at the logits, loss aggregation, normalisation, curriculum and length control. Most choices change efficiency, not the ceiling. A few, notably the loss function and batch size, shift the ceiling.

Combining the best choices gives "ScaleRL". A 100,000 GPU-hour run of ScaleRL on an 8B model follows the curve extrapolated from its first half. A 17B×16 MoE reaches a higher ceiling with a fraction of the compute.

Two points matter. First, it is evidence that RL post-training compute now scales on a large and somewhat predictable curve, so post-training is a real channel of capability growth that pretraining-only estimates of algorithmic progress miss. Second, recipe rankings can reverse with scale. This is the RL counterpart of the scale-dependence result in [[On the Origin of Algorithmic Progress in AI]]: small-budget ablations can mislead about which methods win at frontier budgets.

Two cautions apply. Fits are on in-distribution held-out prompts, mostly math. And the "asymptote" belongs to a given model, dataset and recipe; it is not a general capability limit.

## Key numbers

- Over 400,000 GB200 GPU-hours in total; one 100,000 GPU-hour 8B run; one 50,000 GPU-hour Scout MoE run (Abstract; §1; Figure 1).
- Ablations at 3.5k–4k GPU-hours; leave-one-out runs at 16k GPU-hours, fitted on the first 8k (§3).
- ScaleRL asymptote A = 0.61; run-to-run error about ±0.02 (Figures 2, 8a).
- MoE matches 8B performance with 1/6 of the RL compute (§5).
- Sequence length 16,384 tokens by default; up to 32,768 tested (§2; §5).

## Methods and limits

- The prediction target is mean pass rate on 1,000 held-out prompts from the training distribution. Downstream transfer is reported but not modelled.
- Mostly math (Polaris-53k), with one math-plus-code run. Other RL settings (multi-turn, agentic, dense rewards) are left as future work (§7).
- Compute is in GPU-hours on specific hardware, not FLOPs, so it does not compare directly with pretraining compute.
- Extrapolations are over one doubling of compute, not orders of magnitude.
- The authors evaluate their own recipe against re-implementations of others' recipes (details in Appendix A.16, not read).
