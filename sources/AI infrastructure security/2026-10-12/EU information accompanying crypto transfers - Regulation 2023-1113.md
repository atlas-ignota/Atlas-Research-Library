---
type: source
kind: legislation
title: "Regulation (EU) 2023/1113 of the European Parliament and of the Council of 31 May 2023 on information accompanying transfers of funds and certain crypto-assets and amending Directive (EU) 2015/849"
author: ["European Parliament", "Council of the European Union"]
issued: 2023-05-31
publisher: "Official Journal of the European Union"
link: "https://eur-lex.europa.eu/eli/reg/2023/1113/oj/eng"
report-number: "Regulation (EU) 2023/1113; OJ L 150, 9 June 2023, pp. 1–39"
accessed: 2026-10-12
tier: 1
areas: ["AI infrastructure security"]
topics: ["Anonymous compute purchasing and know-your-customer controls"]
found-by: "codex-1"
written-by: "gpt-6; full-text pass by claude-opus-5-5"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# Regulation (EU) 2023/1113 — information accompanying crypto transfers

**Provenance.** Read EUR-Lex original enacted text, Articles 1–3, 14, 16 and 40, and relevant recitals. EUR-Lex identifies the act as in force; no subsequent consolidated version is listed in the displayed record. On 2026-10-12 the full-text pass checked f1–f4 and v1 against the whole Official Journal text (OJ L 150, 9.6.2023, pp. 1–39; the direct EUR-Lex PDF link returned an empty response, so the PDF came from a Wayback capture of 11 August 2026). All quoted wording matches. Corrections: f2 now cites Art.2(1) for scope and says the CASP must have its registered office in the Union (was "EU-registered CASP"), and pins the exclusion to Art.2(4), third subparagraph, point (b); f3 now cites Arts.14(7) and 16(4) for deemed verification; f4 now says the check is against the originator (Art.14(5)) or beneficiary (Art.16(2)), each in the second subparagraph; v1's location is narrowed to recital 16 and Art.1; Key numbers now give article locations. Full text: EU information accompanying crypto transfers - Regulation 2023-1113 - Full text.

**Who is behind it.** EU legislative institutions creating binding transfer-information duties. The anti-money-laundering rationale is legislative judgment, not an agent-detection experiment.

## Facts

- Application began in 2024: "It shall apply from 30 December 2024." (Art.40). Adopted 2023-05-31; original legal text, status checked 2026-10-12. ^f1
- Covered crypto transfers involve a CASP (or intermediary CASP) of the originator or beneficiary that has its registered office in the Union (Art.2(1)); direct person-to-person transfers "without the involvement of a crypto-asset service provider" are excluded (Art.2(4), third subparagraph, point (b)). Same dates; original scope. ^f2
- Originator/beneficiary accuracy checks use a "reliable and independent source" (Arts.14(6), 16(3)); existing identity verification under Directive (EU) 2015/849 is deemed to satisfy this (Arts.14(7), 16(4)). Same dates; original requirements. ^f3
- For covered self-hosted transfers exceeding EUR 1,000, CASPs assess whether the address is "owned or controlled" by their client, i.e. the originator (Art.14(5), second subparagraph) or the beneficiary (Art.16(2), second subparagraph). Same dates; original specific check, not an exemption below that amount. ^f4

## Views

- EU legislators seek traceable transfers for AML/terrorist-financing investigations (recital 16; Art.1). The text does not specify an operator-free-AI classification test. ^v1

## Summary

This regulation creates payment-information and verification duties at covered crypto-asset intermediaries, including transfers involving self-hosted addresses. It requires information about originators and beneficiaries and provides for verification of the intermediary's relevant customer. Transfers above the specified self-hosted threshold add a control-or-ownership assessment. Previously completed qualifying identity verification can satisfy the stated accuracy requirement.

This strengthens the case that some crypto funding paths carry identity and traceability obligations. It does not make all self-custody transactions pass through a regulated service provider. The act expressly excludes direct transfers without a CASP, and its EU nexus must be established for a particular purchase.

The threshold is also easy to misread. It selects an additional address-control assessment; it is not a general permission for anonymous smaller transactions at covered intermediaries. Whether a compute seller or facilitator qualifies as a CASP depends on its actual services and role, not merely accepting crypto.

These distinctions matter for the proposed payment chokepoint. A provider may know an accountable customer's legal identity and wallet control while lacking evidence of continuing supervision of a delegated agent. A test should map those identities to current authority and measure what happens when that responsibility ends. The source supplies a legal mechanism for traceability, not demonstrated detection of autonomous rogue compute acquisition.

## Key numbers

- Application 2024-12-30 (Art.40; ^f1); self-hosted additional control assessment above EUR 1,000 (Arts.14(5), 16(2); ^f4).

## Methods and limits

Selected operative provisions read, not every amendment or member-state implementation. Fixed compute/API sellers are not automatically CASPs. Full text wanted; Codex cannot run fetch-source. (Update 2026-10-12: the full-text pass read the whole original Official Journal text; later amending acts, consolidated versions and EBA guidelines were not checked.)
