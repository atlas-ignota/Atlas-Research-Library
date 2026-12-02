---
type: source
kind: report
title: "Targeted Report on Stablecoins and Unhosted Wallets – Peer-to-Peer Transactions"
author: ["Financial Action Task Force"]
issued: 2026-03-03
publisher: "FATF"
link: "https://www.fatf-gafi.org/en/publications/Virtualassets/targeted-report-stablecoins-unhosted-wallets.html"
tier: 2
accessed: 2026-10-14
areas: ["AI infrastructure security"]
topics: ["Anonymous compute purchasing and know-your-customer controls","Agent compute purchasing and onboarding"]
found-by: "codex-1"
written-by: "gpt-6"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# Targeted Report on Stablecoins and Unhosted Wallets – Peer-to-Peer Transactions

**Provenance.** Official FATF publication page checked; the official PDF download returned HTTP 403 to the reading agent. The same FATF-authored report was read from a [Poder360-hosted PDF](https://static.poder360.com.br/2026/03/Targeted-report-on-stablecoins-and-unhosted-wallets.pdf), especially scope/methods and paragraphs 48–49, 63 and 65–69. No library full text was made: the report's front matter says, "No reproduction or translation of this publication may be made without prior written permission." Copyright FATF/OECD 2026.

**Who is behind it.** FATF is the intergovernmental financial-crime standard setter, emphasizing AML, terrorist financing and proliferation-finance controls. Evidence includes public/private inputs and selected case studies. Blockchain-analytics firms supply some market estimates; FATF explicitly flags disagreement. The report describes good practices, not newly binding universal rules.

## Facts

- Transfers between unhosted wallets can occur without a regulated VASP or financial institution and fall "outside AML/CFT/CPF obligations" (p.19, paragraph 48). As of the report's through-end-2025 scope; original FATF explanation of this intermediary boundary, not a claim that every surrounding actor or later redemption is unregulated. ^f1
- FATF says prior P2P market analysis could not produce definitive figures because of "significant discrepancies in data among companies" (p.19, paragraph 49, referring to earlier FATF work in note 24). As of March 2026; FATF's report of its own previous analysis. The earlier analysis was not separately re-read in this pass. ^f2

## Views

- FATF says issuer-level address controls can sometimes freeze stablecoins despite absent holder identity, and distinguishes issuer allow-listing from reactive deny-listing (pp.24–25, paragraphs 63, 65–66). These are technical/control possibilities and good practices, not measured universal adoption. ^v1
- FATF warns that compulsory identification through allow-lists could drive privacy-motivated users out, and discusses transaction caps as a possible inclusion measure (pp.25–26, paragraphs 66–67 and note 30). No quantified exclusion or displacement rate is supplied. ^v2

## Summary

This report strengthens the case for treating intermediary enrollment and transaction reach separately. Requiring every regulated exchange or payment provider to verify its customers would leave a distinct route: transfers that have no such intermediary. It also supplies a specific reason not to attach a confident market-share estimate to that route.

A wallet signature should be treated as evidence of key authority rather than automatic evidence of a legal principal. A legitimate self-hosted wallet and an unaccountable agent can use similar transaction mechanics. Distinguishing them requires additional policy and identity evidence at an issuer, merchant, broker or another accepting endpoint. This is this lane's interpretation of the control boundary, not proof of a rogue system making purchases.

The report also prevents an opposite overstatement. Lack of customer identification at the transfer does not imply that a centrally administered stablecoin cannot be frozen, or that all financial observation has disappeared. Issuer controls can change the effective gateway architecture. The relevant questions become which asset implements which restrictions, where identities are checked, whether secondary transfers are covered, and whether the user can move to another asset or acceptance route.

The inclusion tradeoff therefore concerns the policy imposed at those boundaries. An address allow-list tied to verified users may increase coverage while removing access from people who decline that disclosure. It does not follow that the same rule is necessary for every amount or action. These are proposed comparisons, not results from this report.

## Key numbers

Methodology received 29 case studies and 25 regulatory/obligation inputs, plus a targeted private-sector survey and roundtable (p.5, paragraph 11). These are evidence inputs, not a representative P2P transaction sample. No dependable P2P share is established (^f2).

## Methods and limits

Inputs through end-2025, selected cases, private-sector outreach and regulatory review (p.5, paragraphs 9–11). This note does not reuse illicit-volume or stablecoin-market-size headlines as gateway coverage. Legal relevance depends on jurisdiction and actor function; nonbinding good practices do not prove present compulsory operator checks. Financial-obligation and agent-operator attribution are distinct controls.
