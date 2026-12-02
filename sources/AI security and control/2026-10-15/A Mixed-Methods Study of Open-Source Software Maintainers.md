---
type: source
kind: paper
title: "A Mixed-Methods Study of Open-Source Software Maintainers On Vulnerability Management and Platform Security Features"
author: ["Ayala, Jessy","Tung, Yu-Jye","Garcia, Joshua"]
issued: "2024-09-12"
publisher: "arXiv"
link: "http://arxiv.org/abs/2409.07669"
doi: "10.48550/arXiv.2409.07669"
arxiv: "2409.07669"
license: "CC BY 4.0"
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
read-edition-link: "https://arxiv.org/html/2409.07669v2"
imported-from: "inbox/dot escher 2026-10-15/A Mixed-Methods Study of Open-Source Software Maintainers.md"
---

# A Mixed-Methods Study of Open-Source Software Maintainers On Vulnerability Management and Platform Security Features

## Provenance

Candidate from dot escher 2026-10-15/A Mixed-Methods Study of Open-Source Software Maintainers.md. Imported by codex-1 (gpt-6), with a parallel reader, on 2026-10-15; 3 quoted factual claims checked in primary text. Reading scope: Primary v2 header/affiliation; §3 recruitment/sampling, Table 2 listing/interview counts, §6.2 proposed LLM applications. Reviewed edition: 2409.07669 v2. Bibliographic issuance 2024-09-12 identifies the registered edition; checked passages refer to the edition dated 2025-02-03 above.

Read text: [primary edition](https://arxiv.org/html/2409.07669v2). Checks and routes: [reader record](../../../logs/importer-2026-10-15-codex-1/late/checked-2.json).

## Who is behind it

UC Irvine software-security researchers with related OSS studies; security-adoption framing, not an effectiveness trial.

## Facts

- Listing survey had 80 participants;35 volunteered for interviews,25 scheduled,22 attended. "3 were no-shows, resulting in 22 interviews" (§3.2.1). As of 2024 data; v2 Feb 3 2025. Original study or issuing organization’s own account. Interviews are nested volunteers, not a second independent replication. ^f1

- Time shortage was mentioned by 25/80 listing respondents; noise by 24/80. "Lack of time" (Table 2; §§5 discussion). As of 2024 data; v2 Feb 3 2025. Original study or issuing organization’s own account. Table separates listing L and interview I counts; these are free-list mentions, not prevalence or observed repair rates. ^f2

- Assisted triaging was requested by 39/80 listing respondents. "Assisted triaging" (Table 2). As of 2024 data; v2 Feb 3 2025. Original study or issuing organization’s own account. Interview count is 9, distinct from listing 39. Automation demand is not proof of LLM benefit. ^f3

## Views

- Jessy Ayala, Yu-Jye Tung and Joshua Garcia: Future work could use LLMs to interpret reports and generate patches, but misinterpretation, inaccurate patches and regressions are concerns. §6.2; recommendation rather than evaluated time saving. Confidence is not quantified in the inspected passages unless stated above. ^v1

## Summary

UC Irvine researchers survey 80 maintainers of previously vulnerable GitHub projects and interview 22 volunteers from that group. Many mention time pressure/noise and want assisted triage. These findings expose adoption and workflow needs, while the recruitment frame, optional mentions and nested interviews limit population inference.

## Key numbers

- Listing survey had 80 participants;35 volunteered for interviews,25 scheduled,22 attended. (§3.2.1).
- Time shortage was mentioned by 25/80 listing respondents; noise by 24/80. (Table 2; §§5 discussion).
- Assisted triaging was requested by 39/80 listing respondents. (Table 2).

## Methods and limits

Free-list survey Apr–Jul 2024 and semi-structured interviews May–Aug 2024; qualitative coding and mention counts, no effectiveness intervention. Recruitment starts with recent severity-stratified GitHub advisories then sanctions/contact filtering;1920 is the potential-project frame before public-contact exclusion, not sent invitations. Response rate unestablished. Self-reported free listing and volunteer follow-up.
