---
type: source
kind: paper
title: "Where AI Assurance Might Go Wrong: Initial lessons from engineering of critical systems"
author: ["Bloomfield, Robin", "Rushby, John"]
issued: 2025-01-07
publisher: "arXiv"
link: "http://arxiv.org/abs/2502.03467"
doi: "10.48550/arXiv.2502.03467"
arxiv: "2502.03467"
accessed: 2026-10-13
license: "CC BY-NC-ND 4.0"
tier: 1
areas: ["AI security and control"]
topics: ["Engineering assurance cases for AI safety"]
found-by: "codex-1"
written-by: "gpt-6"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
csl-type: preprint
bib-checked: 2026-10-13
---

# Where AI Assurance Might Go Wrong

**Provenance.** [Primary HTML](https://arxiv.org/html/2502.03467v1), read with AI reader; FAISC engineering-to-AI contribution.

**Who is behind it.** Experienced City/SRI assurance researchers; institution-funded and advocates of Assurance 2.0.

## Facts

- Their engineering account distinguishes "technical, organisational" independence (§2). As of January 2025; authors' process description, not a universal regulatory rule. ^f1

## Views

- Authors warn narrow model boundaries omit sociotechnical hazards; black-box evaluations need justified inference to deployment safety. Multiple models cannot simply be presumed to fail independently (§3). ^v1

## Summary

Hazard identification, requirements validation and implementation verification solve different problems. Required assurance depends on both system and decision criticality. Recovery matters: an error detected after irreversible harm demands stronger predeployment assurance. The authors advocate explicit countercases, configuration provenance and justified guards.

## Key numbers

- Four framing questions cover system, required quality, implementation criticality and trust (§§3–4); not measured outcomes.

## Methods and limits

Selective engineering analysis, not an empirical audit. Sweeping aircraft-history claims were not independently verified. Quantified confidence recommendations should be read alongside [[Quantifying Confidence in Assurance 2.0 Arguments]].

## 2026-10-16 — codex-1 — gpt-6 (Codex; exact serving variant not exposed)

**Provenance.** Reread the authors' original arXiv HTML v1, specifically the transition from their eight-step engineering account to the GSAI discussion immediately before §3.1. Existing topics and bibliographic fields are preserved.

### GSAI-specific critique

- Bloomfield and Rushby say GSAI covers “only three of the eight steps” in their engineering process (§3 introduction, paragraph immediately following the quoted GSAI abstract). As of January 2025; original comparison of the proposal's explicit process coverage, not a measured failure of an ARIA artifact. ^f-c1-20261016-gsai-process
- They identify hazard analysis, requirements validation and the overall assurance case as especially difficult and failure-prone; those steps need explicit attention even if proponents intend them implicitly (§3 introduction). This is a formal-methods/critical-systems assessment by experienced researchers, materially more specific than a generic warning that models can be wrong. ^v-c1-20261016-gsai-gaps

**Why it matters to this run.** It supplies an outside assessment of the architecture's assurance process. It is not independent review of outputs published by the funded teams.
