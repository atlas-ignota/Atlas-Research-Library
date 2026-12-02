---
type: "source"
kind: "paper"
title: "Quantitative Supermartingale Certificates"
author: ["Abate, Alessandro","Giacobbe, Mirco","Roy, Diptarko"]
issued: 2025
publisher: "Lecture Notes in Computer Science"
link: "http://dx.doi.org/10.1007/978-3-031-98679-6_1"
doi: "10.1007/978-3-031-98679-6_1"
arxiv: "2504.05065"
license: "https://creativecommons.org/licenses/by/4.0"
accessed: "2026-10-16"
tier: 1
areas: ["AI infrastructure security"]
topics: ["Safeguarded AI programme outputs and evaluation"]
found-by: "codex-1"
written-by: "gpt-6 (Codex; exact serving variant not exposed)"
bib: verified
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Quantitative Supermartingale Certificates

**Provenance.** Read v1's abstract, proof-rule statements, algorithm, experiments and conclusion from arXiv HTML and checked identity against the current PDF, which is also v1. The arXiv bib lookup returned HTTP 429; a subsequent lookup of the published CAV 2025 DOI verified the work and supplies the frontmatter. I also read the publisher-version abstract, synthesis description, experiment prose and acknowledgement in Birmingham’s repository (printed pp.3–5,19–21). Not the different Henzinger et al. paper arXiv:2505.18833 with a similar title.

**Who is behind it.** Oxford/Birmingham verification researchers; the acknowledgement says "under the Safeguarded AI programme". This is an original funded research output, not independent assessment of that programme.

## Facts

- The abstract establishes the existence of quantitative certificates for "general state space", with arbitrary approximation, and exact finite-state characterization. As of April 2025; original mathematical results as stated by the authors, not independently re-proved here. ^f1
- The algorithmic experiments use "Z3" and polynomial/exponential templates to synthesize certificates and controller parameters (§5, Tables 1–2). As of April 2025; original model-based experiments. ^f2

## Views

- The authors propose this as a foundation for quantitative model checking and control synthesis; extending synthesis toward ML is future work (§7). ^v1

## Summary

Stochastic invariants combine with almost-sure certificates to bound temporal-property satisfaction. The contribution is a proof-rule methodology plus small infinite-state examples, including gambler's ruin and reactivity properties. It does not certify an LLM, a production cyber-physical system, or the fidelity of a real-world model. Existence/completeness results do not imply efficient discovery of certificates for arbitrary large applications.

## Key numbers

Tables 1–2 report model-specific bounds and runtimes. No numerical table result is transcribed because no independent table-image check was performed.

## Methods and limits

Read theorem statements and synthesis/evaluation sections; not every proof appendix. No rerun or independent performance validation.

## Published edition and companion artifact

The [published CAV 2025 version](https://pure-oai.bham.ac.uk/ws/portalfiles/portal/281315909/978-3-031-98679-6_1.pdf) is the same work (LNCS 15932, pp.3–28). The [version-2 artifact](https://zenodo.org/records/15315525), DOI 10.5281/zenodo.15315525, is a publicly deposited software package dated 1 May 2025. I read its record, not its 417 MB contents. CAV’s [accepted-paper list](https://conferences.i-cav.org/2025/accepted/) confirms research-paper acceptance. Its [artifact policy](https://conferences.i-cav.org/2025/artifact/) makes evaluation optional for regular research papers; acceptance or a deposited package alone therefore does not establish successful independent reproduction. No project-specific artifact-review verdict was read. The preserved full text below is the arXiv v1 edition; no result was silently reassigned to another edition. ^f3
