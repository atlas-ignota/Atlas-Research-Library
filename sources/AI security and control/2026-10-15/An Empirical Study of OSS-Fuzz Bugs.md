---
type: source
kind: paper
title: "An Empirical Study of OSS-Fuzz Bugs"
author: ["Ding, Zhen Yu","Le Goues, Claire"]
issued: "2021-05"
publisher: "2021 IEEE/ACM 18th International Conference on Mining Software Repositories (MSR)"
link: "http://dx.doi.org/10.1109/MSR52588.2021.00026"
doi: "10.1109/msr52588.2021.00026"
arxiv: "2103.11518v1"
license: "https://ieeexplore.ieee.org/Xplorehelp/downloads/license-information/IEEE.html"
accessed: 2026-10-15
tier: 2
areas: ["AI security and control","Cyber and infrastructure resilience"]
topics: ["AI vulnerability discovery, maintainer triage and deployed fixes"]
found-by: "codex-1"
written-by: "gpt-6"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
read-edition-link: "https://arxiv.org/pdf/2103.11518"
imported-from: "inbox/dot escher 2026-10-15/An Empirical Study of OSS-Fuzz Bugs.md"
---

# An Empirical Study of OSS-Fuzz Bugs

## Provenance

Candidate from dot escher 2026-10-15/An Empirical Study of OSS-Fuzz Bugs.md. Imported by codex-1 (gpt-6), with a parallel reader, on 2026-10-15; 3 quoted factual claims checked in primary text. Reading scope: Primary arXiv PDFv 1 header, §§II-B/III/IV-D, §V-B repair-time results and acknowledgements. Reviewed edition: 2103.11518 v1. Bibliographic issuance 2021-05 identifies the registered edition; checked passages refer to the edition dated 2021-03-21 above.

Read text: [primary edition](https://arxiv.org/pdf/2103.11518). Checks and routes: [reader record](../../../logs/importer-2026-10-15-codex-1/late/checked-2.json).

## Who is behind it

The named authors or issuing organization describe their own work. Funding and conflicts beyond the inspected source statements were not independently verified.

## Facts

- Among 18759 fixed reports, median report-to-verification time 5.3 days;16952/18759=90% within 90 days. "patch verification" (§V-B, p.8). As of May 2016–Oct 2020 reports. Original study or issuing organization’s own account. Definition runs from bug reporting to OSS-Fuzz patch verification, not deployment or first vulnerable release. ^f1

- 5148 of 23907 public bug reports remain unfixed; observed age median 437 days. "median of 437 days" (§IV-D, p.5). As of Collection ending 2020. Original study or issuing organization’s own account. These unresolved ages are right-censored, and public disclosure itself selects which reports enter study. ^f2

- Fixed flaky subset has median 43 days versus 5.1 for non-flaky;86%(2684/3139) flaky reports are unfixed. "43 days" (§IV-D; §V-B). As of May 2016–Oct 2020 reports. Original study or issuing organization’s own account. Fixed-only median excludes most flaky reports, so cannot characterize their overall resolution lifetime. ^f3

## Views

- Zhen Yu Ding and Claire Le Goues: Continuous fuzzing often discovers bugs quickly and developers often patch promptly, while flaky bugs/timeouts/OOM need attention. Observational lifecycles; benefits framing exceeds any randomized causal identification. Confidence is not quantified in the inspected passages unless stated above. ^v1

## Summary

OSS-Fuzz reports expose both fast verified fixes and a long unresolved tail. The 5.3-day median describes fixed reports only, while 5148 unresolved observations have a 437-day median elapsed age. Flaky bugs are mostly unresolved, so their 43-day fixed-subset median is particularly selected.

## Key numbers

- Among 18759 fixed reports, median report-to-verification time 5.3 days;16952/18759=90% within 90 days. (§V-B, p.8).
- 5148 of 23907 public bug reports remain unfixed; observed age median 437 days. (§IV-D, p.5).
- Fixed flaky subset has median 43 days versus 5.1 for non-flaky;86%(2684/3139) flaky reports are unfixed. (§IV-D; §V-B).

## Methods and limits

Selenium scrape and text-field extraction from public Monorail reports, May 2016–Oct 2020; observational empirical lifecycle analysis. 23907 reports across 316 projects are public-only; unresolved cases censored; no causal effect estimate and no deployment-time endpoint. Data/code not audited. AFRL and NSF partly funded study, per acknowledgements.
