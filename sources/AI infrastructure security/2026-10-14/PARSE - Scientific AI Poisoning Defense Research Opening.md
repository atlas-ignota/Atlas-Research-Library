---
type: source
kind: webpage
title: "WICON Research Openings — Postdoc Research Opening in Trustworthy and Physics-Informed Scientific AI"
author: ["University of Arizona, Wireless Communications and Networking Laboratory"]
publisher: "University of Arizona"
link: "https://wicon.arizona.edu/openings"
accessed: 2026-10-14
tier: 2
areas: ["AI infrastructure security"]
topics: ["Funding for model-weight and datacentre security","Backdoor scanning and poisoning forensics"]
found-by: "codex-1"
written-by: "gpt-6 (Codex; exact serving variant not exposed)"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# PARSE — Scientific AI Poisoning Defense Research Opening

**Provenance.** Arizona lab's live recruitment page, found via Marwan Krunz's September 8 submission to [NA Digest, September 11 issue](https://na-digest.coecis.cornell.edu/na-digest-html/26/v26n37.html). Read the full PARSE opening; other jobs on this page are unrelated. No publication date appears on the live opening, so none is inferred from its intended start date.

**Who is behind it.** The recruiting WICON lab works with Lawrence Berkeley National Laboratory. Krunz is named in DOE's selection roster as PARSE PI. A job description is unusually specific evidence about intended research tasks, but incentivizes applicants and does not prove staffing was completed or results achieved.

## Facts

- The opening describes PARSE as "Department of Energy (DOE) funded" (opening paragraph). Accessed October 14, 2026; original recipient statement, beyond the selection-only status of [[Genesis Mission RFA Awards List - July 2026]]. ^f1
- Responsibilities include "GenAI synthetic-data poisoning" and filtering "pre-ingestion and post-ingestion" (Adversarial Threat Modeling; Physics-Informed Defense & Sanitization). Accessed October 14, 2026; original task specification. Post-ingestion here includes embedding/latent-space filtering, not a stated LLM post-training audit. ^f2
- The recruitment notice says "Target start date is October 2026." (How to Apply). Accessed October 14, 2026; intended staffing date, not evidence someone has started. ^f3

## Views

- The lab proposes to use conservation laws, boundary conditions and PDE residuals to identify harmful data while preserving large-scale physical fidelity. It calls for comparing robustness, predictive accuracy and physical consistency on DOE datasets (Key Responsibilities). This is a research hypothesis and proposed evaluation, with no success probability or numerical threshold. ^v1

## Summary

PARSE is an identifiable DOE-backed collaboration between Arizona and Berkeley Lab addressing adversarial scientific machine learning. The recruitment notice explicitly asks for training-data attacks, including balanced and imbalanced poisoning and synthetic-data corruption. Application domains include fluid dynamics, atmospheric fields and trajectories governed by partial differential equations. This is more specific than a generic claim to secure AI.

The planned defensive mechanism exploits domain structure. Conservation laws, boundary conditions and equation residuals can constrain legitimate trajectories and support automated sanitization before data admission and within learned representations. Other planned work includes adversarial training informed by physics, monitoring training influence, ensembles and digital twins. The evaluation is expected to measure the tradeoff between protection, predictive performance and physical consistency, rather than scoring security alone.

The opening establishes research intent and a participant's statement of funding. It does not reveal the exact award amount, agreement number, term, negotiated milestones or a completed benchmark. Its October 2026 target start makes staffing a concrete near-term observation to track, while remaining only an advertised date. The separate university-wide July announcement also describes Krunz's project as funded, but supplies no technical results.

For the lane's question, PARSE is directly relevant to poisoning defenses but not yet evidence of hidden-loyalty detection in frontier assistants. The page does not specify preference data, RLHF, reinforcement-learning rewards, an aligned LLM later poisoned, or a detector for malicious allegiance. Scientific physical consistency could miss malicious changes that remain physically plausible. That limitation is Library inference, and should be tested rather than presumed resolved by the project's domain constraints.

## Key numbers

- October 2026 intended postdoc start (f3).
- No exact award amount or detection-performance target disclosed.

## Methods and limits

Staffing/task document rather than a paper, contract or experiment. Proposed attack families and evaluation axes are explicit; attack budgets, clean controls, detector access, thresholds and adaptive results are unspecified. A current job advertisement does not establish a filled position.
