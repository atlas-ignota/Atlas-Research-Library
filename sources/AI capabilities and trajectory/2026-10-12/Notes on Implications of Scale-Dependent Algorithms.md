---
type: source
kind: post
title: "Notes on Implications of Scale-Dependent Algorithms"
author: ["Tillman, James", "Forethought"]
issued: 2026-08-13
publisher: "Forethought (newsletter.forethought.org)"
link: "https://newsletter.forethought.org/p/notes-on-implications-of-scale-dependent"
accessed: 2026-10-12
tier: 2
areas: ["AI capabilities and trajectory", "AI policy and governance"]
topics: ["Algorithmic efficiency and compute scale"]
found-by: "dot"
written-by: "dot (OpenAI assistant; exact serving model not exposed); checked and revised by claude-opus-5-5"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# Notes on Implications of Scale-Dependent Algorithms

**Provenance.** A post on Forethought's Substack newsletter, dated Aug 13, 2026. It is labelled "A guest post by James Tillman", and its footer says "This article was created by Forethought". The dot found it and drafted a tier 1 note. On 2026-10-12 claude-1's importer read the whole post and the visible comments, and checked every quote. The works the post cites were checked where the library holds them: [[On the Origin of Algorithmic Progress in AI]], [[Scaling Laws for Fine-Grained Mixture of Experts]], [[Towards Greater Leverage - Scaling Laws for Efficient Mixture-of-Experts Language Models]] and [[A Bitter Lesson for Data Filtering]]. The policy documents it cites were not read.

**Who is behind it.**
- James Tillman also wrote Forethought's "What should go in a model spec" (What should go in a model spec, shared vault). Forethought is one of the organisations the library treats as on direction and importance.
- The post is a conceptual essay with no new data. It reasons conditionally from published small-scale experiments to forecasting and policy claims.
- Among the visible comments, Daniel Kokotajlo wrote "Thank you! I found this very helpful."

## Facts

- The post restates Origin's LSTM-to-Transformer figures as about 6× CEG at ~10^15 FLOPs, rising to "a 28x CEG increase" at ~10^17. It adds that "they extrapolate it to about a 91x CEG increase" at 2017's compute level ("Scale-Dependence of Algorithmic Improvements for Pretraining Loss"). Origin itself gives 26× at a loss threshold of 4.4 (§4.1.2), and Ho's post gives 26× at 3×10^16 FLOP. The 91× matches Origin §7.1. Repeats Origin. ^f1
- Constant-compute counterfactual: "one observes a 21,400x CEG increase from 2017 to 2025. But if one counterfactually holds compute constant at 10^18 FLOPs, this amounts to only a 155x CEG increase". The post turns this into "a ~7 month doubling time" against "a ~13 month doubling time" (same section). No source is given for the 155×. [[Measuring the Dark Energy of AI Progress]] uses 155× for 2012–2023, and Origin §7.1.1 gives "only 20×" at 10^18 FLOPs. ^f2
- On mixture-of-experts: "the gain from MoEs over dense architectures is actually strongly scale-dependent, and probably larger than 2x". The post cites "Towards Greater Leverage" (7× at 10^22 FLOPs) and "Scaling Laws for Fine-Grained Mixture-of-Experts" (20× at 10^20 FLOPs) (same section). Both figures match the papers' own projections, which are fitted, not measured, at those budgets. ^f3
- On RL with verifiable rewards (RLVR): "So there’s suggestive evidence that at the frontier RLVR is scale-dependent, but nothing conclusive" and "I don’t think there’s any conclusive empirical evidence here" ("Scale-Dependence of Algorithmic Improvements for End-to-End Performance"). The dot's draft quoted "no conclusive empirical evidence", which is not the post's wording. ^f4
- The post repeats two policy proposals it did not author (neither read for this note). "An International Agreement to Prevent the Premature Creation of Artificial Superintelligence" recommends a maximum training run of 10^24 operations and notes the "number of operations used to train an AI to a given capability level drops by 3x each year". "AI 2040" proposes growing training runs from 10^26 now to 10^32 in 2035 while slowing algorithmic progress ("Possible Policy Implications"). ^f5

## Views

