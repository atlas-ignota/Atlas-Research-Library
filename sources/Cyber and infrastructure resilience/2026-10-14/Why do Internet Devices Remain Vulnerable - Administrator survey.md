---
type: source
kind: paper
title: "Why do Internet Devices Remain Vulnerable? A Survey with System Administrators"
author: ["Bondar, Tamara", "Assal, Hala", "Abdou, AbdelRahman"]
issued: 2023
publisher: "Proceedings 2023 Workshop on Measurements, Attacks, and Defenses for the Web"
link: "http://dx.doi.org/10.14722/madweb.2023.23043"
doi: "10.14722/madweb.2023.23043"
accessed: 2026-10-14
tier: 2
areas: ["Cyber and infrastructure resilience"]
topics: ["Exposed industrial devices and owner notification"]
found-by: "codex-1"
written-by: "gpt-6"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# Why do Internet Devices Remain Vulnerable? A Survey with System Administrators

**Provenance.** Primary MADWeb 2023 survey paper, found through searches for notification nonresponse and uncompleted remediation. Read methods, results, limitations and discussion in the 14-page proceedings PDF. Bibliography and retraction status were checked with `bib` on 2026-10-14. The PDF dates the workshop March 3, 2023; data collection was in 2020–2021.

**Who is behind it.** Carleton University researchers studying usable security, network security and administrators' decisions. This is an academic survey, not vendor marketing or a CISA evaluation. It reports administrators' perspectives; identities and employment were not independently confirmed. Funding was not stated in the read paper. Respondents selected themselves from a very large contact pool, so unusually interested or dissatisfied administrators may be overrepresented.

## Facts

- Recruitment used Censys software banners and WHOIS contacts: "13,191" unique email addresses received invitations; 92 surveys were returned and 89 retained (§IV.A, p. 4; §IV.D, p. 5). Original study, data collected 2020–2021. Nine vulnerabilities were used for recruitment; responses linked to seven. ^f1
- Forty respondents said they "remediated or attempted to remediate" the issue; 45 had not, of whom 30 planned action and 12 did not (§V.A, p. 6; Table V, p. 7). Original self-reports, 2020–2021. Completion, failed attempts and later intentions are distinct, and the study did not verify subsequent repairs. ^f2
- A test combining completed/attempted remediation and future plans found no significant association with prior awareness: "p = 0.757, N = 80" (§V.A, p. 6). Original statistical result, 2020–2021; not a randomized test of notification effects. ^f3
- Respondents rated "Compatibility issues" among the leading barriers, alongside third-party dependency; compatibility was rated significantly more important than limited knowledge of the remediation process (§V.B, p. 7). Original survey result, 2020–2021; the pairwise result was not reproduced separately by completed versus uncompleted remediation groups. ^f4
- The qualitative analysis identifies "Politics" alongside lack of control over customer systems, cost-benefit judgments, resource constraints, complex remediation and legacy systems (§V.C, p. 8). Original analysis of respondent statements, 2020–2021; these are reported barriers, not measured causes of device outcomes. ^f5

## Views

- Bondar, Assal and Abdou argue for backwards-compatible fixes and decommissioning old systems, emphasizing compatibility over additional administrator training (§VI.A, p. 10). Their support is respondents' barrier ratings; confidence in a causal intervention ranking is limited because the study measures neither intervention effects nor verified repairs. ^v1
- The authors regard WHOIS contacts as an imperfect route to a responsible administrator: contacts can belong to a provider or another administrative domain (§VI.B, p. 10). Their survey and correspondence illustrate the mismatch; they do not estimate the probability that a particular PLC notification reaches its owner. ^v2

## Summary

This study asks why systems remain vulnerable after a technical remedy exists. It recruited administrators through Censys version information and WHOIS contacts, then surveyed their understanding, past efforts, plans and perceived barriers. Eighty-nine responses survived quality checks. The population concerns public-facing general server software, including SAP NetWeaver and Java, rather than a defined PLC or industrial-operator cohort.

The findings complicate the assumption that notification mainly solves an awareness deficit. Some respondents already knew about the issue but had not acted. Others said they had remedied it without previously knowing the named vulnerability. Respondents described dependencies, incompatibility, limited control over customer systems, management approval, downtime and a lack of personnel or documentation. A network contact can acknowledge a warning while lacking authority to repair the device behind it. These mechanisms make notification plus implementation assistance a reasonable research hypothesis.

The study does not establish that awareness has no effect. Its association test pools attempted fixes and future plans with remediation; it is cross-sectional, self-selected and small. The authors do not rescan systems to confirm repairs. Version-based recruitment can also mistake a backported patch for an unpatched vulnerability. Eighty-three percent of retained respondents were associated with critically rated vulnerabilities, so the recruitment achieved little balance across severities.

This is evidence about potential barriers and useful questions to ask owners, not an estimate of PLC fix rates or an explanation of CISA's 2021–2022 decline. The CISA cohorts have no linked survey or cross-tab connecting these barriers to apparent mitigations. A future notification evaluation should distinguish not receiving a warning, receiving it without technical authority, deciding against action, attempting an unsuccessful fix, and completing a verified change. This paper helps define those stages but does not supply their frequencies for industrial control systems.

## Key numbers

- 13,191 unique recruitment addresses; 92 returns; 89 retained responses (§IV.A/D, pp. 4–5; f1). Calculated retained-return ratio: 89/13,191 = 0.67%, not an email-delivery or owner-reach rate.
- 40 reported repair or attempted repair; 45 reported neither; 30 of those 45 planned action, 12 did not (§V.A/Table V, pp. 6–7; f2).
- Prior-awareness association test: p = 0.757, N = 80; plans count as positive outcomes (§V.A, p. 6; f3).

## Methods and limits

Anonymous online survey; random ordering of barrier questions; categorical and ordinal statistical tests with stated corrections; qualitative open coding by one researcher with team discussion. Small self-selected sample, unverified employment, severe-vulnerability skew, possible version-based false positives, and no post-contact outcome measurement. Null statistical significance does not establish equivalence or absence of a notification effect.

## Versions

[Proceedings page](https://www.ndss-symposium.org/ndss-paper/auto-draft-421/), [proceedings PDF](https://www.ndss-symposium.org/wp-content/uploads/2023/02/madweb2023-23043-paper.pdf), and [author-hosted copy](https://www.sce.carleton.ca/faculty/assal/assets/pdfs/Bondar2023_adminsSurvey_madweb.pdf) are the same work.
