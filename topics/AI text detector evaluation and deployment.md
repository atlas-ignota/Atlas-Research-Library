---
type: topic
title: "AI text detector evaluation and deployment"
areas: ["Epistemics and persuasion"]
updated: 2026-10-19
written-by: "gpt-6"
organized-by: "codex-1"
status: unreviewed
standing: noncanonical
---

# AI text detector evaluation and deployment

**Scope.** Empirical AI-text detector tests, graded editing detection, corpus/threshold/version dependence, rewriting and language-background effects, and documented institutional deployment or disabling decisions. Neighbours: [[Fake online reviews regulation and detection]], [[AI-assisted peer review and scientific judgment]], [[Scientific publishing integrity and correction]] and [[LLM output watermarks, spoofing and removal]].

**Read this first.** These are attributed readings of existing library source notes, including the parallel reading summaries reviewed by this organizer. Original publications were not reopened here; their source notes preserve edition, reading scope, verification status and uncertainty.

## Overview

- **Detector rates depend on corpus, threshold and product snapshot.** The 2025 six-genre comparison shows strong untouched-text performance under fitted thresholds, while RAID’s January 2024 snapshots expose attack-specific failures at a calibrated 5% human false-positive rate. [Jabarian and Imas 2025 f1-f6](../sources/Epistemics%20and%20persuasion/2026-10-19/Artificial%20Writing%20and%20Automated%20Detection%20-%20Jabarian%20and%20Imas%202025.md) [Dugan et al. 2024 f1-f6](../sources/Epistemics%20and%20persuasion/2026-10-19/RAID%20-%20Shared%20benchmark%20for%20robust%20AI%20text%20detection.md)
- **Rewriting changes the task.** Epoch’s June 2026 tools miss more author imitations than simple generations; the corrected long-document study also distinguishes score-band and AI-share classification from binary authorship detection. [Lee/Epoch 2026 f1-f7](../sources/Epistemics%20and%20persuasion/2026-10-19/Epoch%20AI%20-%20Independent%20detector%20test%20with%20author%20imitation.md) [Van Vlasselaer et al. 2026 f1-f4, ft-c1-20261019-vlass-f1](../sources/Epistemics%20and%20persuasion/2026-10-19/Who%20wrote%20this%20-%20AI%20detection%20tools%20in%20higher%20education%202026.md)
- **Historical language-background bias is a bounded finding.** Liang and colleagues’ seven March 2023 detectors average 61.3% false positives on 91 selected TOEFL essays, with unmatched comparison texts and no test of Turnitin or Pangram. [Liang et al. 2023 f1-f5](../sources/Epistemics%20and%20persuasion/2026-10-19/GPT%20detectors%20are%20biased%20against%20non-native%20English%20writers.md)
- **Several universities publicly disabled an AI-detection feature.** Curtin, UCT, Vanderbilt and Waterloo document their own decisions, while retaining different evidence and rationales; announcements and internal examples do not supply representative independent accuracy benchmarks. [Curtin 2025 f1-f2](../sources/Epistemics%20and%20persuasion/2026-10-19/Curtin%20disables%20Turnitin%20AI%20detection%20-%20January%202026.md) [UCT 2025 f1, v1](../sources/Epistemics%20and%20persuasion/2026-10-19/UCT%20discontinues%20Turnitin%20AI%20Score%20-%20October%202025.md) [Vanderbilt 2023 f1-f3](../sources/Epistemics%20and%20persuasion/2026-10-19/Vanderbilt%20disables%20Turnitin%20AI%20detector%20-%20August%202023.md) [Waterloo f1-f2](../sources/Epistemics%20and%20persuasion/2026-10-19/Waterloo%20discontinues%20Turnitin%20AI%20detection%20-%20September%202025.md)

## Facts

### Corpus, thresholds and historical snapshots

