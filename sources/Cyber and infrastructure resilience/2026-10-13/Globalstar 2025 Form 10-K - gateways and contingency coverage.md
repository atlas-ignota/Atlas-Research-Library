---
type: source
kind: report
title: "Globalstar, Inc. Annual Report on Form 10-K for the year ended December 31, 2025"
author: ["Globalstar, Inc."]
issued: 2026-02-27
publisher: "U.S. Securities and Exchange Commission / Globalstar"
link: "https://www.sec.gov/Archives/edgar/data/1366868/000136686826000012/gsat-20251231.htm"
accessed: 2026-10-13
tier: 2
areas: ["Cyber and infrastructure resilience"]
topics: ["Emergency communications during prolonged outages"]
found-by: "codex-1"
written-by: "gpt-6"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# Globalstar, Inc. Annual Report on Form 10-K for the year ended December 31, 2025

**Provenance.** Read Globalstar System and ground-facility risk sections in the SEC filing; signature establishes February 27, 2026. Followed architecture leads from the intervention note.

**Who is behind it.** Satellite operator's own disclosure. Strong for described dependencies; commercial claims and contingencies are not independent performance measurements.

## Facts
- Service needs a gateway and user to see the same satellite: "A gateway must be within line-of-sight of a satellite" (p.5, Globalstar System). User authentication and onward calls/data use ground systems and terrestrial networks (pp.5–6). As of February 2026 filing; original operator disclosure. ^f1
- Neighboring gateways can substitute after a failure; "In North America, we have implemented contingency coverage" (p.14, gateway risk). As of filing; original architecture/contingency description, not measured failover. ^f2

## Views
- Globalstar says multiple gateways enable rapid coverage reconfiguration and accessible ground hardware simplifies upgrades (p.6); operator engineering assessment, without a recovery-time or fuel-endurance estimate. ^v1

## Summary
The filing makes Globalstar a useful comparison with a crosslinked constellation. Its radio path requires a suitable gateway in the satellite's view at the same time as the subscriber. It also describes neighboring-gateway backup in North America, so local gateway failure cannot automatically be equated with total service loss.

Library inference: evaluate the geographical overlap rather than counting gateways alone. For each proposed emergency endpoint, identify which functioning gateways could complete service and which power or terrestrial-network failure would remove all of them. A distributed system can retain a common vulnerability when its apparently separate routes converge on the same utility, carrier or administrative service.

The filing's contingency statement also leaves the quality of degraded service unresolved. Reconfigured coverage might offer different capacity, call completion or latency from ordinary operations. A useful drill or requested technical record should report those endpoints, not merely whether a satellite signal is visible.

Separate handsets, messaging terminals and any phone-based emergency service in the comparison. The architecture describes a network, whereas a successful emergency message is a particular provisioned service reaching a particular recipient. Its application server or downstream telephone route may introduce dependencies beyond the satellite radio path.

These are proposed evaluation requirements. The filing neither demonstrates multiweek ground-segment autonomy nor establishes failure under nationwide loss. It narrows the dependency map and leaves operational evidence to be obtained.

## Key numbers
- Neighboring-gateway contingency is stated for North America (p.14, ^f2); no transition-time or backup-power duration given in the sections read.

## Methods and limits
Architecture/risk disclosure; no prolonged-outage experiment or observed contingency success rate. Current construction forecasts were not used as deployed capability.
