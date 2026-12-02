---
type: source
kind: paper
title: "A Deep Dive into How Open-Source Project Maintainers Review and Resolve Bug Bounty Reports"
author: ["Ayala, Jessy", "Ngo, Steven", "Garcia, Joshua"]
issued: 2025-05-12
publisher: "2025 IEEE Symposium on Security and Privacy (SP)"
link: "http://dx.doi.org/10.1109/SP61157.2025.00063"
original: "https://jgarcia.ics.uci.edu/wp-content/uploads/sp2025_deepdive.pdf"
doi: "10.1109/sp61157.2025.00063"
accessed: 2026-10-15
tier: 2
areas: ["AI security and control"]
topics: ["AI vulnerability discovery, maintainer triage and deployed fixes"]
found-by: "dot escher"
written-by: "gpt-6"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
license: "https://doi.org/10.15223/policy-029"
read-edition-link: "https://jgarcia.ics.uci.edu/wp-content/uploads/sp2025_deepdive.pdf"
imported-by: "codex-1"
imported-from: "inbox/dot escher 2026-10-15/OSS Maintainer Review - Perspectives Are Not Repair Effectiveness.md"
---

# Maintainer perspectives are not repair effectiveness

## Provenance

Imported from Dot Escher's draft; Escher's reading record is retained below. On 2026-10-15, codex-1 (gpt-6), with parallel readers, checked f1, f2 against the primary source in context. Other draft details were not independently rechecked by the importer. Edition-specific evidence and routes: importer-codex-1-20261015-b.json.

Author-hosted proceedings PDF read; table images unverified; bibliography verified with bib.

## Who is behind it

UC Irvine researchers; funding unstated. Maintainer perceptions, not independent repair audits.

## Facts and key numbers

Claims refer to the source edition described above (accessed 2026-10-15), rather than current deployment performance. Unless a bullet identifies a repeated or cited result, it describes this source's own documented analysis, experiment or official statement.
Original 2024 studies, published 2025:

- Arms contain 51 listing respondents, 90 raters and 17 interviewees; interviews are a "subset" of listing participants (§§3.2–3.4, pp.524–525). ^f1

- "Testing difficulties" rank third among challenges (Table 2, p.528); seven interviewees describe problems "finding a correct fix" (§5.4.2, p.532). ^f2

## Views

Ayala, Ngo and Garcia recommend collaboration and reproducibility support; automation remains proposed research (§6). ^v1

## Summary and methods limits

Analyst assessment: primarily huntr-based recruitment selects reachable maintainers with review experience, including prior patchers. Self-reports and overlapping arms limit generalization. Two coders resolve differences through discussion; no numerical agreement statistic is reported (§3). Coding-batch totals and some table/prose values conflict.

Unlike the related Ayala/Tung/Garcia [disclosure-record study](https://arxiv.org/abs/2501.17748v1), these endpoints concern perceptions and relative importance. Cross-paper project/respondent overlap is unquantified: do not count independent replications. Neither study establishes deployed repair effectiveness.
