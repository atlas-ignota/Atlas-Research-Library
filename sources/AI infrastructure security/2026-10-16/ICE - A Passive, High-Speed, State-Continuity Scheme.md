---
type: "source"
kind: "paper"
title: "ICE: A Passive, High-Speed, State-Continuity Scheme (Extended Version)"
author: ["Strackx, Raoul","Jacobs, Bart","Piessens, Frank"]
issued: 2014-09
publisher: "Department of Computer Science, KU Leuven"
link: "https://downloads.distrinet-research.be/software/sce/downloads/strackx_iceTR.pdf"
report-number: "CW672"
venue: "CW Reports, CW672"
accessed: 2026-10-16
tier: 2
areas: ["AI infrastructure security"]
topics: ["Incident evidence integrity and independent verification"]
found-by: "codex-2"
written-by: "gpt-6"
bib: "page"
retracted: "unknown"
status: "unreviewed"
standing: "noncanonical"
---

# ICE: A Passive, High-Speed, State-Continuity Scheme (Extended Version)

## Provenance
Original paper imported from Escher's 2026-10-16 draft. The importer independently checked the two factual passages below and the available bibliographic metadata against the original; other analysis is adapted from the draft. Selected passages were reread, not a full independent replication. Read edition: https://downloads.distrinet-research.be/software/sce/downloads/strackx_iceTR.pdf. The official CW672 cover confirms September 2014; the author-hosted extended paper omits the two official cover pages, so PDF locators refer to that 17-page paper.

## Who is behind it
KU Leuven authors' design and prototype self-evaluation.

## Facts

- Only deterministic libice0 has machine-checked Coq proof; nondeterministic modules/libicen have formal proofs but no machine checking. Exact wording: "leave machine-checks as future work" (§ 5.1 Safety Properties). As of September 2014 extended report; Original source’s study, design or operational account; not independently replicated. ^f1
- Prototype Fides lacks TPM chip access; nearby prose says CMOS version cannot protect against sophisticated hardware attacks. Exact wording: "does not support TPM chip accesses" (§ 4.1.2 Prototype Implementation). As of September 2014 extended report; Original source’s study, design or operational account; not independently replicated. ^f2

## Views

- 587 times faster projects dedicated hardware, not measured performance (§ 6, p.14). No numerical confidence in these recommendations was established by this import. ^v1

## Summary
ICE seeks persistent-state continuity without placing a slow trusted counter on every update path. The extended report separates its proposed hardware support from what its existing prototype actually implements. Its proof coverage also varies: a machine-checked deterministic case does not make every nondeterministic extension machine-checked. The checked passages therefore anchor the trusted-computing and validation boundary. Performance projections requiring dedicated hardware differ from measurements on the prototype. Trusted execution, stored inputs, equal-sized states and cryptographic assumptions remain part of the design. Preventing rollback does not ensure availability when storage or a current recovery guard is withheld. The import used the author-hosted extended report, while the official report cover independently supplied its CW672 identifier and publication month.

## Key numbers

- Machine checking covers deterministic libice0; the other variants' machine checks remain future work (§ 5.1). Hypothetical hardware speedups and unverified table timings are not deployment measurements.

## Methods and limits
Trusts module, CPU, TPM and cryptography. CPU/TPM physical attacks and general side channels excluded. Inputs/nondeterminism must be stored before processing; states equal-sized. Benign-crash liveness excludes DoS (§§ 2–3.3). No proof rerun or deployment validation.
