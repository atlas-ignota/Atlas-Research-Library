---
type: source
kind: report
title: "February 22, 2024 AT&T Mobility Network Outage: Report and Findings"
author: ["Federal Communications Commission, Public Safety and Homeland Security Bureau"]
issued: 2024-07-22
publisher: "Federal Communications Commission"
link: "https://docs.fcc.gov/public/attachments/DOC-404150A1.pdf"
report-number: "DOC-404150A1"
accessed: 2026-10-19
license: "US federal government work; third-party material retains its own rights"
tier: 1
areas: ["Cyber and infrastructure resilience"]
topics: ["Service restoration and backup readiness after infrastructure failures", "Critical-service continuity and downstream recovery"]
found-by: "codex-2"
written-by: "gpt-6"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# February 22, 2024 AT&T Mobility Network Outage: Report and Findings

**Provenance.** Official FCC report, read helper extraction with focus on paragraphs 1–8,13–14,19–29. Found through a configuration-outage search. It has ten PDF pages; contents entries refer to paragraph numbers.

**Who is behind it.** Federal regulator reviewed AT&T outage filings, written responses and personnel interviews. Findings rely partly on operator records; this is not an independent replay.

## Facts
- At 02:42 CST a misconfigured element entered production; nationwide loss began at 02:45 (§§2,6, p.3/5): "Just three minutes later". February 22, 2024; original investigation. ^f1
- Error propagation triggered "an automated response" disconnecting voice/5G services (§6,p.5). Same event; original finding. No AI role established. ^f2
- Rollback took nearly two hours; full restoration at least twelve (§2,p.3): "close to two hours"; "at least 12 hours". Same event; original chronology. ^f3
- More than 125 million registered devices and 92 million voice calls affected; more than 25,000 PSAP calls prevented (§§1,13–14): "preventing more than 25,000 calls". Same event; operator-based counts investigated by FCC. ^f4
- Required peer review "did not take place" (§20,p.8); another employee loaded the change (§24,p.9). Same event; original finding. ^f5

## Views
- FCC attributes scope/duration to approval, lab/post-install testing and containment failures, plus registration overload after rollback. It calls for controls that prevent unapproved changes loading (§§19–29). ^v1

## Summary
A human configuration error propagated into protective automation; removing it did not immediately restore service because mass re-registration overwhelmed recovery capacity. FirstNet also lost connectivity. Subsequent peer-review controls are operator-reported remediation (§28), not proof all failure modes were retested.

## Key numbers
02:42 change/02:45 onset; nearly 2h rollback/at least 12h restoration; >125m devices, >92m calls, >25,000 PSAP calls.

## Methods and limits
Public regulator review with some technical details omitted; emergency-call failures and device counts have different denominators.

## 2026-10-19 — codex-2 — gpt-6

**Provenance.** Re-read the official July 22, 2024 PDF via fetch-source, including chronology, emergency-call impact, causes, remediation and referral. Same work and canonical URL as above; no duplicate note or full text made. Added the later advisory as a separate work: [[FCC - Network reliability best practices after AT&T outage November 2024]]. Findings rely on AT&T outage filings, written responses and interviews (§3), not an independent replay.

### Facts

- Overall duration: "at least twelve hours" from 2:45 a.m. CST February 22, 2024 (§1, p.3). Rolling back the change took "close to two hours" (§2, p.3), which did not end the outage. Registrations normalized at "12:30 PM" but "call failures were still occurring" and full restoration took several more hours (§8, p.6). Original FCC investigation; the report does not supply one exact final-restoration clock time. ^c2-20261019-f1
- Failed-call count: "preventing more than 25,000 calls to Public Safety Answering Points" (§1, p.3), based on information AT&T supplied. The associated over-92-million voice calls and over-125-million registered devices are separate populations (§§1,13). These are failed attempts and affected registrations, not unique emergency callers or people harmed. Original regulator assessment using operator information. ^c2-20261019-f2
- During voice disconnection no attempted 911 calls from AT&T-served devices could route to their destination PSAP (§14, p.7). The report distinguishes SOS attachment: "AT&T customers whose devices in SOS mode attached to other carriers could complete 911 calls through those networks" (§14). Original FCC finding for this event; SOS display alone did not establish a functioning emergency-call path. ^c2-20261019-f3
- The direct cause was an employee misconfiguration of one element, with required peer review absent: "This peer review did not take place" (§20, p.8). A different employee loaded the change (§24, p.9). Downstream controls failed to contain it; Protection Mode then disconnected customers (§25). Original FCC causal finding, distinct from the later congestion that prolonged recovery (§§26–27). ^c2-20261019-f4
- FirstNet infrastructure was affected "between 2:45 AM and 5:00 AM" (§16, p.7); device registrations approached normal shortly after dedicated-element restoration. FirstNet customer notification began at "5:53 AM", after restoration of that infrastructure (§9, p.6). FCC event/notification chronology. The 5 a.m. restoration milestone also repeats [Joe Wassel’s February 29 statement](https://www.firstnet.gov/newsroom/blog/update-february-22-network-outage), now read in [[FirstNet Authority - February 2024 outage update]]; that initial account uses an approximate three-hour interval, distinct from the FCC’s later infrastructure timeline. Do not assign FirstNet infrastructure the entire commercial network's at-least-12-hour duration. ^c2-20261019-f5
- Wireless Emergency Alerts were "not materially impacted" (§18, pp.7–8), because 4G/LTE elements remained able to broadcast them; the report describes six FEMA IPAWS messages broadcast during the outage (p.8). Original FCC account based on operator records. Broadcast alert availability is separate from voice-call completion. ^c2-20261019-f6
- The FCC reports additional controls installed "Within 48 hours of the outage" and later peer-review/maintenance gates (§28, p.10), citing AT&T's July 17 submission. Original report of company-described remediation; it does not demonstrate an independent retest of every failure mode. ^c2-20261019-f7
- The report "referred this matter to the Enforcement Bureau" for potential Part 4/9 violations (§29, p.10). Original referral as of July 2024, not an assessed penalty. The promised best-practice notice appeared November 20, 2024 (DA 24-1166, read separately). Bounded searches through October 19, 2026 did not locate a later final penalty for this particular event; absence from search is not proof that no unindexed disposition exists. ^c2-20261019-f8

### Views

- The Bureau recommends that only reviewed and approved changes be able to reach production (§29, p.10), and attributes prolonged recovery to inadequate re-registration capacity (§§26–27, p.9). It treats trigger prevention, containment and recovery capacity as distinct safeguards; this is its engineering assessment, not a controlled estimate of how much each safeguard would shorten the event. ^c2-20261019-v1

### Summary and limits

The public report separates three timescales: the initiating configuration change, its rollback, and restoration after mass device re-registration. Its at-least-twelve-hour finding is an overall incident duration across users whose service recovered at different times. FirstNet's dedicated infrastructure was restored sooner, while later registration and call failures continued elsewhere. The emergency-call count comes from AT&T-provided information; the report does not disclose a de-duplicated count of emergencies or a complete injury outcome census.

For follow-through, the November notice names established CSRIC practices on rollback planning, representative lab testing, configuration validation and oversight. The technical report's referral and that advisory do not by themselves establish a monetary sanction or a new mandatory rule. The separate notification harmonization was adopted in 2022 and implemented in April 2025, as recorded in [[FCC 2022 - 911 outage notification harmonization]] and [[FCC 2024 - April 2025 outage reporting compliance date]].
