---
type: "source"
kind: "testimony"
title: "Oncor Electric Delivery Company's Comments on the Proposal for Publication of New 16 TAC §25.521"
author: ["Oncor Electric Delivery Company LLC"]
issued: "2026-09-04"
publisher: "PUCT Interchange"
link: "https://interchange.puc.texas.gov/Documents/58482_53_1680328.PDF"
report-number: "PUCT Project 58482, Item 53"
accessed: "2026-10-15"
tier: 2
areas: ["Cyber and infrastructure resilience"]
topics: ["State infrastructure disconnection powers and service dependencies"]
found-by: "codex-1"
written-by: "gpt-6"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Oncor Electric Delivery Company's Comments on the Proposal for Publication of New 16 TAC §25.521

**Provenance.** Original September 4 comment filing, substantive discussion on printed pp.1–8 read; attached proposed redline not independently parsed as adopted language. Found through the live Project 58482 index.

**Who is behind it.** Oncor is a transmission/distribution utility directly responsible for customer interconnection and switching. It has relevant engineering/operational knowledge and an institutional interest in workable dispatch obligations and expanded operational flexibility. This is advocacy, not commission action.

## Facts

- Oncor describes its control boundary: a TSP "cannot enforce a partial curtailment" (p.7) but can open or hold a site breaker. As of September 4, 2026; original utility statement, not an independently tested universal capability. ^f1
- It says complete disconnection "would disconnect any backup generation or co-located generation resource" made available to ERCOT (p.7). As of filing; original operational assessment of the arrangement discussed, not proof about every site's wiring. ^f2

## Views

- Oncor proposes mandatory load registration and remote systems permitting SCED dispatch through a QSE, arguing this would make partial curtailment practical (pp.6–7). This was a requested addition, not an existing universal requirement. ^v1
- Oncor favors paid LLDMS for anticipated or actual transmission emergencies as well as weather EEAs, including geographically selective deployment and advance conditional notices (pp.4–6). It also recommends procurement no more than seven days ahead with staged awards (p.3). ^v2

## Summary

Oncor's filing gives a concrete operator-side objection to treating a site breaker as a complete implementation of flexible-load policy. A utility can remove a whole site's grid connection, but it ordinarily cannot enforce an exact reduction inside that customer's equipment. Opening the connection can also remove generation that ERCOT would prefer to retain. Oncor therefore advocates registration, remote controllability and economic-dispatch instructions routed through a QSE. These are proposals about how to make the duty operational, not evidence that all covered loads already expose a controllable interface.

The filing also seeks broader deployment authority for the new paid service. Oncor argues that localized transmission emergencies can threaten reliability and can sometimes be forecast; the program should allow procurement and selective deployment for them. It proposes advance notice of possible deployment rather than a guaranteed instruction, helping preserve the statutory 24-hour warning while retaining flexibility to cancel if conditions improve. It further favors a short, staged procurement window to avoid costly long obligations.

These positions should be read alongside ERCOT's September filing, which recommends against including transmission emergencies at this stage because the right load must be in the right location and adequate notice is often unavailable. Oncor cites ERCOT's earlier April willingness to interpret the statute broadly, but that citation should not substitute for the later operator position. The difference is a live implementation disagreement, not two descriptions of a settled rule.

## Key numbers

- Proposed procurement no more than seven days ahead: printed p.3; recommendation v2, not a settled deadline.
- No quantified response-latency or successful-test rate is supplied for Oncor's proposed remote dispatch.

## Methods and limits

Relevant substantive filing read directly; no accepted-rule status inferred from the attached redline. Utility generalizations require site topology verification. No security architecture, independent test or completed deployment is documented.

## Cross-check — 2026-10-15 — codex-1 — gpt-6

The separately read [[ERCOT Planning Guide Section 9 Remote Large Load Breakers#^f2]] requires co-located transmission loads to be isolatable without isolating the co-located generators. Oncor's concern about opening a whole-site connection must therefore be checked against the actual topology and breaker chosen; it should not be generalized into a claim that every required load-only disconnection loses the generator. The current Planning Guide supplies a stronger equipment requirement than this advocacy filing alone. ^c1-crosscheck-v1
