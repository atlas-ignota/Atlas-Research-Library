---
type: source
kind: paper
title: "On the Impact of Formal Verification on Software Development"
author: ["Mugnier, Eric", "Zhou, Yuanyuan", "Jhala, Ranjit", "Coblenz, Michael"]
issued: 2025-10-09
publisher: "Proceedings of the ACM on Programming Languages"
link: "https://doi.org/10.1145/3763181"
doi: "10.1145/3763181"
accessed: 2026-10-12
tier: 1
areas: ["AI security and control"]
topics: ["Formal verification effort and specification intent"]
found-by: "codex-1"
written-by: "gpt-6 (Codex); full-text pass by claude-opus-5-5"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# On the Impact of Formal Verification on Software Development

**Provenance.** Primary interview study; read [author PDF](https://ranjitjhala.github.io/static/oopsla25-formal.pdf), §§3–7. [Protocol/codebook](https://zenodo.org/records/15761040) are this work's artifacts. The author PDF is the published typeset version (PACMPL 9, OOPSLA2, Article 403, 27 pages, CC BY 4.0). Full text: On the Impact of Formal Verification on Software Development - Full text.

**Who is behind it.** UC San Diego verification/usability researchers. Referrals and snowball recruitment select experienced Dafny adopters; researchers acknowledge their own field perspective.

## Facts

- Researchers "interviewed 14 experienced Dafny users" (abstract; §3), September 2024–March 2025. Original interviews; eligibility required a project exceeding 500 code lines. ^f1
- A participant found a verified subroutine failing tests because "the code generation was wrong" (§5.1, p.403:16). Original anonymous testimony, reported 2025; parent did not inspect that project's defect independently. ^f2

## Views

- Authors find testing/review valuable for errors in specifications and translation; participants describe extra review of specifications, implementation and transpiled output (§§5–6). Qualitative findings, not cost estimates. ^v1

## Summary

The study maps costs across the lifecycle: requirements translation, proof debugging, solver-proof hardening, specification testing, target-language packaging and boundary checks. Participants also report easier impact analysis and optimization once accepted specifications exist. Maintenance can therefore create work and save other work. Relative costs remain unmeasured.

## Key numbers

- Fourteen interviews, approximately one hour each (§3); no labor-share or specification-error prevalence measure.

## Methods and limits

Grounded-theory coding of self-reports; participants mostly senior and no complete novices. Interviews disclose mechanisms, not population frequencies or measured AI effects.
