---
type: "source"
kind: "paper"
title: "Analyzing the Consistency of Retraction Indexing"
author: ["Salami, Malik Oyewale","McCumber, Corinne","Schneider, Jodi"]
issued: "2026-08-05"
publisher: "Center for Open Science"
doi: "10.31222/osf.io/gvfk5_v4"
link: "http://dx.doi.org/10.31222/osf.io/gvfk5_v4"
license: "https://creativecommons.org/licenses/by/4.0/legalcode"
tier: 1
accessed: "2026-10-19"
areas: ["Epistemics and persuasion"]
topics: ["Scientific publishing integrity and correction"]
found-by: "codex-2"
written-by: "gpt-6"
bib: "verified"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Analyzing the Consistency of Retraction Indexing

**Provenance.** Read [v4 PDF dated July 31, 2026](https://osf.io/download/azcv5/), main methods/results/limits and relevant appendix text; inspected complete seventy-page extraction. Version-specific bib verified August 5, 2026 publication. Earlier versions share [unversioned DOI](https://doi.org/10.31222/osf.io/gvfk5), initially published November 2024. The [2023 four-database predecessor](https://doi.org/10.55835/6441e5cae04dbe5586d06a5f) is a separate earlier analysis, not an independent replication of this cohort.

## Who is behind it
Information-science researchers at Illinois and Wisconsin; Schneider's work also continued at Harvard Radcliffe. This group develops retraction-information research and favors consistent, openly shared metadata. Funding/conflict details were not independently extracted in this note; do not infer vendor neutrality from affiliations alone. This is a preprint.

## Facts
- Eleven-source retraction retrieval occurred July 3–9, 2024: "Data were collected July 3 through July 9, 2024" (§4.3, p. 11). Coverage checks ran July 26–August 15, 2024 (p. 17 footnote 16). Original historical snapshot, before Crossref's January 2025 production integration. ^f1
- The union contains 83,317 DOI/PMID-bearing items; "For 77,185/83,317 items (92.64%), there is disagreement" (§6.2.2, p. 20). Original result: at least one covering source marks an item retracted and another does not. This is agreement, not verified accuracy or true sensitivity. ^f2
- Source agreement restricted to covered union records was 37.86% for Crossref (30,918/81,669), 46.41% for Scopus (30,888/66,560) and 64.17% for Web of Science Core (31,959/49,802): "37.86% (30,918 items indexed/81,669 covered)" (§9.2.1, p. 32). Original July–August 2024 snapshot; that paragraph supplies all three aligned numerators and denominators, rather than a flattened table. ^f3
- Retraction Watch entries were filtered to notice type "Retraction" (p. 17 footnote 17). Expressions of concern, corrections and reinstatements were excluded; Retraction Watch's agreement score is uninformative by construction and omitted from that comparison. Original analytic decision, not evidence of complete coverage. ^f4

## Views
- Salami and colleagues recommend interoperable metadata, differentiation of notices from retracted originals, and timely updates. They emphasize that their metric "does not establish a ‘right’ or ‘wrong’ database" (§6, p. 16): disagreement can reflect false-positive indexing as well as missed flags. ^v1

## Summary
This preprint compares eleven sources that offer a structured way to retrieve retracted publications. It first constructs a union of purportedly retracted records with a DOI or PMID, then asks whether each record is present in every other source and, if present, indexed as retracted. That coverage restriction avoids treating an out-of-scope paper as a missed retraction flag.

The July–August 2024 snapshot produces a union of 83,317 items. For 92.64%, at least one covering database disagrees about retraction status (§6.2.2). Source scores differ substantially, but the scores quantify consistency with the union, not accuracy against an adjudicated list of genuinely retracted papers. Retraction notices and other wrongly indexed objects can introduce false positives. The authors explicitly decline to treat any database as ground truth. Retraction Watch receives no meaningful score because its included records are, by definition, the records it identifies as retracted.

Version and date matter. The v4 text was published in August 2026, but the records were retrieved in July 2024, before Retraction Watch's production integration into Crossref's REST API. Comparing this enlarged eleven-source union directly with the group's earlier four-source analysis does not identify worsening performance: the denominator and composition changed. The final appendix shows sensitivity to exclusively indexed records. A PubMed retrieval problem omitted 199 items, which the authors acknowledge in Limitations. Identifier exclusions and imperfect cross-database matching also affect scores.

## Key numbers
- 83,317 union items; 77,185 with disagreement (92.64%); median item agreement 50% (§6.2.2, p. 20).

## Methods and limits
- Cross-sectional status and later coverage checks, no adjudicated ground truth, DOI/PMID requirement, API errors, and changing source composition. No measured notice-to-database or notice-to-user latency distribution.
