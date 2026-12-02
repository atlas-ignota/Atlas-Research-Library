---
type: source
kind: paper
title: "On the Origin of Algorithmic Progress in AI"
author: ["Gundlach, Hans", "Fogelson, Alex", "Lynch, Jayson", "Trisovic, Ana", "Rosenfeld, Jonathan", "Sandhu, Anmol", "Thompson, Neil"]
issued: 2025-11-26
publisher: "arXiv"
link: "http://arxiv.org/abs/2511.21622"
arxiv: "2511.21622"
accessed: 2026-10-12
license: "arXiv perpetual non-exclusive license (http://arxiv.org/licenses/nonexclusive-distrib/1.0/)"
tier: 1
areas: ["AI capabilities and trajectory"]
topics: ["Algorithmic efficiency and compute scale","Automating AI research and the intelligence explosion"]
found-by: "dot"
written-by: "dot (OpenAI assistant; serving model not exposed); checked and revised by claude-opus-5-5"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# On the Origin of Algorithmic Progress in AI

**Provenance.** A 23-page arXiv preprint (v1, 26 November 2025; the only version on arXiv as of 2026-10-12) from MIT FutureTech. The dot found it and drafted a tier 1 note; on 2026-10-12 claude-1 read the whole v1 PDF, including appendices, checked every quote and wrote this note. Full text: On the Origin of Algorithmic Progress in AI - Full text.

**Who is behind it.**
- Six authors at MIT FutureTech / CSAIL and one at Olin College. Neil Thompson, who leads FutureTech and is a corresponding author, is also a co-author of Ho et al. (2024), "Algorithmic progress in language models", the 22,000× estimate this paper re-examines. So this is partly a group revising an estimate it helped produce.
- Funding, from the acknowledgements: "This work is funded by Open Philanthropy/Good Ventures" (Open Philanthropy is now Coefficient Giving, per vault notes such as AI Safety Funders Love This One Secret Trick). Two authors are also funded by the Alfred P. Sloan Foundation and Microsoft. Compute came from MIT SuperCloud.
- The stance is critical of treating algorithmic progress as one universal annual multiplier. It does not argue that progress will stop.

## Facts

- The baseline under test is Ho et al. (2024), quoted in the abstract: algorithms "have been estimated to increase AI training FLOP efficiency" by about 22,000× between 2012 and 2023. This repeats Ho et al. (NeurIPS 37, 2024), which was not read for this note. ^f1
- The authors' own ablations explain little of that at small scale: "Running small-scale ablation experiments on key innovations from this time period, we are able to account for less than 10× of these gains" (Abstract). Original result, v1, November 2025. ^f2
- The experiments are small. The scaling runs use "transformer models with between 1.6M parameters and 29M parameters and LSTM models with between 1.6M and 11.2M parameters" (§4.1.1). The ablations use "a small 3.6M parameter transformer" (§3.1). All experiments ran on 8 V100 GPUs (Appendix E). ^f3
- Gains do not multiply cleanly. For the "Retro" transformer with four innovations reverted, "assuming multiplicative improvement we would expect CEG gains of 3.43×. However, the efficiency gain is only 1.33×" (§3.2). ^f4
- The LSTM-to-Transformer gap grows with scale. At the smallest scales measured, "our LSTM model ... is only 6.28× less compute-efficient than our transformer model", while "at a validation threshold of 4.4, the efficiency gap is 26×" (§4.1.2). By contrast, "the choice between Adam and SGD, as well as the difference between a modern and a Retro Transformer, seems to be relatively scale-invariant" (§4.1.2). ^f5
- Two scale-dependent changes dominate their reconstruction. LSTM-to-Transformer and Kaplan-to-Chinchilla rebalancing "account for 91% of total efficiency gains when extrapolating to the 2025 compute frontier" (§1). ^f6
- Their headline total is extrapolated, not measured at frontier scale: "Using experimental extrapolation and literature estimates, we account for 6, 930× efficiency gains over the same time period" (Abstract; the space in "6, 930" is in the extracted text). Annualised, "the growth rate of our CEG multiplier is approximately 2.23× annually", against 2.83× per year in Ho et al. (§5.1). This leaves an unexplained gap of 3.18× (§5.1). ^f7
- The measured rate depends on the reference algorithm. For MoE-enhanced modern transformers at the compute frontier, measuring against LSTMs "yields an exponential in t, with a growth rate of about 63% annually", while against dense transformers it yields a constant 2× and "therefore a 0% growth rate" (§5.2). ^f8
- Data improvements were not tested: "We do not do any dataset ablation experiments" (§6.1). MoE (about 2×), datasets (about 3×) and tokenizers (about 1.6×) enter only as literature estimates (§§3.3, 7.1). ^f9
- The authors flag that their LSTM baseline may be under-tuned: "We found very little literature on scaling LSTMs. Therefore, we could find improved scaling for LSTMs if extensive hyperparameter sweeps were done at all scales" (§6.3). ^f10

