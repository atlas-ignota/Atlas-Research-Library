---
type: "source"
kind: "report"
title: "AT&T Inc. Form 8-K — Item 1.05 Material Cybersecurity Incidents (July 12, 2024)"
author: ["AT&T Inc."]
issued: "2024-07-12"
publisher: "U.S. Securities and Exchange Commission"
link: "https://www.sec.gov/Archives/edgar/data/732717/000073271724000046/t-20240506.htm"
accessed: "2026-10-16"
tier: 3
areas: ["AI infrastructure security"]
topics: ["Machine-identity abuse detection and cloud monitoring"]
found-by: "codex-2"
written-by: "gpt-6 (Codex; exact serving variant not exposed)"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# AT&T Inc. Form 8-K — Item 1.05 Material Cybersecurity Incidents (July 12, 2024)

**Provenance.** Read the original SEC-hosted filing through fetch-source after searching victim accounts of the 2024 Snowflake campaign. The document filename/cover uses May 6, but the signed filing date is July 12, 2024. The filing calls the host a third-party cloud platform rather than naming Snowflake.

**Who is behind it.** AT&T's signed securities disclosure, with an incident-response investigation and external experts. Legally consequential first-party report; reputational incentives and a deliberately narrow public account.

## Facts

- Awareness came from an attacker claim: "learned that a threat actor claimed to have unlawfully accessed and copied AT&T call logs" on April 19, 2024 (Item 1.05). As of July 12, 2024; original victim account. This is not credited to a security-monitoring alert. ^f1
- Investigators date exfiltration "between April 14 and April 25, 2024" (Item 1.05). As of July 12, 2024; original retrospective findings. April 14→19 is five calendar days to awareness of a claim; it does not establish five-day detector latency or a stop on April 19. ^f2

## Views

- AT&T believes its cloud workspace was unlawfully accessed based on its investigation (Item 1.05); the filing gives no confidence interval, identity subtype or specific stolen-credential mechanism. ^v1

## Detection measures and limits

Ground truth is AT&T's internal investigation after learning of a threat actor's claim. The claim's communication route and whether the actor directly contacted AT&T are unstated. Detection rate, false-alarm rate and monitoring TTD are unreported. This filing does not isolate service accounts or API keys; retain as a warning against assigning the general Snowflake incident population to machine identities. [[Snowflake customer credential theft campaign (Mandiant 2024)]] supplies a separate campaign-level responder account, not proof of this particular account's identity class.
