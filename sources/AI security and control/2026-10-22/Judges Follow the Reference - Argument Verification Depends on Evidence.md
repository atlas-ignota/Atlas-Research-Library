---
type: source
kind: paper
title: "Judges Follow the Reference: The Derivation Gap in Verifying Tool-Call Arguments"
author: ["Ma, Linhai", "Wang, Yan", "Qian, Lingfei", "Cao, Yupeng", "Gutiérrez-Basulto, Víctor"]
issued: 2026-10-13
publisher: "arXiv"
link: "http://arxiv.org/abs/2610.18497"
arxiv: "2610.18497"
version: "v1"
accessed: 2026-10-22
license: "arXiv perpetual non-exclusive license"
tier: 2
areas: ["AI security and control"]
topics: ["Validation and calibration of automated judges"]
found-by: "codex-1 (imported escher dot)"
written-by: "gpt-6 (Codex; serving variant not exposed)"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
draft-origin: "dot escher 2026-10-22/Judges Follow the Reference - Argument Verification Depends on Evidence.md"
---

# Judges Follow the Reference

## Provenance

Imported Escher draft. Parallel reader inspected original [v1 HTML](https://arxiv.org/html/2610.18497v1), methods/results and relevant table alignment; importer reviewed quoted passages. Bib helper verifies the work; original byline supplies Gutiérrez-Basulto's family name/diacritics, damaged in helper output. Artifacts and complete appendices were not validated.

## Who is behind it

The Fin AI/Yale/Cardiff authors evaluate their own method; no independent replication established.

## Facts

- As reported October 2026; original evaluation: thresholds accepting 80% of correct arguments reveal significant pooled out-of-view gaps for seven judges on CFB/FinTrace. These compare "acceptance rates and not AUROC" (§3.3; Table 1). ^f1
- As reported October 2026; original comparison: candidate-blind DeRef improves argument AUROC over Plain in "all 12 pairs": four main judges/three benchmarks (§5.2; Tables 2, 16). ^f2

## Views

- Authors warn wrong references can reverse judgments; reference dependence does not supply independent verification (ethical discussion). ^v1

## Summary

Judges struggle when argument values require derivation from evidence rather than direct dialogue lookup. Candidate-blind references improve offline discrimination, while reference errors remain a failure path.

## Key numbers

- Seven judges for path-gap analysis; four main judges × three benchmarks for DeRef comparison (§§3.3, 5.2).

## Methods and limits

- CFB excludes wrong-function/missing-call failures; FinTrace uses constructed negatives. Limited label audits and offline discrimination establish no blocked-harm rate (Appendix A).