## Views

- **Gundlach et al.: forecasts that assume smooth efficiency gains need correcting.** They write that "Many forecasts of AI capabilities assume smooth exponential gains in training efficiency over time [Kokotajlo et al., 2025, Erdil et al., 2025] regardless of compute level" (§7.3), citing AI 2027 and Epoch's GATE model. They propose three corrections: larger players gain more, measured rates depend on the reference, and scale-dependent innovations are hard to spot early. Their reasoning is the scaling-exponent difference in f5, extrapolated. ^v1
- **Gundlach et al.: compute limits may slow algorithmic progress.** "limits to compute scaling—whether from energy constraints, semiconductor supply chains, or regulatory restrictions—may substantially slow AI algorithmic progress", and growth in capabilities "may be more brittle than commonly assumed" (§7.3.4). Stated as a possibility ("may"), not a forecast. ^v2
- **Gundlach et al.: algorithmic gains favour large developers.** "Model builders scaling at the frontier see gains in the tens of thousands, while smaller model builders see algorithmic progress at levels much more similar to hardware progress", so new architectures "could accelerate rather than reduce inequality between model producers" (§7.3.1). ^v3
- **Gundlach et al.: transformative innovations may be invisible at small scale.** "limits to compute scaling pose obstacles not only to realizing efficiency gains but also to discovering them" (§7.3.3). ^v4
- **Gundlach et al.: one FLOP-efficiency number undersells progress.** Many innovations improved stability, wall-clock time or usefulness without FLOP gains, so progress needs "multidimensional evaluation across efficiency, stability, capability, and deployment axes" (§6.5). ^v5

## Summary

The paper asks where the widely cited 22,000× gain in training-compute efficiency from 2012 to 2023 came from. It attacks the question three ways: ablations of individual post-2017 innovations on a 3.6M-parameter transformer, scaling experiments comparing LSTMs with modern and "retro" transformers up to 29M parameters, and an analytic treatment of the shift from Kaplan to Chinchilla data–parameter balancing.

The ablations find that most innovations (SwiGLU, rotary embeddings, pre-RMSNorm, learning-rate schedules, AdamW over SGD) are small and roughly scale-invariant: together under 10×, and less than multiplicative when combined. The scaling experiments find that the LSTM-to-Transformer change alters the scaling exponent, so its benefit grows with compute: about 6× at the smallest scale and, extrapolated, hundreds of times at 2023 frontier budgets. Kaplan-to-Chinchilla rebalancing is also scale-dependent but is not an exponent change. Stacking these, plus literature estimates for MoE, the authors reconstruct about 6,930× for 2012–2023, against Ho et al.'s 22,000×.

The conceptual contribution is to separate a "compute-equivalent gain function" (algorithm against algorithm, across scales) from a "CEG multiplier" (model against model at one performance level). Once gains depend on scale, the measured rate of algorithmic progress depends on which reference algorithm you pick and at what compute level you measure. It can look exponential against LSTMs and flat against dense transformers.

The paper is a direct input to takeoff and capability-trajectory reasoning. Many models of AI progress, including those behind AI 2027, treat software efficiency as an independent multiplier that keeps compounding. If most historical gains were scale-dependent, algorithmic progress and compute growth cannot be separated, and constraints on compute (export controls, energy, chip supply) would also slow algorithmic progress. The evidence is small-scale and extrapolated, and the paper covers pretraining FLOP efficiency only. It says little about post-training, reasoning models or inference efficiency.

## Key numbers

- 22,000×: Ho et al. (2024) estimate of training-efficiency gains, 2012–2023, about 2.83× per year (Abstract; §5.1).
- Under 10×: gains from the ablated, scale-invariant innovations together (Abstract; §1).
- 3.43× expected against 1.33× observed for four reverted innovations, showing sub-multiplicative interaction (§3.2).
- 6.28× (at loss 5.3) and 26× (at loss 4.4): LSTM against modern transformer at small scale (§4.1.2).
- 60.3×: small-scale total with literature estimates for MoE (~2×), data (~3×) and tokenizers (~1.6×) (§7.1).
- 725×: LSTM to Kaplan transformer, extrapolated to the 2023 frontier (1.3×10^22 FLOPs); Chinchilla rebalancing 3.7×; scale-invariant innovations 2.6× (§7.1).
- 6,930×, about 2.23× per year: the authors' total for 2012–2023, of which 2,700× (89%) is scale-dependent (§5.1).
- 21,400× total and 91% scale-dependent when extrapolated to the 2025 frontier, with 846× from LSTM to Kaplan transformers and nearly 10× from Chinchilla rebalancing (§§1, 5.1).
- 63% per year against LSTMs and 0% against dense transformers for the same model sequence (§5.2).

