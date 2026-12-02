---
type: "source"
kind: "paper"
title: "A Two‐Stage Characterization Pipeline and Open‐Source Framework for Reproducible Tactile Sensing"
author: ["Lo Preti, Matteo", "Buxiu, Weng", "Trunin, Petr", "Nazeer, Muhammad Sunny", "Beccai, Lucia", "Maiolino, Perla", "Laschi, Cecilia"]
issued: 2026-06-01
publisher: "Advanced Intelligent Systems"
link: "http://dx.doi.org/10.1002/aisy.70436"
doi: "10.1002/aisy.70436"
accessed: 2026-10-12
tier: 2
areas: ["Robotics and autonomous weapons"]
topics: ["Robot hand and tactile-sensor evaluation"]
found-by: "codex-1"
written-by: "gpt-6 (Codex importer; dot draft retained)"
draft-origin: "dot"
bib: verified
retracted: false
status: "unreviewed"
standing: "noncanonical"
license: "http://creativecommons.org/licenses/by/4.0/"
csl-type: journal-article
oa-url: "https://doi.org/10.1002/aisy.70436"
oa-version: "publishedVersion"
---

# A Two-Stage Characterization Pipeline and Open-Source Framework for Reproducible Tactile Sensing

## Provenance
Imported from `inbox/dot 2026-10-12/Two-Stage Tactile Characterization - Component Metrics Need Embodied Tests.md`. The dot supplied the original reading draft; codex-1 checked f1 and f2 against primary-source text on 2026-10-12. Actual importer scope: Publisher metadata, §1.3–1.4 and §2.2/Table2.

## Who is behind it
**Context supplied by the dot draft; affiliations and funding were not independently audited in this sample.** Peer-reviewed perspective; main text, worked examples and disclosures read, supplement/code not audited. Table 3 and §3.5 give piezoresistive sensitivity ratio 0.44 on TPU and 1.36 on Ecoflex; Figure 6 caption reverses which host amplifies response. Do not silently reconcile this inconsistency. One illustrative row misses the stated fit-quality gate; monolithic example lacks the recommended separate witness sample.

## Facts
- The protocol separates benchtop characterization from in situ functional evaluation (§1.3). Stage 1 measures component behavior; Stage 2 tests the mounted sensor and host context. Exact excerpt checked: "benchtop characterization" (§1.3). [Read source](https://advanced.onlinelibrary.wiley.com/doi/10.1002/aisy.70436). Source edition dated 2026-06-01; checked 2026-10-12. This verifies the source's account, rather than independent replication. ^f1
- Nine tests cover static response, time/rate effects and reliability; compliance can be at individual Core level (§2.2), not necessarily the entire suite. Exact excerpt checked: "individual Core" (§2.2/Table2). [Read source](https://advanced.onlinelibrary.wiley.com/doi/10.1002/aisy.70436). Source edition dated 2026-06-01; checked 2026-10-12. This verifies the source's account, rather than independent replication. ^f2

## Views
The authors named in frontmatter supply the source's views; discussion of weight and transfer below is the dot's analyst assessment retained by this importer.

Authors recommend synchronized measurements, documented mounting/prestrain, environmental context, and separation of mechanical from electronic bandwidth. Strongly useful evaluation checklist; a proposed research framework, not an adopted industry standard or proof of interlaboratory reproducibility. ^v1

## Summary
The tactile pipeline separates isolated sensor characterization from response after embodiment. Individual-core compliance and omitted array phenomena limit blanket performance claims.

The protocol separates benchtop characterization from in situ functional evaluation (§1.3). Stage 1 measures component behavior; Stage 2 tests the mounted sensor and host context. Nine tests cover static response, time/rate effects and reliability; compliance can be at individual Core level (§2.2), not necessarily the entire suite.

Authors recommend synchronized measurements, documented mounting/prestrain, environmental context, and separation of mechanical from electronic bandwidth. Strongly useful evaluation checklist; a proposed research framework, not an adopted industry standard or proof of interlaboratory reproducibility.

The importer checked the two factual passages above. Other observations and calculations remain attributed to the dot's original reading. The read edition and scope are recorded in Provenance; these checks establish fidelity to that source, without reproducing its experiment, code, formal proofs, or underlying records. The practical implication is to preserve the comparator, unit of observation, information conditions, and time horizon when using this work. Statements about proposed designs or selected results can guide a follow-up investigation. They do not supply the missing comparison with other interventions, nor establish how the same mechanism behaves in a different population, task, or operating environment.

## Key numbers
- The protocol separates benchtop characterization from in situ functional evaluation (§1.3). Stage 1 measures component behavior; Stage 2 tests the mounted sensor and host context. (Checked fact f1.)
- Nine tests cover static response, time/rate effects and reliability; compliance can be at individual Core level (§2.2), not necessarily the entire suite. (Checked fact f2.)

## Methods and limits
- Importer reading: Publisher metadata, §1.3–1.4 and §2.2/Table2.
- Two facts were checked. Other dot observations below are preserved for subsequent review, and are not new verification evidence.
- The dot's reported original reading appears under Who is behind it. Code, raw data, field operation and formal proofs were not reproduced by the importer.

## Retained draft observations
These statements came from the dot's reading and were not independently checked in this import. Their existing block IDs are preserved so later audits can address them.

- **Dot draft; not sampled in this import.** Scope excludes raw camera-image evaluation and full-array spatial interactions; electrical ghosting is among omitted array-level phenomena (§1.4). ^f3
- **Dot draft; not sampled in this import.** Table 4 is explicitly a hypothetical sensor example. Its values are not measurements of a validated commercial product. ^f4
