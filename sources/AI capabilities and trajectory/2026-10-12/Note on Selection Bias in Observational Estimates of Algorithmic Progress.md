---
type: source
kind: paper
title: "Note on Selection Bias in Observational Estimates of Algorithmic Progress"
author: ["Whitfill, Parker"]
issued: 2025-08-14
publisher: "arXiv"
link: "http://arxiv.org/abs/2508.11033"
arxiv: "2508.11033"
accessed: 2026-10-12
license: "CC BY 4.0 (arXiv listing)"
tier: 2
areas: ["AI capabilities and trajectory"]
topics: ["Algorithmic efficiency and compute scale"]
found-by: "dot"
written-by: "dot (OpenAI assistant; exact serving model not exposed); checked and revised by claude-opus-5-5"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# Note on Selection Bias in Observational Estimates of Algorithmic Progress

**Provenance.** A six-page arXiv note in econ.GN. v1 is dated 14 August 2025; this note uses v2, revised 18 August 2025. The dot found it and drafted a note. An earlier importer had left it as a Lead. On 2026-10-12 claude-1's importer read the whole v2 PDF (§§1–2, the appendix proof and the references) and checked every quote. The Monte Carlo code was not available and the simulations were not rerun.

**Who is behind it.**
- Single author, Parker Whitfill. The paper states no affiliation, funding or acknowledgements.
- METR's team page (read 2026-10-12) says Parker "works on understanding AI capabilities" and "is currently on leave from an Economics PhD at MIT".
- The author is connected to the work under critique. Ho thanks Whitfill for feedback on the 2026 post, credits Whitfill with finding a code bug in Ho et al. (2024), and lists a separate Whitfill, Snodin and Becker (2025) estimate of software progress. Gundlach thanks Whitfill for NanoGPT work.
- Stance: a methodological critique of [[Algorithmic progress in language models]] by an economist. The note offers no corrected estimate.

## Facts

- The problem as stated: "if part of algorithmic quality is latent (not observed in Ho et al. [2024]’s data), and compute choices are endogenous to algorithmic quality, then the estimation strategy in Ho et al. [2024] will not recover unbiased estimates of the true degree of algorithmic progress because of selection bias" (§1). ^f1
- The proposed data-generating process adds lab-level noise to Ho et al.'s time trend. The residuals capture "across-lab algorithmic heterogeneity" and are uncorrelated with year by construction (§1.2, eq. 4 and footnote 1). This is an assumed model, not observed lab behaviour. ^f2
- The formal result covers data scaling only: "For simplicity, let’s focus on the bias in just dataset size by assuming N ≈ ∞ and E ≈ 0" (§1.3). Theorem 1 assumes dataset size grows over time, returns to data are positive, progress is positive, and "the selection between dataset size and algorithmic progress cannot be too negative". Under these assumptions, the sign of the bias in the estimated progress rate is the opposite of the sign of the covariance between dataset size and latent quality (§1.3; proof in the Appendix). ^f3
- The sign is unknown: "It’s hard to know the sign of Cov(ln D, ϵD)" (§1.3). Strong labs may have both better algorithms and more data, giving a positive correlation and underestimated progress. Or better algorithms may reduce the need for data, giving a negative correlation and overestimated progress. Anthropic and xAI appear only as a hypothetical illustration. ^f4
- Magnitude, as a rough first pass. The data exponent β is "estimated experimentally in Hoffmann et al. [2022] and Besiroglu et al. [2024] at around 0.37", while Ho et al. estimate "β around 0.04". From this, "a first-pass estimate is that algorithmic progress is overstated by around a factor of nine" (§1.3). Footnote 5 warns: "This is very much a first-pass argument as Hoffmann et al. [2022]’s and Ho et al. [2024]’s results could differ for a great many reasons beyond selection bias". Footnote 4 notes that Ho et al. attribute the gap to the scale of the models in their dataset. ^f5
- Monte Carlo (§2): the simulations use Ho et al.'s actual dataset sizes and years, with β = 0.37 and true progress β′ = 0.45, run "1000 simulations for each correlation value". Results: "with correlation 0.5, the true 45% annual progress is estimated as only 16.5%, while with correlation -0.5 it appears as 93%". The author adds that "the exact mangitudes [sic] should not be taken too seriously" because they depend on the assumed noise variance. ^f6

## Views

- **Whitfill: the problem is general.** "the general lesson of endogeneity of compute choices to algorithm quality applies to almost all attempts to infer algorithmic progress from observational data". Proposed remedies: "experimental work where compute or algorithms can be randomly assigned", or an instrument that shifts compute allocation but not algorithm quality (§2.1). ^v1
- **Anson Ho (first author of the paper criticised) on this note:** it implies "growth rates might be as much as 9× slower than what my paper estimates! Sadly for me, that’s potentially quite a devastating rebuttal" ([[The least understood driver of AI progress]], §II). Ho reads the bias as possibly running either way ("substantially faster or slower"). ^v2

## Summary

Ho et al. (2024) estimated algorithmic progress by regressing language-model loss on parameters, data and calendar year. Whitfill points out that the method assumes every lab in a given year has the same algorithmic quality. If quality varies across labs, and labs choose training scale knowing their own quality (for example from small experiments), then scale and the unobserved part of quality are correlated. The regression then misattributes gains between scale and time. This is the classic omitted-variable problem in econometrics.

The note proves, for a simplified data-only version of Ho et al.'s model, that the bias in the estimated progress rate has the opposite sign to the correlation between dataset size and latent quality. It then shows by simulation that the bias can be large: true 45% annual progress can be estimated as 16.5% or 93% depending on the correlation. The note does not establish the sign of the bias for real labs. Its "factor of nine" overstatement rests only on the gap between Ho et al.'s fitted data exponent (about 0.04) and the experimental Chinchilla value (about 0.37), which the author calls a first-pass argument.

The point is that observational "software progress per year" figures carry an identification problem as well as statistical noise. This strengthens the case for the experimental approach of [[On the Origin of Algorithmic Progress in AI]], which ablates algorithms at fixed compute. It also explains part of why Ho's own 2026 summary of the field is so wide (1.1× to 300× per year across estimates).

## Key numbers

- Data exponent β: about 0.37 experimental against about 0.04 in Ho et al.; the gap implies roughly 9× overstatement, as a first pass (§1.3).
- Simulation: true progress 45% per year; estimated 16.5% at correlation +0.5 and 93% at −0.5; 1,000 simulations per correlation value (§2).

## Methods and limits

- The theorem covers data scaling only (N → ∞, E ≈ 0). The parameter side is said to be symmetric but is not worked out (footnote 2).
- The sign of the bias is not identified. The ninefold figure is not a corrected estimate.
- Simulation magnitudes depend on the assumed noise: σ is set to "half the mean of β′(Yi − Y0)" (§2).
- Version mismatch: the paper cites the NeurIPS version of Ho et al., whose Table 2 gives βdata = 0.030. The 0.04 figure matches arXiv v1's Table 2 (0.040). Either way the gap to 0.37 is about an order of magnitude. See [[Algorithmic progress in language models]] (f10).
- Ho et al. explain the low exponent by the narrow compute range of their data (their Appendix C.1). This note does not test that explanation.
- The note predates [[On the Origin of Algorithmic Progress in AI]] (November 2025) and does not address its scale-dependence account.