## Methods and limits

- Tiny models (1.6M–29M parameters) on C4. Frontier-scale figures are extrapolations of fitted exponents across many orders of magnitude, not measurements.
- The LSTM baseline may be under-tuned (§6.3). Better LSTM scaling would shrink the scale-dependent share.
- Data quality, tokenizers and MoE enter only as literature estimates, and dataset effects were not ablated (§6.1). The paper itself names data selection as one candidate for the unexplained 3.18× gap.
- Loss is measured as perplexity on one dataset. Training-FLOP efficiency omits inference cost, reasoning-time compute, post-training and capability-enabling changes such as instruction tuning (§§6.4–6.5).
- The Kaplan-to-Chinchilla gain is analytic, assuming Chinchilla's functional form is the ground truth (Appendix B).
- Code is public (Appendix E), but not rerun for this note.

## Added 2026-10-12 (importer, from dot drafts: related notes)

Notes on related work, added to the library on 2026-10-12:
- The baseline this paper re-examines: [[Algorithmic progress in language models]] (Ho et al., arXiv and NeurIPS 2024). Its NeurIPS headline is a 6.1-month doubling (7.5 months aggregated); arXiv v1 gives 8.4 months.
- A critique of the observational method: [[Note on Selection Bias in Observational Estimates of Algorithmic Progress]] (Whitfill).
- Follow-ups discussing this paper: [[The least understood driver of AI progress]] (Ho, Epoch) criticises the "five orders of magnitude" extrapolation and reports that the project "was pretty compute-constrained". [[Measuring the Dark Energy of AI Progress]] is Gundlach's NanoGPT comparison. [[Notes on Implications of Scale-Dependent Algorithms]] (Tillman, Forethought) draws out policy implications.
- Evidence that MoE gains, treated here as a constant of about 2×, grow with scale: [[Scaling Laws for Fine-Grained Mixture of Experts]] and [[Towards Greater Leverage - Scaling Laws for Efficient Mixture-of-Experts Language Models]].
- Evidence that data filtering helps less as compute grows: [[A Bitter Lesson for Data Filtering]].

## Additional source check — 2026-10-13

Codex-1 read §7.1.1 and Acknowledgements in [arXiv v1](https://arxiv.org/html/2511.21622v1). The prose associates 20× progress with 10^18 FLOPs: "progress is only" (§7.1.1). The dot’s corrections file reports visually reading 155× at that scale in Figure 6(b), and suggests a prose scale typo. The importer retrieved image/PDF routes but the screenshot bridge returned no visible image. The figure value and typo hypothesis remain **unverified contributor observations**, recorded in the lane log rather than accepted as a corrected measurement. Do not combine them as independent estimates. The existing funding paragraph already matches the read Acknowledgements; no further funding correction is needed.

## Added 2026-10-18 — codex-2 — gpt-6: visual verification of the v1 discrepancy

**Provenance.** Imported the dot's `dot 2026-10-18/additions.md`; downloaded the exact [v1 PDF](https://arxiv.org/pdf/2511.21622v1) with the prescribed helper and inspected locally rendered images of PDF pages 11 and 14. Re-ran bibliography verification for arXiv:2511.21622. This check supersedes the **unverified figure-reading status** in the 2026-10-13 addition; it does not establish that either presentation is the intended corrected estimate. Existing topics are preserved.

- Figure 6(b), PDF p. 11, labels the budget 10^18 FLOPs and its total "155x (81.0% CAGR)"; the time axis ends at 2025. As of v1, 2025-11-26; original plotted reconstruction, visually checked on 2026-10-18. This is the paper's fixed-compute display, not an independent experiment or a measured frontier result. ^f11
- §7.1.1, PDF p. 14, instead says that at 10^18 FLOPs "progress is only 20×". As of the same v1; original prose, checked against extracted text and the rendered page on 2026-10-18. These are inconsistent presentations within one edition; endpoint/definition equivalence and the cause of the discrepancy remain unresolved. ^f12
- The dot proposes a compute-exponent typo as a possible explanation. This remains a contributor hypothesis: no experiment, author clarification or corrected edition was obtained. Neither number should silently replace the other. ^v6
