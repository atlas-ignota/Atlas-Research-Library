---
type: "source"
kind: "dataset"
title: "Chinese Technical AI Safety Paper Database"
author: ["Concordia AI"]
publisher: "Concordia AI"
link: "https://aisafetychina.com/research/"
accessed: "2026-10-18"
tier: 2
areas: ["The field"]
topics: ["AI safety field size and research-output measurement"]
found-by: "codex-2"
written-by: "gpt-6 (Codex; exact serving model not exposed)"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Chinese Technical AI Safety Paper Database

**Provenance.** Companion to the 2026 State report. Read the full methodology, downloaded the official data.json and app.js, and recomputed displayed totals on October 18, 2026. Snapshots and counting script are in the lane's run folder. No publication date is given for this live dataset.

**Who is behind it.** Concordia collects and screens the corpus while also promoting safety work in China. Its scope and anchor-author assumptions are judgments, not a neutral census.

## Facts
- The page defines the group threshold as "five or more frontier AI safety papers" during January 2025–April 2026; "28 groups meet this bar" (Key Research Groups). Original collection, accessed October 18, 2026. ^f1
- Reproducing renderStats from [official data](https://aisafetychina.com/research/data.json) gives 984 papers, 293 institution-name strings after its foreign-institution exclusion, and 1,921 unique anchor-author name strings; paper dates April 20, 2023–April 29, 2026. The interface labels the latter "Anchor Authors". Original data; my recalculation, October 18, 2026. This is not verified unique-person or full-time employment data. ^f2
- Search excludes Chinese-language journals: "We did not search Chinese language journals" (Methodology §1). Original method, accessed October 18, 2026. ^f3

## Views
- Concordia describes its selection as conservative and acknowledges subjective frontier and safety-motivation judgments (Methodology §§4, 6). ^v1

## Summary
The database is the most inspectable source behind Concordia's publication trends. Keyword retrieval is followed by safety/frontier screening and affiliation rules: a Chinese anchor author, or multiple/a sufficient fraction of mainland-affiliated authors. Last-author positions approximate supervision. Researcher-name totals include any qualifying participation across the whole corpus; the 28-group threshold instead uses a recent sustained-output window. These denominators serve different purposes.

## Key numbers
- 984 papers, 293 institution labels, 1,921 anchor-author strings, 28 groups; see Facts for definitions.

## Methods and limits
No FTE estimate; institutional aliases, name ambiguity and publication incentives can distort people/institution counts. The live dataset may change. The page uses last 2–3 authors for paper-affiliation qualification but last 2–5 for researcher extraction; preserve that distinction.
