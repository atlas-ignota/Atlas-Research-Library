---
type: "source"
kind: "standard"
title: "PAS 1879:2021 - Energy smart appliances - Demand side response operation - Code of practice"
author: ["British Standards Institution"]
issued: "2021-05-31"
publisher: "BSI Standards Limited"
report-number: "PAS 1879:2021"
link: "https://knowledge.bsigroup.com/products/energy-smart-appliances-demand-side-response-operation-code-of-practice"
tier: 2
accessed: "2026-10-18"
areas: ["Cyber and infrastructure resilience"]
topics: ["Large computational loads, ride-through and grid stability"]
found-by: "codex-2"
written-by: "gpt-6"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# PAS 1879:2021 - Energy smart appliances - Demand side response operation - Code of practice

**Provenance.** Read the [2021 PDF](https://www.iea-4e.org/wp-content/uploads/2021/06/bsi-pas-1879-2021-energy-smart-appliances-demand-side-response-operation.pdf), especially §§4.3.9, 5.3, 9 and 10; BSI catalogue still marks this edition current on 18 October 2026. No full text: "No copying without BSI permission except as permitted by copyright law" (publication information).

**Who is behind it.** BSI, sponsored by BEIS/OZEV; technical author Hugh Boyes of Bodvoc. Consensus operational recommendations with industry/government input. Foreword distinguishes recommendations from legal obligations: its principal verb is "should".

## Facts

- It covers portfolio selection/aggregate reporting (§4.3.9, pp.8-9), event-specific "randomized timing offset" decisions, anomalous message monitoring, communication loss and local constraints (§5.3, pp.11-12). Original 2021 code, not an implementation test. ^f1
- Requests' authenticity and integrity "should be validated" (§9.3, p.22). Adjacent provisions address authorization, warning operators of grid-affecting tests and investigation/reporting of anomalies. Original recommendations, 2021. ^f2
- It explicitly describes centralized control potentially reaching hundreds of thousands, or "millions of endpoints" (§10.1 commentary, p.23). That is an architectural possibility, not a measured population under one service provider. Original risk framing, 2021. ^f3

## Views

- BSI recommends treating aggregate DSR control as a system-wide security problem across people, physical access, processes, technology and supply chains, rather than relying solely on appliance security (§§9-10). No quantitative safe fleet size is supplied. ^v1

## Summary

PAS 1879 complements the appliance architecture by addressing the organizations operating fleets. It recognizes that valid individual commands can have harmful aggregate effects, calls for monitoring and authorization, and makes randomization dependent on each event's requirements. These are operational recommendations; neither publication nor a current catalogue label establishes compliance or force of law. The code offers no validated MW-step envelope.

## Key numbers

No empirical fleet count or safe MW limit; f3 is illustrative scale.

## Methods and limits

Normative guidance read in the 2021 edition; no audit or field evaluation.
