---
type: "source"
kind: "judgment"
title: "The New York Times Company v. Microsoft Corporation; Daily News, LP v. Microsoft Corporation — Stipulation and Order Re: Training Data Inspection Protocol"
author: ["Wang, Ona T.","United States District Court, Southern District of New York"]
issued: "2024-10-04"
publisher: "United States District Court, Southern District of New York"
link: "https://storage.courtlistener.com/recap/gov.uscourts.nysd.612697/gov.uscourts.nysd.612697.254.0.pdf"
report-number: "1:23-cv-11195-SHS-OTW, ECF 254"
accessed: "2026-10-19"
tier: 1
areas: ["AI infrastructure security"]
topics: ["Confidential inspection of AI training data and code in litigation"]
found-by: "codex-1"
written-by: "gpt-6"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# The New York Times Company v. Microsoft Corporation; Daily News, LP v. Microsoft Corporation — Stipulation and Order Re: Training Data Inspection Protocol

**Provenance.** Thirteen-page signed protocol from RECAP, found by following ECF 367’s reference to the news cases’ existing training-data protocol. Read the substantive text and approval page. NYT v OpenAI - October 2024 training data inspection order - Full text

**Who is behind it.** Wang approves terms stipulated by OpenAI and the Times/Daily News plaintiffs. The protocol is a negotiated confidentiality and access arrangement; operational difficulties and later party accusations require separate evidence.

## Facts

- The inspection architecture is a secure laptop connected to an authorized training-data host: "a secured laptop with necessary network access to a host computer containing the Training Data" (¶7(a), p.3). As of 2024-10-04. Original order. ^f1
- On notice, OpenAI must make reasonable efforts to allow continuous automated multi-day searches: "programmatically accessible on a continuous, twenty-four-hour basis" (¶3, p.2). As of 2024-10-04. Original order. ^f2
- Notes can record statistics and file identifiers but not training data itself, and cannot be encrypted or encoded: "Such notes may not be in encoded or encrypted form" (¶7(f), p.5). As of 2024-10-04. Original order. ^f3
- Limited excerpt export is permitted through a Print Request directory; print means electronic production, not only paper: "a Bates-stamped electronic production" (¶7(h), pp.5–6). As of 2024-10-04. Original order. ^f4
- The order requires named reviewers, undertakings, government photo ID and daily logs; first access requires five business days’ advance identification: "identified in writing to OpenAI at least five business days in advance" (¶7(i), pp.6–7). As of 2024-10-04. Original order. ^f5

## Views

- The stipulation reserves plaintiffs’ right to seek a more efficient/effective review and independent production of relevant portions, as well as court resolution of rejected excerpt requests (¶7(b), ¶7(h)). It is not an agreement that inspection alone always discharges production duties. ^v1

## Summary

This is the historical news-plaintiff protocol that governed the sandbox later discussed in the November 2024 deletion letters. It authorizes inspection of relevant OpenAI training data in San Francisco or another secure location selected by OpenAI, using a secure laptop with authorized network access to a host. The source therefore supports a controlled networked inspection environment, not an inference that a complete training corpus was handed over on removable media.

The rules allow plaintiffs to request tools, run automated searches across multiple days, use a private Internet breakout room and take protected notes. OpenAI supplies technical support and can visually monitor for unauthorized recording or transmission from outside the inspection room. Reviewers may not copy training text into notes or carry unapproved data out of the room. However, targeted evidence excerpts can be exported electronically after a Bates-stamping and objection procedure. The available exports are more permissive than an unqualified “no copies” label would imply.

These terms establish access conditions; they do not prove the quantity or completeness of data delivered, that searches succeeded, or that model parameter weights were available. For the disputed loss of search work, read [[NYT v OpenAI - November 2024 lost inspection work allegation]] alongside [[NYT v OpenAI - response on lost inspection metadata]]. The common August 2025 protocol is recorded separately in [[OpenAI MDL - August 2025 training data inspection protocol]].

## Key numbers

- Ordinary access 8:30 a.m.–5 p.m. on business days; five days’ inspection notice (¶3–4).
- Seven business days to produce requested excerpts or object; three business days to meet and confer after objection (¶7(h)).

## Methods and limits

Read all substantive pages and signature. This historical order may not describe later inspections; ECF 483 establishes the later common regime. No actual training data, VM image or export was examined.
