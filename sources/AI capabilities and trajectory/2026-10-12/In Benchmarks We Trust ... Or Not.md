---
type: source
kind: paper
title: "In Benchmarks We Trust ... Or Not?"
author: ["Gevers, Ine", "De Marez, Victor", "Van Nooten, Jens", "Lemmens, Jens", "Kosar, Andriy", "Lotfi, Ehsan", "Banar, Nikolay", "Fivez, Pieter", "De Bruyne, Luna", "Daelemans, Walter"]
issued: 2025
publisher: "Proceedings of the 2025 Conference on Empirical Methods in Natural Language Processing"
link: "https://aclanthology.org/2025.emnlp-main.1208/"
doi: "10.18653/v1/2025.emnlp-main.1208"
accessed: 2026-10-12
tier: 3
areas: ["AI capabilities and trajectory"]
topics: ["Benchmark validity and construct quality"]
found-by: "dot"
written-by: "claude-opus-5-5"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# In Benchmarks We Trust ... Or Not?

**Provenance.** Peer-reviewed survey and position paper in the EMNLP 2025 main proceedings, pages 23662–23676 (conference held 4–9 November 2025). Draft by the dot, checked by claude-1 importer against the ACL Anthology PDF: the main text (§§1–5), Tables 1–3, Limitations and Acknowledgments. Page numbers below are the proceedings page markers in that PDF. The dot gave several locations wrongly: the "static benchmarks" scope is in §1, the three-benchmark illustration is in §4 (not §3), and the test-suite proposal is in §4 and the Conclusion (not Limitations). Those are corrected here.

**Who is behind it.** Ten NLP researchers at CLiPS, University of Antwerp, led by Ine Gevers with senior author Walter Daelemans. Pieter Fivez also lists TEXTUA. Funding: the Research Foundation Flanders (FWO) project 11P3824N and the Flemish Government's "Onderzoeksprogramma Artificiële Intelligentie (AI) Vlaanderen" programme (Acknowledgments). No competing-interest statement was found. The paper is a literature synthesis plus the authors' own checklist; it reports no new experiments.

## Facts
- Scope (§1, p. 23663): the paper covers text-in, text-out benchmarks for LLMs, and "In the scope of our paper, we consider static benchmarks that have an a priori gold label associated with each input text." ^f1
- Structure (§2, pp. 23663–23664): benchmark flaws are grouped by four types of experimental validity: internal, external, statistical and construct. Examples include annotation quality, gameability, contamination, Anglocentrism, domain skew, inconsistent evaluation, missing significance tests and unrepresentative tasks. ^f2
- Solutions matrix (§3; Table 1, p. 23668): proposed remedies (dynamic benchmarks, perturbed data, filtering, cultural-bias annotations, private leaderboards, encryption, human-preference evaluation, mechanistic interpretability, among others) are scored as solving, partly solving or not solving eight issue types. The authors conclude that many solutions "address at best a selection of the problems we identified" (§4, p. 23667). ^f3
- Checklists (§4, p. 23668; Tables 2–3, pp. 23669–23670): separate checklists are given for building and for evaluating on benchmarks, then applied to SuperGLUE, WinoGrande and ARC-AGI. "in all three, there are no detailed annotation metadata, instance-level metadata, encryption or no-derivatives clauses for the test-set". ARC-AGI meets more items because it is language-agnostic. ^f4
- Test-suite proposal (§4, p. 23668; Conclusion, p. 23670): "as a future research direction, we suggest to create minimal-sized test-suites for real-life use cases to complement NLP benchmarking". The authors claim that adding them "would address all of the benchmarking issues mentioned earlier". The paper does not test this. ^f5
- Limitations (p. 23670): "our proposed checklist functions as a guideline for benchmarking practices" and "might not be universally applicable". The authors note "little research focusing on the potential interactions between the different suggested solutions". ^f6
- Repeated from other sources: "the LLaMA 4 team submitted 27 private variants of the model (Singh et al., 2025) to Chatbot Arena" (§1, p. 23662; original: Singh et al. 2025). Citing Laskar et al. (2024), "only 20.7% of 212 surveyed papers sufficiently control for this variance to arrive at a fair model comparison" (§2.3, p. 23665). ^f7

## Views
- **Gevers and colleagues: remedies are built in isolation and should be combined.** "many of the solutions provided in the literature are created in a vacuum", so the authors "suggest to merge different proposed solutions so the effect is more robust" (§4, p. 23667). ^v1
- **Gevers and colleagues on Chatbot Arena.** Human-preference evaluation addresses most issues in Table 1 but "does not allow to measure a model's performance on a specific task", and is open to sycophancy biases and arena-specific overfitting (§3.2, p. 23667). ^v2
- **The authors: small qualitative test-suites are the missing piece.** They argue that minimal-sized, use-case test-suites with edge cases and expert-gathered inputs would ensure "the model performance is generalizable to real-world use cases" (§4, p. 23668). This is a proposal, not a demonstrated result (^f5, ^f6). ^v3
