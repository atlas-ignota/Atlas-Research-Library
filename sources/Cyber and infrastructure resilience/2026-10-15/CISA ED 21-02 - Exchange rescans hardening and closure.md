---
type: source
kind: report
title: "ED 21-02: Mitigate Microsoft Exchange On-Premises Product Vulnerabilities (Closed)"
author: ["Cybersecurity and Infrastructure Security Agency"]
issued: 2021-03-03
publisher: "CISA"
link: "https://www.cisa.gov/news-events/directives/ed-21-02-mitigate-microsoft-exchange-premises-product-vulnerabilities-closed"
report-number: "Emergency Directive 21-02; Supplemental Directions v1–v2; closed 2026-01-08"
accessed: 2026-10-15
tier: 1
areas: ["Cyber and infrastructure resilience"]
topics: ["Federal cyber directives and verified remediation"]
found-by: "codex-1"
written-by: "gpt-6"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# ED 21-02: Mitigate Microsoft Exchange On-Premises Product Vulnerabilities (Closed)

**Provenance.** Official consolidated directive, March 31 / April 13 supplements and January 8, 2026 closure banner. Read original action branches, supplemental background, repeated scans, hardening, deadlines and reporting. Found through GAO and the CISA retirement notice. The current page's supplement labels/content are inconsistent: its V2/April 13 heading precedes the earlier April 5 scan requirements, while its V1/March 31 heading precedes text about updates released April 13. Requirements are identified here by their content and operative dates; the full text preserves the source's headings. Full text: CISA ED 21-02 - Exchange rescans hardening and closure - Full text.

**Who is behind it.** Issuing agency CISA specifies mandatory federal civilian action. Its assessment of the initial response is self-reporting; the published page does not give underlying federal server inventories or scan results.

## Facts
- Agencies finding compromise, or lacking forensic expertise, were to "Immediately disconnect" Exchange servers; initial status reports were due noon EST March 5, 2021 (original Required Actions 3 and 5). As of March 3, 2021; original conditional order, not all servers unconditionally rebuilt. ^f1
- Although CISA described the initial response as successful, supplemental directions sought "compromises that may remain undetected" (supplemental Background). As of March–April 2021; original CISA rationale for additional forensics, not a count of newly discovered federal compromises. ^f2
- Follow-up scans were required "Weekly, for four weeks" and hardening by noon EDT June 28; new April updates were due 12:01 a.m. EDT April 16 or servers had to be removed (supplemental Forensic Triage, Hardening Requirements and Deploy Microsoft Updates sections). As of April 13, 2021; original deadlines and repeated-check requirement; see the supplement-heading inconsistency in Provenance. ^f3
- The closure notice transitions the CVE remediation duties to "BOD 22-01" (January 8, 2026 banner). As of January 2026, displayed October 15; original administrative transfer of continuing remediation requirements, not a published clean-fleet certification. ^f4

## Views
- CISA argues that powerful Exchange privileges and potentially sensitive information warrant hardening, least privilege and retained logs (supplemental Hardening Requirements). No confidence estimate or measured reduction in residual compromise is supplied. ^v1

## Summary
The original Exchange directive used a decision tree. Agencies with forensic expertise first collected and examined evidence; systems without indicators could be patched. Systems with indicators, and agencies unable to perform the required triage, had to disconnect. Reconnection was initially prohibited pending further guidance, while agencies reported their status.

The supplements then required a second look. Agencies ran Microsoft's scanning and log-analysis tools, repeated the malware scan weekly for four weeks, reported positive findings, and implemented network, identity, software-support and logging protections. June 28 was the hardening deadline. The April revision added a rapid deadline for new Microsoft security updates. This sequence shows why initial patch-or-disconnect success was insufficient to close the response: unknown earlier compromise and excessive privileges remained plausible pathways.

GAO later reported that all 23 civilian CFO Act agencies had performed initial triage and patched or disconnected affected servers. DHS separately reported 100% of reported Exchange instances updated or disconnected by August, but only 84% of hosting agencies reporting their hardening status. The directive itself supplies none of the denominators or scan outcomes needed to translate those administrative claims into eradication rates.

The January 2026 closure moved the named CVE obligations into the standing Known Exploited Vulnerabilities process. It did not announce how many server rebuilds had occurred, identify how many compromises were found on repeat scans, or show that every agency had finished by the relevant historical deadlines.

## Key numbers
- March 5 noon EST: original reporting; April 5 noon EDT: initial supplemental tool results.
- Four weekly repeat scans; April 16, 2021 12:01 a.m. EDT patch/removal deadline; June 28 noon EDT hardening deadline (f3).
- January 8, 2026 closure and transfer to BOD 22-01 (f4).

## Methods and limits
Requirements and closure status only. The page consolidates multiple editions; dates refer to their original contexts. No per-agency compliance dates, absolute patch/disconnection counts, repeated-scan detections or rebuild/replacement totals. The promised April 5, 2021 cross-agency status report was directed to DHS and OMB; no public copy was located in this run.
