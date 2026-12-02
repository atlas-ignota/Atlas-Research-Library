---
type: source
kind: article
title: "Russian hackers attempted to cut electricity supply to many Ukrainians"
author: ["State Service of Special Communications and Information Protection of Ukraine"]
issued: 2022-04-13
publisher: "SSSCIP"
link: "https://cip.gov.ua/en/news/rosiiski-khakeri-namagalisya-pozbaviti-dostupu-do-elektroenergiyi-znachnu-kilkist-ukrayinciv"
accessed: 2026-10-17
tier: 1
areas: ["Cyber and infrastructure resilience"]
topics: ["Electric-grid cyber incident reporting and observed impacts"]
found-by: "codex-1"
written-by: "gpt-6"
bib: page
retracted: false
license: "CC BY 4.0 (site footer; unless otherwise stated)"
status: unreviewed
standing: noncanonical
---

# Russian hackers attempted to cut electricity supply to many Ukrainians

**Provenance.** SSSCIP's official English account of a joint briefing by Viktor Zhora and Farid Safarov, found via the agency's Telegram and recovered from its public article API. Read both English and Ukrainian versions. Canonical webpage needs JavaScript; API: https://cip.gov.ua/services/cm/api/articles/rosiiski-khakeri-namagalisya-pozbaviti-dostupu-do-elektroenergiyi-znachnu-kilkist-ukrayinciv?lang=en (Accept-Language: en). Published April 13, distinct from the April 12 technical advisory. April 2022 grid attempt containment and sensors - SSSCIP briefing - Full text.

**Who is behind it.** SSSCIP reports its deputy head's and the deputy energy minister's statements. Original government account of its own response; neither independent outage measurement nor a utility postmortem. Wartime public reassurance is an institutional interest.

## Facts

- Zhora says CERT-UA "received information about a potential attempt to compromise the IT system" at a regional distribution company; detected malware was to activate late on April 8 (paragraph 2). Original official account, as of 2022-04-13. English gives no alert day; the Ukrainian counterpart says the preceding week. ^f1
- Some IT systems were already affected: "a part of the IT infrastructure had already been affected by the time we intervened" (paragraph 3). Original Zhora statement; as of 2022-04-13. ^f2
- Containment and IT recovery proceeded together: "alongside prevention of the malware spreading, our specialists were working on its recovery" (paragraph 3). Original Zhora statement; as of 2022-04-13. No recovery timestamps or engineering procedure. ^f3
- Zhora reports: "No signs of power outages were detected" (paragraph 3). Original government outcome claim; as of 2022-04-13. Narrower than instrumented proof that every customer had continuous supply. ^f4
- Other energy companies and international partners were informed: "We informed our international partners and other related energy companies" (paragraph 6). Original completed-notification claim; as of 2022-04-13. ^f5
- Safarov describes installation in progress: "Sensors are being installed to enable CERT-UA specialists to see indicators of compromise beforehand and prevent possible attacks" (final paragraph). Original programme claim; as of 2022-04-13. No sites, installed denominator, commissioning dates or measured detection improvement. ^f6

## Views

- Safarov prioritizes joint monitoring by the ministry, SSSCIP and SBU and "24/7 teamwork, once a compromise is detected" (final paragraph). Deputy minister's operational recommendation; no comparative effectiveness estimate. ^v1
- The briefing assesses Sandworm responsibility with high probability, without a quantified likelihood or independently reproduced attribution. ^v2

## Summary

The briefing describes an interrupted attack at an unnamed regional distributor. Its useful addition to the CERT-UA advisory is acknowledgement of IT damage already present when responders intervened. Zhora describes containment and recovery of affected IT in parallel, with the stated purpose of preserving electricity service. He reports no detected power outages. This distinguishes a prevented customer blackout from disruption and recovery inside the utility, without giving a customer restoration-time estimate.

Safarov describes pre-emptive monitoring by the ministry, SSSCIP and SBU and sensor installation underway to expose indicators to CERT-UA. That is evidence of a reported deployment programme. The briefing does not say installation began because of this attack, was completed at the victim, or stopped the April payload. It separately reports notifying peers and partners. Broader event and DDoS counts have different populations and are not used as customer-impact evidence here.

## Key numbers

April 8: intended activation (f1). April 13: publication, not intervention or restoration completion. No customer count, outage hours or deployed sensor count established.

## Methods and limits

Official briefing summary; no utility switching log, IT repair record or independent outage data. Installation in progress is not a completed victim-specific correction. The official English and Ukrainian versions differ slightly in temporal detail.
