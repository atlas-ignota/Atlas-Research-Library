---
type: "source"
kind: "report"
title: "CME Group Inc. Form 10-K for the fiscal year ended December 31, 2025"
author: ["CME Group Inc."]
issued: "2026-02-26"
publisher: "U.S. Securities and Exchange Commission EDGAR"
link: "https://www.sec.gov/Archives/edgar/data/1156375/000115637526000009/cme-20251231.htm"
report-number: "Form 10-K, accession 0001156375-26-000009"
accessed: "2026-10-17"
tier: 2
areas: ["AI infrastructure security"]
topics: ["Infrastructure attribution, contacts and physical dependencies"]
found-by: "codex-2"
written-by: "gpt-6"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# CME Group Inc. Form 10-K for the fiscal year ended December 31, 2025

**Provenance.** CME’s annual filing, found while following the November 2025 CyrusOne outage. Read Item 1A’s relevant system-failure risk section (printed p.21) and the signature date, not the complete annual filing. No separate public CyrusOne engineering report was obtained.

**Who is behind it.** CME Group, the exchange operator and CyrusOne customer, reporting in a signed regulatory filing. Direct business/operational knowledge but incentives to reassure investors; its materiality assessment concerns CME’s business, not every market participant.

## Facts

- “On November 27, 2025, our largest data center owned and operated by CyrusOne experienced a critical cooling failure caused by human error” (Item 1A, p.21). As of the February 26, 2026 filing; original customer/operator disclosure. The event began on November 27 even though the following-day trading disruption is often labeled November 28. ^f1
- “we made the decision to temporarily halt our markets” (same section). As of the filing; original report of chosen market halt in response to cooling failure, not an attack or an asserted server compromise. ^f2
- “Our markets opened the following day on a delayed basis” (same section). As of the filing; original recovery endpoint, without minute-level opening times or one universal outage duration. ^f3
- CME says “the impact to our business from the event was limited and not material” (same section). As of the filing; CME’s business assessment. The passage gives no damaged-equipment count, server-destruction finding or quantified participant losses. ^f4

## Views

- CME warns it cannot assure future events will be immaterial and identifies third-party operational dependency as a continuing risk (Item 1A). This is issuer risk disclosure, not a probability forecast. ^v1

## Summary

The filing independently anchors the date, supplier, cause classification and market response for the widely reported late-November 2025 outage. CME says human error caused a critical cooling failure at its largest data centre, owned and operated by CyrusOne. CME then chose to halt its markets, which reopened the following day with a delay. The filing’s retrospective human-error attribution is stronger evidence than contemporaneous speculation about sabotage.

It is a concise business-risk disclosure rather than a cooling-plant investigation. It does not identify the failed controls, operator actions, alarm sequence, hardware-damage endpoint or minute-level service chronology. CME’s “not material” statement is specifically about its own business; it cannot be generalized to all traders or to the cost of the facility failure. Reports about winterization and the subsequent remediation sequence remain leads for a direct CyrusOne account, not facts imported into this note.

## Key numbers

- Failure November 27, 2025; markets reopened November 28 on a delayed basis (p.21).
- No component count, equipment-damage figure or exact halt duration in the read passage.

## Methods and limits

- Read relevant filing passage and signature only; supporting operational records and full engineering report unavailable.
- Historical CME alert archive required login, so its original November alerts were not read.
