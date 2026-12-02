---
type: "source"
kind: "paper"
title: "It’s About Time—Considerations and Requirements for DSS and Line Current Differential Applications"
author: ["Chen, Ed W.","Smyth, Brian","van Rensburg, Marcel","Rajasekaran, Manodev"]
issued: "2023"
publisher: "Canada Protection Symposium / Schweitzer Engineering Laboratories"
link: "https://selinc.com/api/download/138274/?lang=en"
accessed: "2026-10-17"
tier: 2
areas: ["Cyber and infrastructure resilience"]
topics: ["Shared infrastructure suppliers and fallback capacity"]
found-by: "codex-2"
written-by: "gpt-6"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# It’s About Time—Considerations and Requirements for DSS and Line Current Differential Applications

**Provenance.** Read the utility/vendor paper, especially pp.2–7 and four case histories at pp.8–12. Cover identifies a May 2023 original presentation and December 2023 Canada Protection Symposium version.

**Who is behind it.** Chen is with Consolidated Edison; coauthors are SEL engineers. Utility experience and vendor troubleshooting are valuable, but most cases anonymize the utility and equipment; there is no independently audited case registry.

## Facts

- Case 1 resolved recurring 87L blocking by changing to alignment that "does not rely on a global reference time" (§VII-A, p.9). As of the 2023 account; original field case, with asymmetry monitored before making that change. ^f1
- In Case 2, a communications processor suppressed time-quality information while the clock drifted approximately 6.6 ms; relays "issued a trip command" on the time-based standby path (§VII-B, pp.9–10). As of the account; original false-operation history, no attack alleged. ^f2
- In Case 3, a 115 kV line tripped without a fault when a clock advertised valid quality before its output was accurate; distance backups "did not operate" (§VII-C, p.10). The case occurred in 2015; corrected firmware was tested and used thereafter. ^f3
- In Case 4, a clock upgrade to C37.238:2017 was unsupported by the subscriber relay, which would "only process the first SV stream" (§VII-D, pp.11–12). As of 2023; factory-acceptance/interoperability event, not an operating-grid outage. ^f4

## Views

- The authors recommend antenna-disconnection tests lasting through holdover, checking time-quality propagation end to end, and observing fallback and resynchronization before enabling protection (§VIII). ^v1

## Summary

This is unusually concrete evidence that the failure boundary includes the clock, intermediate distribution equipment, protocol interpretation and relay settings. In one case unreliable external time repeatedly blocked line differential protection; channel-based alignment restored availability after checking channel symmetry. In another, apparently valid time from a distribution processor enabled a time-dependent standby channel with misaligned current data, causing an unwanted trip.

The 2015 case shows that merely having block-on-loss logic is insufficient. Its clock set the quality flag before the output actually matched the reference, so the relay enabled 87L too early. The separate distance relays did not trip. Manufacturer firmware correction was tested; this is an installed remedy, not a proposed general solution.

The sampled-values case concerns commissioning and incompatible PTP profiles. It shows why conformance labels must include edition and actual supported behavior. The paper's oscillator endurance figures are illustrative hardware estimates under specified assumptions, not measured durations for all installations.

## Key numbers

- Case 2: approximately 6.6 ms drift at unwanted operation; an antenna-removal check reproduced misalignment after approximately four hours (§VII-B, p.10).
- Case 3: 2,710 μs output error while declaring 1 μs accuracy (§VII-C, p.10); case date 2015.

## Methods and limits

Four troubleshooting accounts, not an incident-rate denominator. No radio spoofing or jamming trial. The quoted 1 μs design target should not be confused with the looser phase-only 1% PMU TVE limit.
