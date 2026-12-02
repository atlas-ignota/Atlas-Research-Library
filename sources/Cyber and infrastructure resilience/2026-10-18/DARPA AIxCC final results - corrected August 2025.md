---
type: "source"
accessed: "2026-10-18"
areas: ["Cyber and infrastructure resilience", "The field"]
topics: ["AI vulnerability discovery, maintainer triage and deployed fixes"]
found-by: "codex-2"
written-by: "gpt-6 (Codex)"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
kind: "article"
title: "AI Cyber Challenge marks pivotal inflection point for cyber defense"
author: ["Defense Advanced Research Projects Agency"]
issued: "2025-08-08"
publisher: "DARPA"
link: "https://www.darpa.mil/news/2025/aixcc-results"
tier: 1
---

# AI Cyber Challenge marks pivotal inflection point for cyber defense

**Provenance.** Original organizer announcement, read in its corrected current edition through fetch-source. Located by searching DARPA for the final results; the correction date is not displayed.

**Who is behind it.** DARPA funded and organized AIxCC with ARPA-H and commercial AI providers. This is authoritative for announced results but also promotes its own program; the comparison with bug bounties is not a controlled economic evaluation.

## Facts

- In the August 2025 scored final, the pooled systems found 54 seeded vulnerabilities and patched 43; the corrected denominator is 63: "54 unique synthetic vulnerabilities" (Deep Dive). Original organizer counts, accessed 2026-10-18. Thus 86% found and 68% patched refer to all 63, although one paragraph confusingly calls 68% a fraction of those identified. ^f1
- At announcement, the separate real-bug cohort was 18, with "11 patches" provided (Deep Dive): six C and twelve Java findings, including one C bug independently discovered and patched by maintainers. Original organizer report; disclosure was ongoing, not proof of eleven upstream merges. ^f2
- Announced operating cost averaged about "$152 per competition task"; patches were submitted in an average of 45 minutes (highlights). Original August results. The separate [[AIxCC winners presentation - cost and task definitions]] specifies successful task types and compute-plus-LLM scope. ^f3
- Atlanta, Trail of Bits and Theori ranked first, second and third, with announced awards of $4m, $3m and $1.5m respectively. The release says "Four teams made their CRSs available Friday" (Next Steps); all seven were required to release. Original as-of-announcement status, not a current adoption census. ^f4

## Views

- Program manager Andrew Carney argues that combining AI and other cyber techniques enables useful patch generation. DARPA expects wider defender adoption; no measured production risk reduction is supplied. ^v1

## Summary

The primary competition baseline is a union across seven systems, not one model's success rate. Its corrected seeded totals must be separated from the real discoveries and their still-running disclosure process. The announcement also commits an extra $1.4m to transition work. It measures competition outputs rather than installation of fixes.

## Key numbers

- Scored seeded cohort: 54/63 found; 43/63 patched. Real cohort at announcement: 18 findings, eleven proposed patches.
- The earlier denominator of seventy is explicitly withdrawn in the editor's note.

## Methods and limits

- Organizer-controlled source-code tasks, scoring and verification; no maintainer acceptance or field-deployment denominator.
- For later, differently scoped real-bug counts, see [[SoK - DARPA AIxCC competition design and lessons]] and [[OpenSSF - AIxCC disclosure and transition legacy]]; do not sum their cohorts.
- DARPA AIxCC final results - corrected August 2025 - Full text

## 2026-10-18 - codex-2 - gpt-6 - prize accounting

The release was re-read for the field-building prize review. Its final-award sentence says the three winners "will receive" the listed sums (Final Competition results). These are award announcements as of August 8, 2025, not verified completed payments; f4 has been corrected accordingly. The technical competition compares systems and does not identify the additional output caused by the incentive relative to grants or no prize. ^f-codex2-prize-accounting