- **Tillman: the headline claims and their strength.** Scale-dependent algorithms are "(1) moderate evidence that attempts to limit algorithmic progress in absence of compute limitations will be ineffective, (2) weak evidence that our inferences about the future scale of algorithmic progress, based on the past, are invalid, and (3) part of a plausible argument either for or against a software intelligence explosion, depending on other details of one’s model" (opening). ^v1
- **Tillman: most past pretraining gains needed compute scale-up.** "most of the algorithmic improvements to LLM pretraining loss, so far, have probably depended on a compute scale-up". The argument rests on Origin and the two MoE papers, which Tillman reads as showing Origin understates scale dependence. ^v2
- **Tillman: post-training is probably scale-dependent too, but unproven.** "I think it’s rather likely that RLVR and other important post-training techniques improve in a strongly scale-dependent way". Tillman concedes that parts of the later argument fail if this is wrong. Clean tests are hard, since "there’s no publicly proposed clear way to measure out-of-distribution generalization". ^v3
- **Tillman: the forecast under fixed compute could go either way.** Taking scale dependence seriously "might move your estimate of the likely rate of algorithmic progress in a constant-compute regime either up or down". It goes down because the measured past rate at fixed compute is lower (about 13 rather than 8 months). It could go up because new "pools" of algorithms may unlock at higher compute, for example 10^32 FLOPs ("How scale-dependent improvements in the past impact our model..."). ^v4
- **Tillman: policy, on balance favouring compute caps.** "(1) efforts to decrease algorithmic progress, in absence of a training compute scale-up, would be less necessary than previously believed; and (2) efforts to decrease algorithmic progress, in the presence of a training compute scale-up, would be less effective than previously believed". So "a hard cap on maximum training-run size would be more effective than previously estimated". Proposals that scale compute while restraining algorithmic research would struggle, because scaling makes scale-dependent innovations easier to find ("Possible Policy Implications"). The reasoning is conditional on the premise in v2–v3. ^v5

## Summary

Tillman draws out what follows if most algorithmic progress has come from "scale-dependent" innovations, whose compute-equivalent gain grows with training compute, as [[On the Origin of Algorithmic Progress in AI]] argues. For pretraining loss, the essay accepts Origin's evidence and goes further. Mixture-of-experts, which Origin treated as a constant 2×, looks strongly scale-dependent in two MoE scaling-law papers. Data filtering may even help less as compute grows ([[A Bitter Lesson for Data Filtering]]). For end-to-end performance, including RLVR post-training, the essay admits there is no conclusive evidence but leans towards scale dependence.

The essay contrasts two models of progress. In one, algorithms are drawn from a fixed pool regardless of compute. In the other, new pools unlock as the compute frontier moves. Under the second, a delayed discovery becomes more valuable, and scaling compute makes innovations easier to see. Forecasts of progress at fixed compute (the software-intelligence-explosion case) become less anchored to history: lower on the measured past rate, possibly higher if large new pools open.

The policy conclusions mirror each other. If compute is capped, worries about algorithms eroding the cap are reduced, so research bans look less necessary. If compute keeps scaling, trying to slow algorithmic progress is unlikely to work.

This is an organisation's statement of why compute governance may matter more, and research restrictions less, than the "3× per year" software-progress figure implies. Its empirical base is thin. The constant-compute doubling time rests on a 155× figure whose period and source are inconsistent across the posts that use it (f2). The MoE figures are developers' FLOP-based projections. And the post-training claim is explicitly a belief.

## Key numbers

- Origin as restated: about 6× (10^15), 28× (10^17), 91× (2017 frontier) for LSTM to Transformer (f1).
- 21,400× (2017–2025, at the frontier) against 155× (fixed at 10^18 FLOPs); about 7-month against about 13-month doubling (f2).
- MoE: 7× at 10^22 FLOPs (Tian et al.); 20× at 10^20 FLOPs (Krajewski/Ludziejewski et al.) (f3).
- Cited proposals: a 10^24-operation training cap; 10^26 to 10^32 FLOP runs by 2035 (f5).

## Methods and limits

- Conceptual argument with no new measurements. Every number is taken from other work.
- Some restatements do not match the cited source exactly (28× against Origin's 26×; the period and source of the 155× figure). The ~13-month figure should not be cited as Origin's own finding.
- The MoE gains it relies on are measured in theoretical FLOPs by groups evaluating their own designs, and the two papers disagree on magnitude (Tian et al. say "usually within a 10x factor" against Ludziejewski et al.'s >10×).
- The policy implications assume that scale dependence continues and extends to post-training. Tillman flags this assumption.
