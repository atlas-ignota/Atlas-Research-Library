---
type: source
kind: paper
title: "Validity and reliability of a method to estimate the potential harm of medication errors by considering both the likelihood and degree of harm"
author: ["Al Atassi, Rached", "Chan, Wing Shun", "Jurjonaite, Zivile", "Kahsay, Rahel", "Samson, Emily", "Jones, Matthew D"]
issued: 2024-12-21
publisher: "International Journal of Pharmacy Practice"
link: "https://doi.org/10.1093/ijpp/riae074"
doi: "10.1093/ijpp/riae074"
license: "CC BY 4.0"
accessed: 2026-10-15
tier: 1
areas: ["AI security and control"]
topics: ["Incident report fields and coding reliability"]
found-by: "codex-2"
written-by: "gpt-6 (Codex)"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# Potential medication harm — likelihood and severity

**Provenance.** Read original open-access article via [publisher minimal HTML](https://oup.silverchair-cdn.com/article-minimal/7930270), including methods, Tables 3–5 and discussion. DOI helper verified metadata. Online December 21, 2024; issue 33(1):81–87 in 2025, the same work. Full text: Potential medication harm likelihood and severity - Al Atassi 2024 - Full text.

**Who is behind it.** University of Bath researchers and clinical collaborators developing/evaluating their own tool. University funding; authors state the funder had no design/analysis/publication role and declare no conflicts.

## Facts

- Thirty judges, ten each doctors/nurses/pharmacists registered for at least five years, assessed 50 errors; 28 repeated ten cases. They were recruited through "A convenience sample of judges" from professional networks, November 2021–February 2022 (Participants; Results). Original study, published 2024. ^f1
- The risk tool required probabilities across five potential-harm levels: estimates must have "summed to 100%" (Development). A weighted score was normalized to 0–10 and compared with the simpler Dean–Barber scale. Original design, as of publication. ^f2
- Single-rater generalizability coefficients in model 2 were "0.64 (Dean and Barber scale) and 0.62 (risk score)" (G studies; Table 3). Original fitted variance-component result, not literal 64%/62% exact category agreement, despite the authors' percentage-agreement shorthand. ^f3
- Table 5 projects both tools at 0.82 for three judges from one profession and 0.93 for three judges spanning all three professions. The text specifies "at least three judges from one profession" for >0.8 (D studies). Original model-based projection; not an independently replicated panel experiment. ^f4
- Fifty-case scores were highly correlated between tools, R²=0.99, and 15 cases with known outcomes separated by harm group (Validity; Figure 1). The authors warn that both tools were completed "concurrently" and Dean–Barber was always first (Discussion). Original 2024 study; outcomes were selected from literature, not prospective outcomes of the sampled clinicians. ^f5

## Views

- Al Atassi and colleagues conclude that explicit probability distributions did not improve reliability, validity, feasibility or acceptability over Dean–Barber (Discussion/Conclusions). They suggest the established tool may be preferred because it has more evidence and simpler analysis; future potential-harm wording and empirically valued severity weights could help. No formal confidence rating. ^v1

## Summary

This is a direct test of the intuition that potential-harm ratings become more reproducible when likelihood is explicit. Instead of asking for a single worst or most likely harm, the new tool lets a judge distribute probability across five outcomes. That is conceptually close to judging an AI near miss with several credible harm pathways.

The added structure was workable but did not outperform a simpler severity scale. Both tools showed substantial between-judge variation, and both became more reliable when ratings were averaged. The authors used generalizability theory to estimate variance attributable to cases, judges, profession and occasion, then projected the precision of different panel compositions.

The 0.82 and 0.93 figures concern reliability of a panel's mean numerical score. They do not show that three people independently choose the same severity bin, that a numerical probability is calibrated, or that the most severe counterfactual is correct. A compact could use multiple independent judgments without claiming their agreement validates the underlying risk model.

## Key numbers

- 30 judges ×50 cases; 28 judges repeated ten; 15 cases had known outcomes (Methods/Results; ^f1, ^f5).
- Model 2 single rater: 0.62 risk tool, 0.64 comparator; three same-profession judges: 0.82 both; three professions: 0.93 both (Tables 3, 5; ^f3–^f4).
- Twenty-nine of 1,500 initial probability distributions did not sum to 100%; rescaled in analysis (Feasibility). This is arithmetic completion, not calibration.

## Methods and limits

- Convenience sample; only ten judges per profession; 14 legacy cases updated for current practice. Most cases concerned secondary care.
- Fixed order and paired same-session scoring can inflate cross-tool correlation.
- Severity weights assume equal steps across ordinal harm levels; authors identify this as needing empirical work.
- Panel coefficients are projections from the same fitted data. Published outcome vignettes do not establish probabilistic calibration on unseen near misses.
