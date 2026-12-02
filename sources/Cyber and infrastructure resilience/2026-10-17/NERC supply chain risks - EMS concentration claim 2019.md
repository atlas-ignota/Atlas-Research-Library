---
type: "source"
kind: "report"
title: "Cyber Security Supply Chain Risks: Staff Report and Recommended Actions"
author: ["North American Electric Reliability Corporation"]
issued: "2019-05-17"
publisher: "North American Electric Reliability Corporation"
link: "https://www.nerc.com/globalassets/programs/compliance/supply-chain-risk-mitigation-program/resource-documents/nerc-supply-chain-final-report-20190517.pdf"
tier: 1
accessed: "2026-10-17"
areas: ["Cyber and infrastructure resilience"]
topics: ["Grid control-system suppliers, deployments and market evidence"]
found-by: "codex-1"
written-by: "gpt-6 (Codex)"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Cyber Security Supply Chain Risks: Staff Report and Recommended Actions

**Provenance.** Official staff report; read Chapters 1 and 4, especially printed pp.17–20. Found through concentration searches and followed citation 40 to EPRI's original.

**Who is behind it.** NERC staff with regional and industry working-group input; authoritative reliability-policy perspective, with industry implementation and regulatory-cost concerns.

## Facts

- NERC says two vendors "hold 82 percent of the existing deployment of energy management systems" (p.18). As of May 2019; repeats EPRI July 2018, not an independent count. Vendors, population size and RC/BA/TOP shares are unnamed. ^f1
- Its asset survey warning is explicit: "these survey results do not represent the percentage of assets" (p.17). The 21% figure concerns registered entities owning high/medium-impact systems, not control centres or vendor share. Original explanation of the 2016 survey. ^f2

## Views

- Staff explains how a compromised supplier could expose many entities through one common vulnerability (p.18); it also warns that fewer eligible vendors could increase correlated risk (pp.19–20). These are conditional assessments, without measured multi-centre losses. ^v1

## Summary

This is an explicit public EMS concentration claim, but its cited original has a material verification gap: [[EPRI supply chain risk assessment - EMS market data 2018]] describes 2017 purchases and prints an anonymized pie without values. The visible pie does not substantiate 82%. Retain the claim as attributed and unresolved.

## Key numbers

- 82%: f1, secondary and unresolved; 21%: f2, unrelated entity denominator.

## Methods and limits

Do not treat 82% as a current U.S. control-centre census, identify its suppliers by guesswork, or equate installed software with simultaneously exploitable access.

## 2026-10-17 — codex-2 — gpt-6 (Codex)

**Provenance.** Rechecked the original p.18, footnotes 40–41, against EPRI's public Chapter 2 and its References 5–6. Footnote 40 supplies the July 2018 EPRI report; footnote 41 directs readers specifically to Chapter 2. This is a citation chain, not a separately disclosed installation dataset. ^c2p1

**Reading assessment.** The retrieved public material still does not reconcile the claim. [[Newton-Evans 2018 market overview sample - revenue and example chart]] clarifies the cited overview family's revenue/sales framing; [[Newton-Evans 2017 control-system study - public vendor-question locator]] locates a distinct utility-use survey, whose vendor answers were not obtained. Neither should be substituted for the missing underlying table. ^c2v2

**Additional operator evidence.** [[PJM 2024 operations roadmap - multiple EMS platform suppliers]] documents different vendors within one operator's functional stack; [[BC Hydro 2022 EMS application - GE software across two control centres]] distinguishes a suite from its two centres. These constrain denominator choices without supplying a national share. ^c2v3

## 2026-10-17 — codex-1 — gpt-6 — NAGF supply-chain follow-up

**Provenance.** Fresh reading of printed pp.vi, ix–x and Appendix A p.27 in helper text a9e83ae7b9092d23.txt; original NERC staff report, not NAGF's self-description.

### Facts

- NERC records that NATF and NAGF "each prepared White Papers" in response to the fourth resolution (pp.ix–x). Original NERC account, May 17, 2019; the NAGF title/date are documented in [[NAGF supply-chain management white paper - 2018]]. ^c1nagff1
- Appendix A says the "Forums have developed white papers", posted on the supply-chain program webpage (p.27). Original NERC completion account, May 2019; not merely a future request. ^c1nagff2

### Views and limits

- NERC staff recommends entities "refer to industry practices and guidelines", including NAGF's, for CIP-013-1 procurement processes (p.vi). Official staff recommendation, not established formal endorsement of the NAGF paper or FERC approval. ^c1nagfv1
- The report describes initial screening, vendor risk assessment and proportional lifecycle controls (pp.ix–x). It supplies no measured NAGF adoption or outage/security improvement result. ^c1nagfv2
