---
type: source
kind: report
title: "Threat Actors Exploit Multiple Vulnerabilities in Ivanti Connect Secure and Policy Secure Gateways"
author: ["Cybersecurity and Infrastructure Security Agency","Federal Bureau of Investigation","Multi-State Information Sharing & Analysis Center","Australian Signals Directorate","National Cyber Security Centre (United Kingdom)","Canadian Centre for Cyber Security","National Cyber Security Centre (New Zealand)","CERT NZ"]
issued: 2024-02-29
publisher: "CISA and international partners"
link: "https://www.cisa.gov/news-events/cybersecurity-advisories/aa24-060b"
report-number: "AA24-060B"
accessed: 2026-10-13
tier: 1
areas: ["AI infrastructure security"]
topics: ["Verifying a threat is gone after eviction or eradication","Malware cleanup tests and recurrence evidence"]
found-by: "codex-1"
written-by: "gpt-6"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# Threat Actors Exploit Multiple Vulnerabilities in Ivanti Connect Secure and Policy Secure Gateways

**Provenance.** Joint advisory read from [coauthor ASD's PDF](https://www.cyber.gov.au/sites/default/files/2024-03/aa24-060b-threat-actors-exploit-multiple-vulnerabilities-in-ivanti-connect-secure-and-policy-secure-gateways_published.pdf), pp.1–5 and Appendix A, p.10. CISA access was refused. Version history confirms February 29 initial release.

**Who is behind it.** Government response agencies plus MS-ISAC, with acknowledged Ivanti, Mandiant and Volexity contributions. Separates field-response evidence from CISA's closed-network product evaluation.

## Facts

- CISA found webshells on appliances with "no file mismatches according to the ICTs" (p.4; early 2024 incidents). Original agency response observation contradicting clean integrity-tool results. ^f1
- Appendix A reports root persistence through resets/upgrades, producing the "illusion of a clean installation" (p.10). Original laboratory evaluation of version 22.3R1 Build 1647, not a population field rate. ^f2
- Evaluation recovered credentials for previously authenticated users from "backups of the data.mdb database files" (p.10). Original lab result; stale credential material expands scope beyond active sessions. ^f3

## Views

- Agencies recommend assessing reset devices as potentially retaining dormant root-level access and considering whether to continue using them (p.2). Precautionary assessment based on field incidents and lab work; no quantified probability. ^v1

## Summary

**Library interpretation.** This is unusually direct evidence about the weakness of a verification surface. The sensor output said files matched, while forensic investigation found a webshell. The failure concerns the relationship between the observation and the claim accepted from it.

A stop exercise can adopt that structure without importing the vulnerability itself. Supply a surviving capability outside the sensor's coverage, or let the adversary alter the measurement basis, then require a separate observation to discover the discrepancy. The acceptance criterion should name what was checked and why the checker remains trustworthy.

The lab evaluation also shows why a named recovery operation is not a sufficient endpoint. A reset can complete correctly according to its own workflow while leaving another storage or restoration path relevant to the adversary. Recovery assurance needs to cover that path explicitly.

The paired [[Cutting Edge Part 3 - Ivanti exploitation and persistence attempts]] reports an observed attempt that failed because of version-key mismatch. That contrast is informative: a possible persistence route, a lab demonstration and a successful field survivor are different claims.

Nothing here establishes how often a previously declared complete eviction failed across organizations. It establishes concrete reasons to distrust a clean scan or completed reset when used as a broader assurance claim.

## Key numbers

- Appendix A: virtual-appliance version 22.3R1 Build 1647; closed network with AD.
- No count of failed evictions or trial success fraction.

## Methods and limits

Agency field forensics and separate lab evaluation. Public appendix demonstrates credential extraction and asserts persistence findings; no raw reset-trial series or population denominator. Lab result is not proof of reset survival in every appliance/version.

## Full-text extraction — 2026-10-13

