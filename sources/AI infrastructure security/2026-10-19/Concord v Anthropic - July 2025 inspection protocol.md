---
type: "source"
kind: "judgment"
title: "Concord Music Group, Inc. et al. v. Anthropic PBC — Modified Order Regarding Training Data and Source Code Inspection Protocol"
author: ["Van Keulen, Susan","United States District Court, Northern District of California"]
issued: "2025-07-03"
publisher: "United States District Court, Northern District of California"
link: "https://storage.courtlistener.com/recap/gov.uscourts.cand.431519/gov.uscourts.cand.431519.386.0.pdf"
report-number: "5:24-cv-03811-EKL, ECF 386; grants as modified ECF 385"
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

# Concord Music Group, Inc. et al. v. Anthropic PBC — Modified Order Regarding Training Data and Source Code Inspection Protocol

**Provenance.** Twelve-page signed order from RECAP. A July 14 law-firm update led to the CourtListener docket, whose July 3 ECF 386 entry identified the operative document. Read the protocol directly; visually checked its overprinted court amendment on PDF p.7. Concord v Anthropic - July 2025 inspection protocol - Full text

**Who is behind it.** Magistrate Judge Susan van Keulen enters the parties’ protocol with a modification. Anthropic controls the secure location, tool installation and initial export response; plaintiffs preserve rights to challenge inadequate inspection or seek copies.

## Facts

- Inspection Data comprises training data, code and training-data mix compilations; scope remains subject to agreement/dispute: "Training Data, Source Code, and Training Data Mix Compilations" (printed p.1 (PDF p.2), introductory paragraph and ¶1,4). As of 2025-07-03. Original order. ^f1
- The secured computer has no external Internet or access to unauthorized computers; review occurs in San Francisco, with a separate Internet breakout room: "without external Internet access or network access to other unauthorized computers or devices" (¶2 and ¶7(a), printed pp.1–2). As of 2025-07-03. Original order. ^f2
- The protocol excludes recording devices and bars copying Inspection Data into notes, while allowing supervised export of protected notes: "may not copy any Inspection Data itself into any notes" (¶7(e)–(f), printed p.4). As of 2025-07-03. Original order. ^f3
- Producer monitoring is limited to anti-copy checks from outside the room, not observation of work product: "Anthropic will not observe the Inspecting Party’s work product or be present in the inspection room" (¶7(g), printed p.4). As of 2025-07-03. Original order. ^f4
- Targeted excerpts can be exported electronically from a specified S3 prefix after review; Anthropic must produce or object in five business days: "Within five business days from the date of request" (¶7(h), printed pp.5–6). As of 2025-07-03. Original order. ^f5
- The example of excessive export includes compiling broad training-mix dataset names, token counts, weights and proportions; these are training-mixture details, not an express order to produce model parameter weights: "dataset names, token numbers, weights" (¶7(h), printed p.5). As of 2025-07-03. Original order. ^f6
- Reviewers are identified seven business days before first review, with résumé, employers and five years of funding/services/testimony; access requires signed undertaking, photo ID and daily logs: "at least seven business days in advance of the first time" (¶7(i), printed pp.6–7). As of 2025-07-03. Original order. ^f7
- Off-site review of portions is possible by agreement: "produce portions of Inspection Data for off-site inspection on a case-by-case basis" (¶2, printed p.1). As of 2025-07-03. Original order. ^f8

## Views

- The parties state that plaintiffs do not waive an argument that inspection is inadequate to fulfill discovery obligations, and may request copies of relevant portions (¶8, printed p.8). The order does not make the secure-room route the only permissible final arrangement. ^v1

## Summary

The July order is the concrete inspection instrument for Concord’s code and training-data discovery. It includes training mix compilations and documents describing dataset choices, including considered training runs. It does not resolve the entire scope of discoverable material: the parties must confer and retain arguments about whether inspection is warranted or adequate. No provision expressly grants access to model parameter weights. The occurrence of “weights” in the print restriction concerns dataset allocations in a pretraining mixture.

The review environment is a secure San Francisco room with computers excluded from external Internet and unauthorized network access, a specified analysis-software setup, advance tool-request procedures and a private Internet breakout room. External recording devices are excluded. Notes may identify items and files, but cannot reproduce Inspection Data. Monitoring is constrained to detecting unauthorized recording/copying/transmission and may not observe work product or put Anthropic in the room during review.

The rules permit targeted electronic exports and, by agreement, off-site inspection of portions. The export procedure uses an S3 prefix, Bates-stamping, an initial five-business-day produce-or-object deadline and a route to court resolution. It warns against exporting broad training-mixture compilations as a workaround. Reviewers must be identified beforehand and provide professional-history details, sign the protective undertaking, show identification and sign entry/exit logs. This is a protocol for inspection and controlled excerpts, not a verified record of which data or code was actually loaded or copied.

## Key numbers

- Seven business days’ inspection/reviewer notice; five business days for ordinary additional-software notice (¶3, ¶7(d),(i)).
- Five business days to produce requested excerpts or object; three to meet and confer on objections (¶7(h)).

## Methods and limits

Read all substantive text and approval. Visually checked PDF p.7 to distinguish the red court insertion from overlapping extracted letters. No underlying protected data or inspection logs read. The order uses an S3 export procedure and authorized network qualifications, so “fully air-gapped with no copies” would overstate its terms.
