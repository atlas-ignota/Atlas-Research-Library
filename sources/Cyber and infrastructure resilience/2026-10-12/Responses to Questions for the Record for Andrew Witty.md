---
type: source
kind: testimony
title: "Responses to Questions for the Record for Andrew Witty"
author: ["Witty, Andrew","UnitedHealth Group"]
publisher: "U.S. Senate Committee on Finance"
link: "https://www.finance.senate.gov/imo/media/doc/responses_for_questions_for_the_record_to_andrew_witty.pdf"
accessed: 2026-10-12
tier: 1
areas: ["Cyber and infrastructure resilience"]
topics: ["Shared-provider compromise and cascading service failure","Shared infrastructure suppliers and fallback capacity"]
found-by: "codex-1"
written-by: "gpt-6; full-text pass by claude-opus-5-5"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# Responses to Questions for the Record for Andrew Witty

**Provenance.** Written follow-up answers read by the parallel reader; 45-page PDF. No document issue date displayed; answers include May 15, 2024 data. On 2026-10-12 the full-text pass checked f1, f2 and v1 against the PDF; all match (the answer to Q11 on pp. 6–7). The same rebuild account recurs in the answers to Q28 and Q46 (pp. 21, 33), and the "two alternative channels" advice recurs on pp. 33 and 37. Addition on dating: the answers also cite "data current as of June 2024" (p. 36) and say timely filing requirements will resume "on June 15" (p. 38), so the document was submitted in about June 2024, not just after May 15. Key numbers now give page locations, and Summary and Methods and limits were expanded. Full text: Responses to Questions for the Record for Andrew Witty - Full text.

**Who is behind it.** UnitedHealth's own explanation of Change's recovery, submitted after congressional questioning.

## Facts
- "Change Healthcare was able to use backups dated prior to the incident" (p. 6), restoring into a rebuilt environment with credential rotation, scanning and validation. As of the 2024 response; original account. ^f1
- About 11,000 clean devices were reissued, mostly within two weeks (pp. 6–7); alternatives included "Optum’s back-up system" (p. 7). As of the response; original operator account. ^f2

## Views
- UnitedHealth encourages customers to maintain "at least two alternative channels" (p. 7); recommendation, not measured adoption. ^v1

## Summary
Usable backups did not yield instant operational recovery. Clean infrastructure, testing and client reconnection introduced additional work; surviving platforms and competitor channels provided partial substitution.

This 45-page document gives UnitedHealth Group's written answers to 64 numbered follow-up questions from Senate Finance Committee members after the 1 May 2024 hearing. Many answers repeat stock paragraphs about the company's security programme, provider funding and breach notification. Several, though, add detail not in the oral testimony. On the attack: the entry server was a legacy Change Healthcare system, acquired in late 2022 and not yet brought up to UnitedHealth's MFA standard. The ransomware hit both Windows and ESXi systems. The attacker reached the Active Directory server through privilege escalation and exfiltrated data between 17 and 20 February. UnitedHealth confirms that it paid the demanded $22 million ransom in bitcoin.

On recovery, the central answer (Q11) says Change had redundant servers and separate data centres, but the ransomware affected many systems. Backups dated before the incident were usable. They were restored into a newly built environment, and each service had to pass key and credential rotation, scanning by at least two vendors, security testing and validation before going back into production. About 11,000 clean devices were reissued to staff and contractors. Meanwhile some traffic was carried by Optum's back-up system, Optum's iEDI claims portal and a new Optum Rx pharmacy portal, and some clients were rerouted to competitors. By the time of the answers, roughly 90% of Change's functionality had been restored and 99% of pre-incident system-wide volumes were flowing. About $7 billion had been advanced to providers as of 15 May. The company now advises clients to keep at least two alternative channels.

## Key numbers
- Approximately 11,000 clean devices reissued, the majority delivered over a two-week period (pp. 6–7); f2.
- Roughly 90% of Change Healthcare's functionality restored across major platforms and products; 99% of pre-incident system-wide volumes flowing (p. 23).
- Pharmacy claims services back for 99.8% of pharmacies as of late April (p. 28).
- About $7 billion advanced to providers as of May 15; more than 14,000 unique TINs funded (p. 5).
- Data exfiltrated February 17–20, 2024, after initial access on February 12 (p. 9).
- Ransom of $22 million paid in bitcoin (p. 40).

## Methods and limits
No independent verification of backup completeness or alternative capacity. Individual recovery phases should not be extrapolated into complete customer restoration. Many answers are boilerplate repeated across questions and do not address what was asked; for example, the questions on HITRUST auditors (Q10) and memory-safety risks (Q12) get generic programme descriptions. The document is undated, and its figures run from mid-May to June 2024. The restoration percentages are the company's own and are not defined further.
