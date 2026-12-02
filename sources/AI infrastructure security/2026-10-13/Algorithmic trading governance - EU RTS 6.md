---
type: "source"
kind: "legislation"
title: "Commission Delegated Regulation (EU) 2017/589 of 19 July 2016 supplementing Directive 2014/65/EU of the European Parliament and of the Council with regard to regulatory technical standards specifying the organisational requirements of investment firms engaged in algorithmic trading"
author: ["European Commission"]
issued: "2016-07-19"
publisher: "Official Journal of the European Union"
link: "https://eur-lex.europa.eu/eli/reg_del/2017/589/oj"
accessed: "2026-10-13"
tier: 1
areas: ["AI infrastructure security"]
topics: ["Agent identity, delegation and accountable gateways"]
found-by: "codex-1"
written-by: "gpt-6"
bib: "page"
retracted: false
status: unreviewed
standing: noncanonical
---

# Commission Delegated Regulation (EU) 2017/589 of 19 July 2016 supplementing Directive 2014/65/EU of the European Parliament and of the Council with regard to regulatory technical standards specifying the organisational requirements of investment firms engaged in algorithmic trading

**Provenance.** Parallel reader read the adopted official text via [legislation.gov.uk PDF](https://www.legislation.gov.uk/eur/2017/589/pdfs/eur_20170589_adopted_en.pdf); parent reopened the title. EUR-Lex returned a JavaScript bot check. This records the adopted edition, not a claim that a current consolidated edition was reread.

**Who is behind it.** Binding EU delegated regulation. Establishes legal duties; practice requires separate supervisory/enforcement evidence.

## Facts
- Governance requires "clear lines of accountability" (Art.1(a), OJ p.419). Original statutory duty; adopted July 19, 2016, applies January 3, 2018 (Art.28). ^f1
- Outsourcing firms "remain fully responsible for its obligations" (Art.4(1), p.420). Original duty, same adoption/application dates. ^f2
- Emergency cancellation depends on being able to "identify which trading algorithm and which trader, trading desk" is responsible (Art.12(3), p.424; clause continues to client). Original requirement, same dates. ^f3

## Views
- No forecast. Regulatory design combines accountability, deployment approvals, compliance access and emergency cancellation; responsibility persists through outsourcing. ^v1

## Summary
RTS 6 operationalizes algorithmic-trading governance. It connects organizational accountability to deployment approval and intervention. The source gives a much stronger model of operator control than a bare identity credential.

**Lane interpretation.** The most transferable feature is the requirement to preserve responsibility and control across supplier relationships. An agent deployment assembled from a model API, orchestration service and payment tool could otherwise create a chain in which every participant points elsewhere. An accountability regime should state who must maintain the evidence and who can stop the consequential action.

The regulation also illustrates why records and intervention must share a boundary. If an organization can identify an order's responsible algorithm but cannot cancel the relevant activity, attribution has limited preventive value. If it can intervene but cannot identify the responsible downstream actor, investigation and recurrence prevention remain weak.

A cancellation of orders is a specific endpoint; it should not be silently equated with deleting credentials or terminating every executing process. For each candidate service, define what the control can actually stop and who remains responsible when that control fails.

These are this lane's implications for AI infrastructure. The regulation supplies legal requirements; [[Algorithmic trading supervision - ESMA (2026)]] tests how implementation can diverge.

## Key numbers
- Applies January 3, 2018 (Art.28).
- Articles 1/4/12: accountability, outsourcing responsibility, kill functionality.

## Methods and limits
Adopted legal text. Required controls do not prove complete compliance or universal attribution outside financial-market gateways. Full text wanted.
