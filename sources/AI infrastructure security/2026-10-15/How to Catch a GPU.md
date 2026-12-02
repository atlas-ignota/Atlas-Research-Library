---
type: source
kind: paper
title: "How to Catch a GPU: A Taxonomy of Verification and Enforcement Mechanisms for International AI Agreements"
author: ["Koopmanschap, Raymond", "Barten, Otto"]
issued: 2026-06-16
publisher: "arXiv"
link: "http://arxiv.org/abs/2607.22619"
arxiv: "2607.22619"
license: "CC BY 4.0"
accessed: 2026-10-15
tier: 1
areas: ["AI infrastructure security"]
topics: ["AI pause and restraint proposals"]
found-by: "codex-1"
written-by: "gpt-6 (Codex; exact serving variant not exposed)"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# How to Catch a GPU

**Provenance.** Followed Cody's October 7 answer to the full paper. Delegated reader read all 20 pages and appendices; writing worker checked scope and limitation passages. Helper bibliography matches the work; its June 16 date matches PDF/header despite the July-form identifier. Accepted at International Conference on Large-Scale AI Risks 2026, according to the paper. How to Catch a GPU - Full text.

**Who is behind it.** Raymond Koopmanschap and Otto Barten, Existential Risk Observatory. Governance researchers assessing how to sustain compute-based restraints; a conceptual synthesis rather than an independent facility-detection evaluation. No separate funding statement established.

## Facts

- The taxonomy separates preventing monitored chips escaping, preventing uncontrolled acquisition, and finding existing hidden capacity (§3, p.4). Its scope excludes "consumer GPUs and CPUs" (§2, p.3). June 16, 2026; original framework/scope. ^f1
- The limitations explicitly say "Mutual verification not modeled" (§7, p.13). Same date; original boundary: domestic enforceability is assumed rather than externally demonstrated. ^f2
- The evidence for the visibility threshold includes a "single open-research analysis" (§7, p.13). Same date; source's account of its evidence base, chiefly [Clymer's data-center work](https://github.com/Joshuaclymer/data_center_classifier), not independently reread here. ^f3

## Views

- The authors judge hidden-capacity detection the earliest failure as a violation needs less compute. Their approximate 10,000-H100-equivalent/~10-MW visibility scale assumes no active concealment; concealing roughly 10,000–100,000 equivalents cannot be ruled out (§5.3, pp.10–12). These are uncertain synthesis judgments, not measured universal thresholds. ^v1
- Individual-chip monitoring could degrade more gracefully than finding small unknown facilities. Monitored-site control may require multiple measures, physical inspections, verified power-off or complete shutdown (§5.1, p.8). ^v2

## Summary

The paper reorganizes eight governance proposals around three necessary conditions for enforceability. Declared facilities must remain controlled, new chips must enter the system, and pre-existing undeclared capacity must be found. Better workload attestations address primarily the first condition.

Its discussion usefully challenges treating a present frontier-training threshold as permanent. Efficiency gains can make smaller, more concealable hardware collections consequential. However, this is not a demonstrated breaking point: the public empirical record is thin, concealment is uncertain and intelligence capabilities are partly unknown.

The key implication is conditional reach. A convincing proof about declared work has value without establishing that an actor lacks other compute. Conversely, discovering a facility does not prove which workloads run there. The paper offers an organizing framework for these questions and does not demonstrate either an inference-only prover or a total-training-budget attestation system.

## Key numbers

- Eight proposals mapped (Tables 1–4).
- ~10,000 H100-equivalents/~10 MW without concealment; ~10,000–100,000 under concealment uncertainty (§5.3; v1). Author assessments, not validated cutoffs.

## Methods and limits

Literature taxonomy; no new detector, controlled experiment or adversarial workload benchmark. Legal, commercial and sovereignty constraints, domestic enforcement failure, deterrent response and consumer hardware are outside scope (§§2,7). Appendix B's observed misses below 10 MW do not establish general recall above it.