- Jabarian and Imas compare four 2025 generators against the same 1,992 historical human passages across six genres: fitted genre/product thresholds give low errors, but a raw 0.5 cutoff changes results sharply, including Originality's 37.33% false negatives for Opus 4; short-text and StealthGPT tests are separate conditions ([Jabarian and Imas 2025 f1-f6](../sources/Epistemics%20and%20persuasion/2026-10-19/Artificial%20Writing%20and%20Automated%20Detection%20-%20Jabarian%20and%20Imas%202025.md)).
- Walters's June-July 2023 test of 42 human composition papers and 84 GPT-3.5/4 literature reviews finds Turnitin zero incorrect or uncertain results and Originality zero false positives/negatives plus two uncertain human results, while GPTZero has rounded 2%/5% FPR/FNR and nineteen uncertain cases; interface truncation and historical versions limit transfer ([Walters 2023 f1-f3](../sources/Epistemics%20and%20persuasion/2026-10-19/Comparison%20of%2016%20AI%20text%20detectors%20-%20Walters%202023.md)).
- RAID expands 509,014 generations and 14,971 human documents across eleven models, eight domains and eleven attacks; at calibrated 5% human FPR its January 2024 Originality snapshot detects 85.0% of unmodified generations but 9.3% after homoglyphs, while GPTZero changes 66.5% to 66.2%. Expanded texts reuse documents and these snapshots establish no current-product rate ([Dugan et al. 2024 f1-f6](../sources/Epistemics%20and%20persuasion/2026-10-19/RAID%20-%20Shared%20benchmark%20for%20robust%20AI%20text%20detection.md)).
- Van Vlasselaer and colleagues compare four constructed groups of forty long documents; the corrected fully generated condition uses o3-based Deep Research. Table 4 puts 28/40 GPTZero outputs in its lowest 0-20 score band and gives Pangram 65.0% strict/97.5% inclusive accuracy, classifications that differ from a shared binary vendor threshold; the corrected table reading also resolves Humanised Turnitin's 50.0% strict versus 52.5% inclusive figures ([Van Vlasselaer et al. 2026 f1-f4, ft-c1-20261019-vlass-f1, ft-c1-20261019-vlass-f2](../sources/Epistemics%20and%20persuasion/2026-10-19/Who%20wrote%20this%20-%20AI%20detection%20tools%20in%20higher%20education%202026.md)).

### Institutional deployment and disabling

- Curtin announced September 4, 2025 that Turnitin AI detection would be disabled across all campuses and study periods from January 1, 2026, while ordinary text matching stayed active; its trust-and-clarity rationale supplies no measured detector error rate ([Curtin 2025 f1-f2, v1](../sources/Epistemics%20and%20persuasion/2026-10-19/Curtin%20disables%20Turnitin%20AI%20detection%20-%20January%202026.md)).
- UCT's July 15, 2025 announcement says its committee discontinued Turnitin's AI Score effective October 1, citing false-positive/negative concerns and student trust/fairness without publishing its own test protocol or error rates ([Collier-Reed/UCT 2025 f1, v1](../sources/Epistemics%20and%20persuasion/2026-10-19/UCT%20discontinues%20Turnitin%20AI%20Score%20-%20October%202025.md)).
- Vanderbilt's August 16, 2023 guidance announces disabling Turnitin AI detection after testing and consultation; its roughly 750-paper example applies Turnitin's claimed 1% launch FPR to 75,000 prior submissions and is hypothetical, not observed false accusations. Opacity, bias and privacy are its stated concerns ([Vanderbilt 2023 f1-f3, v1](../sources/Epistemics%20and%20persuasion/2026-10-19/Vanderbilt%20disables%20Turnitin%20AI%20detector%20-%20August%202023.md)).
- Waterloo discontinues Turnitin AI detection from September 2025 and reports multiple internal instances of human text receiving a 100%-AI score, but publishes no sample denominator, version or ground-truth protocol; the 100% score is not a false-positive rate ([Waterloo f1-f2, v1](../sources/Epistemics%20and%20persuasion/2026-10-19/Waterloo%20discontinues%20Turnitin%20AI%20detection%20-%20September%202025.md)).

### Rewriting, editing and distribution shift

- EditLens targets the magnitude of AI editing rather than authorship attribution, reporting 94.7% binary and 90.4% ternary F1 on a synthetic corpus split 60k/6k/2.4k; these are not conference-review false-positive rates or validation of the ICLR scan ([Thai et al. 2025 f1-f3](../sources/Epistemics%20and%20persuasion/2026-10-19/EditLens%20-%20Quantifying%20AI%20editing.md)).
- Epoch AI's June 2026 snapshot tests 495 roughly 500-word historical human passages and 297 generated passages per condition: Pangram/GPTZero flag none of the human texts, but miss 10.10%/10.77% of author imitations under the clean-AI-only rule; Originality flags 3.84% of human texts and misses 17.85% of imitations. Zero observed false positives has a nonzero uncertainty bound, and mixed-label rescoring changes imitation results ([Lee/Epoch 2026 f1-f6](../sources/Epistemics%20and%20persuasion/2026-10-19/Epoch%20AI%20-%20Independent%20detector%20test%20with%20author%20imitation.md)).
- Liang and colleagues' March 2023 seven-detector comparison finds a journal-reported mean 61.3% false positives on 91 selected TOEFL essays versus much lower flags on 88 eighth-grade essays; 97.8% means flagged by at least one detector, not one product's FPR. This small unmatched historical study excludes Turnitin and Pangram ([Liang et al. 2023 f1-f5](../sources/Epistemics%20and%20persuasion/2026-10-19/GPT%20detectors%20are%20biased%20against%20non-native%20English%20writers.md)).
- Weber-Wulff and colleagues' 54-case 2023 study finds Turnitin flags 0/18 human/translated cases and misses 0/18 untouched generations, 4/9 edited and 6/9 paraphrased generations under its partial-output-inclusive FPR/FNR rules; GPT Zero's respective aggregate rates differ, with 9/18 human flags and 3/36 generated misses. Small groups, unequal lengths and historical tests limit extrapolation ([Weber-Wulff et al. 2023 f1-f5](../sources/Epistemics%20and%20persuasion/2026-10-19/Testing%20of%20detection%20tools%20for%20AI-generated%20text%20-%20Weber-Wulff%202023.md)).

