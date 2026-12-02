---
type: source
kind: report
title: "Penalty Notice: 23andMe, Inc."
author: ["Information Commissioner's Office"]
issued: 2025-06-05
publisher: "Information Commissioner's Office"
link: "https://ico.org.uk/media2/kclbljpo/23andme-penalty-notice.pdf"
accessed: 2026-10-15
tier: 2
areas: ["AI security and control"]
topics: ["Rapid software dependency assessment and incident scoping"]
found-by: "codex-2"
written-by: "gpt-6 (Codex)"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# Penalty Notice: 23andMe, Inc.

**Provenance.** Read the regulator's incident chronology and raw-download methodology critique, especially paras.54–92 and 181–192. Publicly released by ICO; PDF is marked "CONFIDENTIAL OFFICIAL - Sensitive", so no full text made under library instructions.

**Who is behind it.** ICO/Canadian OPC investigation using company submissions, incident tickets and technical follow-up. Some requested incident logs were withheld on privilege grounds (para.56); no public complete dataset.

## Facts

- October 27 supplementary reporting raised the affected estimate to 5,621,179, including 77,412 in the UK (para.81, p.30: "thought to be affected"). Original regulator reconstruction as of June 5, 2025 of private company reports; this is not the first public announcement of these numbers. ^f1
- After December completion, January information about ungenotyped sharing accounts led to additional scope work; ICO says the company "failed to confirm" how that information emerged (paras.87–92, pp.31–33). Original regulatory finding. ^f2
- A logging bug recorded an internal address for downloads; the operator used a six-hour account-login correlation instead (paras.184–186, pp.61–62). Quote: "bug in the system". Original regulator analysis of provider evidence. ^f3

## Views

- ICO challenged that method for missing viable download routes and requested a broader analysis (paras.187–190, p.63). This was substantive independent scrutiny, not acceptance of the operator's completion claim. ^v1

## Summary

The regulator's alternative screen flagged 257 additional accounts with downloads after compromise, including nine UK accounts. Subsequent company analysis attributed raw-genetic downloads for four customers worldwide to the actor, none in the UK. Candidate events are not confirmed thefts; no 257-person enlargement is established. The findings also show unknown causal provenance can survive a regulator's information requests.

## Key numbers

- 257 additional candidate accounts versus four customers with later attributed downloads; different methodologies/populations, not interchangeable scope estimates (paras.188–190).

## Methods and limits

No exact public correction date for the January discovery. This source provides evidence of challenge and uncertainty, not a clean first-public-to-final-public correction interval.
