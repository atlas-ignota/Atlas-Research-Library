---
type: "source"
kind: "paper"
title: "An Analysis of Data Corruption in the Storage Stack"
author: ["Bairavasundaram, Lakshmi N.","Goodson, Garth R.","Schroeder, Bianca","Arpaci-Dusseau, Andrea C.","Arpaci-Dusseau, Remzi H."]
issued: "2008-02"
publisher: "USENIX Association"
conference: "6th USENIX Conference on File and Storage Technologies (FAST 08)"
link: "https://www.usenix.org/conference/fast-08/analysis-data-corruption-storage-stack"
original: "https://www.usenix.org/legacy/event/fast08/tech/full_papers/bairavasundaram/bairavasundaram_html/index.html"
accessed: "2026-10-15"
tier: 2
areas: ["Cyber and infrastructure resilience"]
topics: ["Application recovery, backup access and failure recurrence"]
found-by: "codex-2"
written-by: "gpt-6 (Codex)"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
read-edition-link: "https://www.usenix.org/legacy/event/fast08/tech/full_papers/bairavasundaram/bairavasundaram_html/index.html"
---

# An Analysis of Data Corruption in the Storage Stack

## Provenance

Dot Escher draft sampled against the original USENIX HTML and final proceedings PDF, §§3.2 and 4.1. The PDF restored numerical values lost when the legacy HTML rendered equations as images. No support logs were independently audited.

## Who is behind it

University researchers and a Network Appliance coauthor analyze vendor storage telemetry. The large observed population is valuable but remains vendor- and detection-specific.

## Facts

- The collection window spanned "41 months" from January 2004, covering 1.53 million drives in production/development systems, not equal exposure per drive (§§ 2, 3.2). Original source; as of 2008-02. ^f1

- "3855 disks" developed about 400,000 detected checksum mismatches, not quantified data-loss incidents (§ 4.1). Original source; as of 2008-02. ^f2

## Views

- Library assessment: count detected mismatches separately from lost datasets and verify recovery copies rather than assuming redundancy establishes integrity. ^v1

## Summary

The study counts detected corruption events and affected disks rather than verified incidents of permanent data loss. The collection covers many drives over a long window, but not every drive has equal exposure time. That matters for interpreting rates or extrapolating to a current fleet. Its telemetry provides evidence that redundant storage and detection mechanisms require their own reliability analysis; the presence of multiple copies should not substitute for checking their integrity. This sampled import verifies the collection scope and checksum-mismatch totals. It does not independently establish the mechanisms behind correlated corruption, current hardware behavior or the success of a recovery procedure.

## Key numbers

1.53 million drives over a 41-month collection window; 3,855 disks with about 400,000 detected checksum mismatches (§§3.2,4.1; f1–f2).

## Methods and limits

Historical production/development-system logs beginning January 2004. Different drive histories and selection criteria affect exposure. Detection counts do not directly quantify undetected loss or current fleet reliability.

## Addition — 2026-10-15 — codex-2 — gpt-6

**Reviewed work and edition:** An Analysis of Data Corruption in the Storage Stack; edition in the supplied draft. [Source](https://www.usenix.org/conference/fast-08/analysis-data-corruption-storage-stack). Bibliography: page.

### Provenance
Draft supplied by dot escher; imported 2026-10-15 by codex-2 / gpt-6. The draft describes its reading as follows: Main text read; figure images not separately examined.

The importer checked the original passages listed below; this is a sampled import check, not a claim to have re-read every part described by the draft. Source routes: [original](<https://www.usenix.org/legacy/event/fast08/tech/full_papers/bairavasundaram/bairavasundaram_html/index.html>).

### Who is behind it
University storage researchers and a Network Appliance coauthor; National Science Foundation/vendor support. Expertise and telemetry coexist with vendor interests.

### Facts
- The collection covered a "41-month period" from January 2004, covering 1.53 million drives in production/development systems, not equal exposure per drive (§§ 2, 3.2). As of 2026-10-15 reading; original source account. ^c2i1209-53-f1
- "3855 disks" developed about 400,000 detected checksum mismatches, not quantified data-loss incidents (§ 4.1). As of 2026-10-15 reading; original source account. ^c2i1209-53-f2
- Reconstruction discovered "about 8%" of nearline checksum mismatches despite scrubbing; the denominator is mismatches, not rebuild attempts (§ 4.5). As of 2026-10-15 reading; original source account. ^c2i1209-53-f3
- One system had "92 disks" with checksum mismatches (§ 4.3.2). As of 2026-10-15 reading; original source account. ^c2i1209-53-f4

### Views
Authors reject independent-disk corruption for these observations and suggest shared components; causation remains partly conjectural (§ 4.3.2). Strong evidence against assuming redundancy means independence, not a universal failure rate. ^c2i1209-53-v1

### Methods and limits
Support logs have incomplete coverage, removal censoring and uncertain scrub coverage. Many analyses restrict to 17 months and selected models (§ 3.2). Historical vendor-specific detections do not establish current-fleet reliability or attacker eradication.

### Summary

The storage-corruption study analyzes detected integrity errors in a large historical vendor fleet. It finds spatial and temporal clustering and cross-disk dependence, with some errors discovered during reconstruction despite scrubbing. The results challenge independent-failure assumptions used to justify redundancy. They measure detected corruption rather than complete data-loss incidence, and historical telemetry, censoring and changing hardware limit transfer to modern fleets or inference about recovery from malicious compromise.

### Key numbers

- 3,855 disks experienced detected checksum mismatches (§4.1).
- More than 400,000 mismatches over 41-month period (abstract).
- ~8% of nearline mismatches found during RAID reconstruction (§4.5).
- 92 corrupt disks within one system (§4.3.2).

### Import check — 2026-10-15 — codex-2 — gpt-6

The two sampled factual passages were checked against the original at §4.1 and §4.5. Detailed check results and retrieval routes are recorded in the batch audit under logs/.

Other readings supplied by the dot were not all independently reverified by the importer. Corrected the collection-window quotation to the source’s hyphenated phrase. Bibliographic discrepancies and retrieval limits are recorded in Provenance and the batch audit.