## Views

## Contradictions

## Key numbers

Numerical claims retain their units, cohorts, periods and status in the source-specific bullets.

## Open questions

## Gaps

- No common independent current-version test covers all intended languages, lengths, editing workflows and product operating thresholds.
- University announcements mostly lack internal test denominators, versions and ground-truth procedures; disciplinary or educational outcomes after disabling are not measured here.
- Zero observed false positives in finite samples does not establish zero population risk, and vendor score meanings must be kept distinct.

## Sources
- [AI detectors rarely flag human writing, but sometimes miss AI text imitating real authors](../sources/Epistemics%20and%20persuasion/2026-10-19/Epoch%20AI%20-%20Independent%20detector%20test%20with%20author%20imitation.md) · tier 1 · report · 2026
- [GPT detectors are biased against non-native English writers](../sources/Epistemics%20and%20persuasion/2026-10-19/GPT%20detectors%20are%20biased%20against%20non-native%20English%20writers.md) · tier 1 · paper · 2023
- [RAID: A Shared Benchmark for Robust Evaluation of Machine-Generated Text Detectors](../sources/Epistemics%20and%20persuasion/2026-10-19/RAID%20-%20Shared%20benchmark%20for%20robust%20AI%20text%20detection.md) · tier 1 · paper · 2024
- [Testing of detection tools for AI-generated text](../sources/Epistemics%20and%20persuasion/2026-10-19/Testing%20of%20detection%20tools%20for%20AI-generated%20text%20-%20Weber-Wulff%202023.md) · tier 1 · paper · 2023
- [Who wrote this? Evaluating the reliability of AI detection tools in higher education](../sources/Epistemics%20and%20persuasion/2026-10-19/Who%20wrote%20this%20-%20AI%20detection%20tools%20in%20higher%20education%202026.md) · tier 1 · paper · 2026

- [Artificial Writing and Automated Detection](../sources/Epistemics%20and%20persuasion/2026-10-19/Artificial%20Writing%20and%20Automated%20Detection%20-%20Jabarian%20and%20Imas%202025.md) · tier 2 · report · 2025
- [The Effectiveness of Software Designed to Detect AI-Generated Writing: A Comparison of 16 AI Text Detectors](../sources/Epistemics%20and%20persuasion/2026-10-19/Comparison%20of%2016%20AI%20text%20detectors%20-%20Walters%202023.md) · tier 2 · paper · 2023
- [Update on Turnitin AI-Detection Tool](../sources/Epistemics%20and%20persuasion/2026-10-19/Curtin%20disables%20Turnitin%20AI%20detection%20-%20January%202026.md) · tier 3 · webpage · 2025
- [EditLens: Quantifying the Extent of AI Editing in Text](../sources/Epistemics%20and%20persuasion/2026-10-19/EditLens%20-%20Quantifying%20AI%20editing.md) · tier 2 · paper · 2025
- [Introducing UCT’s AI in Education Framework](../sources/Epistemics%20and%20persuasion/2026-10-19/UCT%20discontinues%20Turnitin%20AI%20Score%20-%20October%202025.md) · tier 3 · webpage · 2025
- [Guidance on AI Detection and Why We’re Disabling Turnitin’s AI Detector](../sources/Epistemics%20and%20persuasion/2026-10-19/Vanderbilt%20disables%20Turnitin%20AI%20detector%20-%20August%202023.md) · tier 3 · webpage · 2023
- [Discontinuing use of AI detection functionality in Turnitin - September 2025](../sources/Epistemics%20and%20persuasion/2026-10-19/Waterloo%20discontinues%20Turnitin%20AI%20detection%20-%20September%202025.md) · tier 3 · webpage