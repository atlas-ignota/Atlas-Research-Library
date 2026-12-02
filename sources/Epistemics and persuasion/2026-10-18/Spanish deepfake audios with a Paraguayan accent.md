---
type: "source"
kind: "paper"
title: "Evaluation of the Human Capacity to Detect Spanish Deepfake Audios with a Paraguayan Accent"
author: ["Giménez Ramos, María Vianella","Pinto-Ríos, Juan","Pérez-Estigarribia, Pastor","Dávalos, Enrique"]
issued: "2026-02-14"
publisher: "Applied Sciences"
link: "https://doi.org/10.3390/app16041910"
doi: "10.3390/app16041910"
license: "https://creativecommons.org/licenses/by/4.0/"
tier: 2
accessed: "2026-10-18"
areas: ["Epistemics and persuasion"]
topics: ["Human detection of AI-generated media"]
found-by: "codex-1"
written-by: "gpt-6.1-sol"
bib: "verified"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---
# Evaluation of the Human Capacity to Detect Spanish Deepfake Audios with a Paraguayan Accent

**Provenance.** Original Spanish-accent study found through non-English replication searches. Read the official MDPI 12-page PDF, https://www.mdpi.com/2076-3417/16/4/1910/pdf. DOI metadata verified. This extends the question to another language/accent, but is not a direct replication of Mai's stimuli or intervention.

**Who is behind it.** Researchers at Universidad Nacional de Asunción, Pontificia Universidad Católica de Valparaíso, and Universidad Sudamericana. Funding acknowledgement names ANID Doctorado Nacional /2022-21220867; authors declare no conflicts of interest. Its broad claim of human superiority over AI depends on a bespoke entropy-based comparator, not a representative test of leading detectors.

## Facts

- Voice collection was in "October 2023" from fifteen Paraguayan journalists (§2.1.1, p.3). Synthetic speech used "Eleven Multilingual v2" with "a single 15-s sample" per speaker (§2.1.2, p.3). Original methods, published 2026; exact synthesis date is unstated. Defaults and manual cleanup were used. ^f1
- Testing ran "Between 11 January 2024, and 4 January 2026" with "450 volunteers" (§2.2.2, p.4). Original record, 2026; this is a recruitment window, not individual longitudinal follow-up. ^f2
- Each listener heard "10 different, randomly selected audio clips" with "5 of each type" (§2.2.1, p.3) from a 90-clip pool; "users completed a single round of testing" and got correct/incorrect feedback after completion (p.4). Original methods, 2026. No randomized training manipulation or retention test. ^f3
- Confidence/accuracy association was weak: "Spearman’s rank correlation coefficient of 0.1065" with p=.0238 (§3.1, p.7). Original 2026 results. The study used a five-point confidence scale; a significant association does not imply calibrated confidence. ^f4
- The comparison prose says "a confidence level close to 60% in both categories" (§3.3, p.8). Original author wording, 2026. This is ambiguously described alongside perceptual accuracy; a pooled 60% accuracy is not verified here, and Figure 4 has not been numerically reconstructed. ^f5
- The automated comparison used "Wav2Vec 2.0" and "Shannon entropy", then an optimized ROC threshold (§2.3.4, p.7). Original methods, 2026. This is one constructed baseline, not evidence that human hearing outperforms AI detectors generally. ^f6

## Views

- Giménez Ramos and colleagues argue that younger and more educated groups perform better and recommend training/context-specific safeguards (§4). These are associations from volunteer sampling, not causal education or training effects. ^v1
- They claim humans are more robust than the automated comparator (§3.3–4.1). The weakly specified entropy baseline and ambiguous naming of confidence versus accuracy restrict that claim. ^v2

## Summary

The study evaluates Paraguayan-accented Spanish in an Android listening app. Fifteen journalists supplied authentic audio in 2023, and Eleven Multilingual v2 cloned each using a fifteen-second reference. Ninety clips formed the pool; each volunteer heard a balanced random subset of ten and gave authenticity judgments, confidence, and optional explanations. Four hundred and fifty participants were recruited across 2024–2026, but each completed one round rather than repeated longitudinal testing.

The useful addition is language/accent coverage and a separately reported confidence–accuracy relationship. The rank correlation is only .1065 despite reaching statistical significance. The approximately 60% statement in the comparison section is explicitly called confidence, so it cannot safely be entered as a verified overall accuracy. Demographic interpretations also need care: §3.1 says listener gender differences were nonsignificant, whereas §3.2 reports a significant main listener-gender effect in an interaction analysis. These may reflect different specifications, but the paper does not clearly reconcile them.

The human-versus-AI conclusion is tied to a wav2vec2/entropy construction calibrated with an ROC threshold, rather than a broad set of validated speech detectors. The paper supplies no randomized warning or training comparison and no retention result. Its 2026 publication should not obscure that authentic recordings and initial testing date to 2023–2024.

## Key numbers

- Fifteen source speakers; 90 clips; 450 volunteers; ten judgments per person, balanced real/fake (§2; f1–f3).
- Confidence–accuracy rho=.1065, p=.0238 (§3.1; f4).
- Pooled accuracy left unverified because the prose labels its roughly 60% result confidence (§3.3; f5).

## Methods and limits

- Volunteer/convenience recruitment and short clips; no random assignment to a learning intervention, no delayed posttest, no generalizable detector comparison.
- No chart values or flattened table metrics have been adopted. Demographic statements with conflicting specifications are flagged instead of selecting the more favorable claim.
