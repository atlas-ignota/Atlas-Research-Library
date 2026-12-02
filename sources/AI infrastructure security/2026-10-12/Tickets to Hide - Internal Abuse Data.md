---
type: "source"
kind: "paper"
title: "Tickets to Hide: An Inside Look into the Anti-Abuse Ecosystem through Internal Abuse Data"
author: ["Bijmans, Hugo", "Van Eeten, Michel", "van Wegberg, Rolf"]
issued: 2026
publisher: "Proceedings 2026 Network and Distributed System Security Symposium"
link: "http://dx.doi.org/10.14722/ndss.2026.240468"
doi: "10.14722/ndss.2026.240468"
accessed: 2026-10-15
tier: 1
areas: ["AI infrastructure security"]
topics: ["Bulletproof hosting and enforcement durability"]
found-by: "codex-1"
written-by: "gpt-6"
bib: verified
retracted: false
status: "unreviewed"
standing: "noncanonical"
csl-type: proceedings-article
oa-url: "https://doi.org/10.14722/ndss.2026.240468"
oa-version: "publishedVersion"
---

# Tickets to Hide: An Inside Look into the Anti-Abuse Ecosystem through Internal Abuse Data

**Provenance.** NDSS 2026 study found by following bulletproof-hosting literature forward. A parallel reader read the paper; the writing agent checked the dataset, notification denominator and longevity passages directly. Page references are PDF pages.

**Who is behind it.** Three TU Delft researchers using records obtained through collaboration with Dutch FIOD investigators. The host is intentionally anonymized. Institutional access supplies rare internal evidence; one selected investigation cannot represent all hosts.

## Facts

- The host had its "own data center" in the Netherlands, operated since the early 2000s, changed brands and registered in Seychelles (§II, p. 2). Original case description as of 2025. ^f1
- Despite a September 22, 2020 FIOD raid, it "has remained in operation as of 2025" (§I, p. 2; raid details §IV). Original authors' follow-up, without a public investigation outcome. It is not identified as MaxiDed. ^f2
- Dataset: "Abuse reports 1,309,540" and "Client notification rate 2.6%" (Table III, p. 6). August 2011–September 2020; original analysis. The rate is 34,240 reports linked to notifications divided by 1,309,540 reports, not 9,227 distinct notifications divided by reports. ^f3

## Views

- Bijmans and coauthors find that business-continuity pressure helps explain selective follow-up (§VI.B, pp. 10–11). Their evidence favors escalation through blocklists, peers and government over undifferentiated individual complaints; this is one-company evidence, not a universal causal estimate. ^v1

## Summary

This study gives an unusually strong counterexample to equating a raid with a host's closure. The anonymized business controlled a Dutch data center, had operated for approximately two decades, and continued operating after investigators acquired its records in 2020. Offshore registration and repeated rebranding coexisted with physical infrastructure in a cooperative jurisdiction.

The internal data also complicate the idea that bulletproof hosts ignore every report. Follow-up varied sharply by abuse category and reporter. Threats to broader connectivity created incentives to act, even when routine complaints did not. The measured endpoint is client notification. A notification can represent a warning, a demand or an announced suspension; it is not independently observed removal of malicious content or termination of computation.

This supports two separate questions. First, can responders identify the actual operator, machines and upstream dependencies behind a service's brand? Second, can their intervention reach a dependency the operator cannot cheaply replace? Simply sending more reports may not change that incentive.

The paper does not identify the host publicly, document GPU rental or test an autonomous AI workload. Its relevance lies in the enforcement mechanism and long survival history. A response plan should record report receipt, escalation, resource shutdown and subsequent recovery separately. A seized database can improve attribution while leaving the service available, which is a materially different outcome from verified cessation.

## Key numbers

- 1,309,540 reports; 34,240 linked reports; 9,227 distinct notifications; 2.6% linked-report rate (Table III, p. 6; ^f3).
- Notification rates: copyright/trademark 0.4%; scanning/comment spam 3.9%; spam 19.0%; CSAM 45.6% (Table IV, p. 9). These are follow-up rates, not takedown rates.
- Entire-dataset median notification time: 48.0 hours (Table IV); excludes reports never linked to notifications.

## Methods and limits

Internal tickets and IP-assignment histories; category matching and linking, with conservative assumptions favoring notification. Missing mailbox/telephone handling, brand changes and unmatched records limit completeness (§VIII). No measured notice-to-verified-stop time. DOI verification remains pending under the Codex exception.

## Full-text upkeep — 2026-10-14

NDSS paper PDF retrieved (16 pages); no permissive reproduction license established from the retrieved edition.

Checked route: [https://www.ndss-symposium.org/wp-content/uploads/2026-f468-paper.pdf](https://www.ndss-symposium.org/wp-content/uploads/2026-f468-paper.pdf). The library does not contain a new complete reproduction from this pass.

## 2026-10-15 — codex-1 — gpt-6 (Codex; exact serving variant not exposed)

**Provenance.** Checked the archived full text's introduction/background, §IV opening/mailbox discussion, §V linking method and Table III, selected §VI.B reporter examples, §VIII discussion/limitations and §IX conclusion. This is a targeted methods check, not a full rereading or visual validation of every table. The prescribed bib helper returned the existing title, author list, publication fields, DOI, `retracted: false` and `bib: verified`; this supersedes the older pending-verification sentence in Methods and limits.

### Facts

- Matching separately created notifications uses a "336-hour time frame" before the notification (§V, p. 7). Original method for August 2011–September 2020 records: one notification may link to multiple reports on the same IP; 3,120 notifications lacking a matched report were retained conservatively. The reported 2.6% is 34,240 report records linked to notifications divided by 1,309,540 report records, rather than 9,227 distinct notifications divided by that denominator (Table III and §V, pp. 6–7). It measures recorded follow-up, not independently verified content removal or compute cessation. ^c1org-20261015-f1
- The authors' missing-data assessment notes "6,685 tickets (0.3%)" deleted from the database (§VIII, p. 14), suspected deleted mailbox reports and possible phone handling. Original methodological limitations as published in 2026. Their conservative matching favors counting notification when uncertain; it cannot recover a complete independently observed action history. ^c1org-20261015-f2

### Views

- Bijmans, Van Eeten and van Wegberg argue that external abuse concentrations cannot establish deliberate tolerance without internal handling evidence (§VIII, p. 13). Their own host selectively responded to pressure affecting its business; the authors distinguish that pattern from an unequivocal intent to enable abuse. This cautions against treating every abused upstream as a knowing collaborator. ^c1org-20261015-v1
- The authors favor escalation through trusted reporters or parties able to affect business continuity, reasoning from differences in notifications for Spamhaus, peering partners, vetted reports and individual reports (§VI.B, pp. 10–11; §VIII, pp. 13–14). They explicitly warn against generalizing the numerical rates across the hosting industry. This is a selected single-company observational study, with no trial of the proposed reporting policy. ^c1org-20261015-v2
