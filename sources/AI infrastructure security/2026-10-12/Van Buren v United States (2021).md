---
type: source
kind: report
title: "Van Buren v. United States, No. 19-783"
author: ["Supreme Court of the United States","Barrett, Amy Coney"]
issued: 2021-06-03
publisher: "Supreme Court of the United States"
link: "https://www.supremecourt.gov/opinions/20pdf/19-783_k53l.pdf"
report-number: "No.19-783; slip opinion"
accessed: 2026-10-12
tier: 2
areas: ["AI infrastructure security"]
topics: ["Legal authorities to take down a rogue AI deployment","Private authority and advance agreements for AI shutdown"]
found-by: "codex-1"
written-by: "gpt-6"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# Van Buren v. United States, No. 19-783

**Provenance.** Supreme Court majority opinion and relevant footnote read from official slip-opinion PDF, following CFAA access questions.

**Who is behind it.** Binding Supreme Court interpretation. Barrett wrote the majority; Thomas dissented with Roberts and Alito. The decision resolves a statutory question, not the desirability of rogue-AI intervention.

## Facts
- The majority describes excess access as entry into "a part of the system" lacking access privileges (majority p.12). It reverses Van Buren's conviction for retrieving permitted database information for a prohibited purpose (pp.1,20). Original holding, 2021-06-03. ^f1
- Footnote 8 leaves open whether access limits must be "technological" or may also involve "contracts or policies" (majority p.13). Original express reservation; same date. ^f2

## Views
- The majority argues the government's broader interpretation would criminalize ordinary policy violations (Part III, pp.17–20). The dissent favors a more circumstance-dependent reading. These are competing legal interpretations; the majority controls the question decided. ^v1

## Summary
This post-2014 change narrows a tempting route from provider policy to criminal takedown authority. A customer may use accessible information for a forbidden purpose without exceeding authorized access under the interpretation at issue here.

The decision distinguishes getting through an access boundary from misuse after permitted entry. That distinction affects a deployment running under valid credentials, a system spreading through stolen credentials, and a provider revoking access. They are factually different cases. The opinion did not decide every form of authorization or every consequence of notice and revocation.

The Court also reserved whether a legally meaningful boundary must be implemented through code or can arise through contract or policy. DOJ's later [[DOJ CFAA charging policy - Justice Manual 9-48]] adopts more explicit computational restrictions for its excess-access prosecutions. The opinion and charging policy should therefore be cited separately.

Nothing here gives customers a right to continued hosting. [[AWS Customer Agreement - Suspension and termination]] and [[Google Cloud Terms of Service - Suspension]] describe private contractual routes that may remain available even where criminal access charges are weak. Whether remote deletion, evidence seizure or host compulsion is lawful still depends on the distinct authority used and the conduct alleged.

## Key numbers
- Decision date: 2021-06-03; six justices joined the majority and three dissented (official syllabus).
- Reservation about code versus policy boundaries: majority p.13, footnote 8 (^f2).

## Methods and limits
Read majority's holding, reasoning about misuse and footnote 8; this is not a survey of subsequent circuit law or an analysis of every CFAA subsection.
