---
type: "source"
kind: "report"
title: "ECLI:NL:RBOBR:2024:2069 — Tornado Cash developer money-laundering judgment"
author: ["Rechtbank Oost-Brabant"]
issued: "2024-05-14"
publisher: "Rechtbank Oost-Brabant"
link: "https://uitspraken.rechtspraak.nl/details?id=ECLI:NL:RBOBR:2024:2069"
accessed: "2026-10-16"
tier: 1
areas: ["AI infrastructure security"]
topics: ["Sanctions on decentralized infrastructure and surviving execution"]
found-by: "codex-2"
written-by: "gpt-6.1-sol"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
report-number: "ECLI:NL:RBOBR:2024:2069"
---

# ECLI:NL:RBOBR:2024:2069 — Tornado Cash developer money-laundering judgment

**Provenance.** Read the court's original Dutch judgment, recovered from its official XML API using `content?id=ECLI:NL:RBOBR:2024:2069`; the ordinary page is JavaScript-only. English paraphrases below are mine; quotations retain Dutch. It is the anonymized judgment reported by the judiciary as Alexey Pertsev's case. Full text: Tornado Cash Developer Judgment - Netherlands 2024 - Full text.

**Who is behind it.** A Dutch trial court ruling on criminal responsibility after contested proceedings; prosecutors sought conviction and defense acquittal. Authoritative for the verdict and its reasoning, subject to appeal, not a general neutral technical audit. The [Dutch prosecution service's Annual Review Illicit Financial Flows 2024](https://www.prosecutionservice.nl/site/binaries/site-content/collections/documents/fp/2025/annual-review-illicit-financial-flows-2024/annual-review-illicit-financial-flows-2024/84395_OM_Jaarbericht%2B2024-ENG-TG%2BPDFUA.pdf), printed p.30, says "this judgment is not yet final, an appeal has been lodged"; that paragraph was read in this session. No later official merits disposition was found.

## Facts

- The court recognized the pools could not be taken offline: "technisch onmogelijk om deze smart contracts offline te halen" (§4, De werking van Tornado Cash). Original judicial finding, May 14, 2024, based on the trial record. It describes non-custodial pools, optional relayers and a user-held withdrawal note. ^f1
- It found the UI had been hosted using IPFS since May 2020: "Voor het hosten van de UI wordt sinds mei 2020 gebruik gemaakt" followed by IPFS (§4, same subsection). Original record finding. This concerns distributed copies, not uninterrupted reachability of every domain or public gateway. ^f2
- In May 2020 the pool operator address was zeroed and the verifier became unchangeable: "elke vorm van controle over deze smart contracts opgegeven" (§4, intentional-risk discussion). Original court account; governance proposals could affect future versions or mutable ancillary functions, not the existing immutable core. ^f3
- The court found the April 15, 2022 UI sanctions check ineffective because users could insert intermediate addresses or change the open interface code: "Omzeiling van de [systeem] is eenvoudig" (§4, De [systeem]). Original trial-record finding; the system name is anonymized, so this document alone does not identify a particular analytics vendor. ^f4
- Proven laundering comprised 535,809 ETH, valued about $1,217,343,820, from 36 selected hacks (§§4–5): "535.809 cryptovaluta (ETH)". Section 10 imposes "een gevangenisstraf voor de duur van 64 maanden". Original May 14, 2024 verdict, not a count of all Tornado deposits or a measured post-arrest effect. ^f5

## Views

- The court holds that deliberate design of autonomy does not excuse responsibility for the resulting laundering: "Deze eigenschappen zijn het gevolg van bewuste keuzes van de ontwerpers" (§4). It treats the founders' creation, operation, continuing involvement and financial incentives as legally relevant. This responsibility theory does not imply they retained a shutdown switch. ^v1

## Summary

The Dutch judgment is unusually clear about the distinction between technical control and legal responsibility. It accepts that the pools run autonomously on Ethereum and cannot be switched off by the developer. It also describes IPFS distribution of the interface and the 2020 surrender of core-contract control. The court nevertheless finds Pertsev criminally responsible for laundering because the autonomous system operated as intentionally designed, while he remained involved and financially interested.

The judgment explains why a later interface sanctions check was weak. It applied to the address connecting to the UI and could be bypassed with an intermediate address or altered open-source UI. The court regards that as insufficient evidence of meaningful prevention. This is evidence about an identified control's mechanism and limits, not a quantitative before/after estimate of deposits prevented by it.

The proven 535,809 ETH concerns 36 selected hacks before the August 2022 arrest. The judiciary's shorter English release discusses a broader figure above $2 billion under different selection parameters. Those amounts should not be combined or presented as all illicit Tornado usage. The 64-month sentence is an actual sentence, unlike the five-year statutory maximum in the US Storm press release. The prosecution did not supply a deposit/depositor series after arrest or verdict, and the source does not claim the contracts stopped. An appeal was reported in the Dutch prosecution service's 2024 annual review; the merits judgment was not verified as final in this run.

## Key numbers

- 535,809 ETH / about $1.217 billion / 36 hacks, §§4–5; f5.
- Sentence 64 months, §10; f5.
- May 2020 relinquishment of pool-control address and verifier mutability, §4; f3.

## Methods and limits

Criminal trial findings based on exhibits, chain tracing, messages and testimony. The official XML is anonymized and has section rather than stable page markers. No independent usage experiment, isolated effect of arrest/conviction, or later appeal resolution. Dutch quotations are preserved; translations/paraphrases are not presented as English court quotations.
