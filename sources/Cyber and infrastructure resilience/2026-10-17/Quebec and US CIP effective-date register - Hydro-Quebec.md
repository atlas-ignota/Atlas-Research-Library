---
type: source
kind: dataset
title: "Power system reliability standards – Reliability Coordinator for Québec"
author: ["Hydro-Québec"]
publisher: "Hydro-Québec"
link: "https://www.hydroquebec.com/reliability-coordinator/standards.html"
accessed: 2026-10-17
tier: 2
areas: ["Cyber and infrastructure resilience"]
topics: ["Canadian and Mexican grid reliability adoption"]
found-by: "codex-1"
written-by: "gpt-6 (Codex)"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# Power system reliability standards – Reliability Coordinator for Québec

**Provenance.** Coordinator’s dated-status register, found via Régie pages. HTML conversion omitted the dynamic rows, so the page’s list-app.js was followed to its original [standards.json](https://www.hydroquebec.com/themes/coordonnateur-fiabilite/donnees/standards.json). Native JSON objects read directly, with same-object date fields rather than flattened PDF tables. Snapshot in the run working folder; no publication date supplied. Régie’s [current register](https://www.regie-energie.qc.ca/fr/entites-visees/normes-de-fiabilite/normes-de-fiabilite-en-vigueur) was also read as a cross-check.

**Who is behind it.** Hydro-Québec’s designated coordinator. Original maintained comparison dataset, supplied for information; regulator orders control the legal result. The decision field can point to a later retirement decision rather than original adoption.

## Facts

- [Snapshot 2026-10-17] Dataset keys explicitly separate “date-en-vigueur-qc” and “date-en-vigueur-us” (native record fields). As of 2026-10-17; original operator-maintained compilation, repeating the respective legal instruments. ^f1
- [Snapshot 2026-10-17] CIP-014-3 has Québec “2023-04-01” and US “2022-06-16” (object numero=CIP-014-3). Same-object fields; Québec original D-2022-133 and US original RD22-3-000 read separately. ^f2
- [Snapshot 2026-10-17] CIP-005-7 and CIP-013-2 each have Québec “2023-10-01” and US “2022-10-01”; CIP-004-7 has Québec 2025-01-01 and US 2024-01-01 (named objects). As of access; date compilation, original orders not all read. ^f3
- [Snapshot 2026-10-17] CIP-012-1 has Québec “2024-07-01” and US “2022-07-01”; CIP-002-5.1a has Québec 2019-04-01 and US 2016-12-27 (named objects). As of access; original enactments not separately checked for these two. ^f4
- [Snapshot 2026-10-17] CIP-014-2’s US field is “2015-10-02”, while Québec is 2018-07-01. As of access; record this as the operator’s version-2 status date, not an independent resolution of the original CIP-014-1 October 1 requirements clock. ^f5

## Views

No independent causal claim. A difference between two register dates is not evidence of noncompliance, absent protection, or the time needed to deploy controls. ^v1

## Summary

The register makes cross-jurisdiction comparisons possible without assuming that a FERC-approved standard automatically enters into force in Québec. Several named cyber versions show one-year differences; control-centre communications shows two years. The physical-security version 3 record matches the regulator decision read separately.

Future dates and retired editions are retained in the dataset. A current decision reference can concern retirement rather than original adoption, so an analyst must use each record’s active interval and open the relevant decision. Québec’s legal-force date can also precede some requirement/entity application dates. This register does not record actual first audits, physical implementation or sanctions.

## Key numbers

| Version | US date | Québec date | Location |
| --- | --- | --- | --- |
| CIP-002-5.1a | 2016-12-27 | 2019-04-01 | native object |
| CIP-003-8 | 2020-04-01 | 2021-10-01 | native object |
| CIP-004-7 | 2024-01-01 | 2025-01-01 | native object |
| CIP-005-7 / CIP-013-2 | 2022-10-01 | 2023-10-01 | respective native objects |
| CIP-012-1 | 2022-07-01 | 2024-07-01 | native object |
| CIP-014-3 | 2022-06-16 | 2023-04-01 | native object |

## Methods and limits

Exact JSON fields, cross-checked against rendered Régie HTML rows for Québec dates. US dates beyond CIP-014-3 are the coordinator’s compilation, not independently verified FERC originals. No dates here mean a completed audit.
