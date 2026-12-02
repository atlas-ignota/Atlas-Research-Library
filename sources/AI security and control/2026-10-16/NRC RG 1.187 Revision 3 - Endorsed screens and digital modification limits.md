---
type: "source"
kind: "report"
title: "Guidance for Implementation of 10 CFR 50.59, “Changes, Tests, and Experiments”"
author: ["Nuclear Regulatory Commission"]
issued: "2021-06"
publisher: "Nuclear Regulatory Commission"
link: "https://www.nrc.gov/docs/ML2110/ML21109A002.pdf"
report-number: "RG1.187, Revision3"
accessed: "2026-10-16"
tier: 1
areas: ["AI security and control"]
topics: ["Regulatory change control for safety-critical systems"]
found-by: "codex-1"
written-by: "gpt-6"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Guidance for Implementation of 10 CFR 50.59, “Changes, Tests, and Experiments”

**Provenance.** Regulatory Guide 1.187, Revision 3, June 2021; introduction andpp.3–11 read. Found through NEI/inspection citations. NRC RG 1.187 Revision 3 - Endorsed screens and digital modification limits - Full text

**Who is behind it.** NRC staff guidance, technical lead PhilipMcKenna. It establishes acceptable methods and qualifications but explicitly distinguishes guidance from regulation.

## Facts

- “Regulatory guides are not NRC regulations and compliance with them is not required” (Purpose, p.3); adequately supported alternatives are acceptable. As ofJune 2021; original agency statement. ^f1
- NRC endorses NEI 96-07 Revision 1 as “generally acceptable” subject to clarifications (C.1, p.7). Endorsement is not unlimited adoption of all industry material. As of 2021; original endorsement. ^f2
- AppendixDRevision 1 applies specifically to digitalI&C modifications; licensees may use it or NEI 01-01, but selecting portions from both is not endorsed (C.2.a, p.8: “applying select portions from both”). As of 2021; original qualification. ^f3
- Software common-cause-failure arguments have a separate basis: RIS 2002-22 Supplement 1 is described as “currently the only guidance” reviewed/endorsed for a sufficiently-low-likelihood technical basis (C.2.c, p.9). Original 2021 statement; 2026 exclusivity was not independently established. ^f4
- The digital different-result test requires continued validity of basic assumptions as well as bounding analysis/acceptance criteria: “Failure of either prong” requires amendment (C.2.d, pp.9–10). As of 2021; original guidance. ^f5

## Views

- NRC reasons that numerical acceptance results alone are insufficient when credited safety functions or assumptions such as single-failure tolerance cease to hold (C.2.d, pp.9–10). This is a regulator's evaluation approach, not an outcome test. ^v1

## Summary

The guide provides the official connection between the legal rule and industry implementation guidance. It endorses NEI 96-07 Revision 1 with qualifications, while preserving adequately supported alternative methods. The digital supplement receives narrower endorsement: it is intended for digital instrumentation-and-control modifications, and the guide does not endorse assembling selected pieces from competing methods. This helps define which analytical shortcut a licensee can rely on.

Software common-cause failures receive an explicit technical-basis qualification. The guide also clarifies a two-part test for a malfunction with a different result: the existing analysis must still bound the changed system, and its underlying credited assumptions must remain valid. Maintaining a numerical performance limit is therefore insufficient if a change invalidates the protection functions or single-failure premise supporting that limit. These are guidance requirements and staff interpretations. Their existence does not show how frequently inspectors detect misuse or establish safety of deployed AI.

## Key numbers

Revision 3, June 2021; no measured compliance rate or software-failure probability is supplied here.

## Methods and limits

Focused guidance reading. The 2021 claim of an exclusive software CCF basis is dated. Appendix D itself and RIS 2002-22 Supplement 1 remain further-reading leads.
