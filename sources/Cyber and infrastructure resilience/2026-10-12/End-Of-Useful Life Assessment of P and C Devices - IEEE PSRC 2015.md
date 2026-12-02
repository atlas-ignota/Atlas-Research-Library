---
type: source
kind: report
title: "I22: End-Of-Useful Life Assessment of P&C Devices"
author: ["IEEE Power System Relaying Committee Working Group I22"]
issued: 2015
publisher: "IEEE Power & Energy Society"
link: "https://www.pes-psrc.org/kb/report/048.pdf"
report-number: "PES-TR46; Working Group I22"
accessed: 2026-10-12
tier: 1
areas: ["Cyber and infrastructure resilience"]
topics: ["Protective relay reliability and maintenance", "Software-independent grid protection"]
found-by: "codex-1"
written-by: "gpt-6"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# I22: End-Of-Useful Life Assessment of P&C Devices

**Provenance.** May 2015 final report; delegated utility reader read device-life guidance, and parent checked §5.6. Chair Bob Beresh, vice-chair Bruce Mackie.

**Who is behind it.** Protection-engineering committee guidance; expert synthesis rather than a field cohort.

## Facts
- "self‐monitoring typically does not address the condition of the output contacts." (§5.6, p. 36). Original engineering limitation, 2015; coverage varies by implementation. ^f1
- Multifunction failure can remove several functions; separate EM devices can provide "partial redundancy" (§2.1, p. 25). Original scheme-design discussion, 2015. ^f2

## Views
- WG I22 recommends better lifecycle/failure records and model-specific assessment; self-monitoring can shorten detection/repair delay (§§5.4–5.6). No universal technology-rate estimate. ^v1

## Summary
The report frames useful life as an engineering and asset-management decision with several inputs, rather than a single material lifetime. It connects detection and repair with protection performance and distinguishes a device from the complete scheme. Those distinctions explain why apparently conflicting reliability claims can answer different questions.

**Library interpretation:** a long-lived electromechanical device can still spend time undetected in a state that fails a required demand. A shorter replacement cycle for digital equipment need not imply a higher probability of hardware failure; support and changing operational requirements can also motivate removal. Comparing years of service alone would miss both possibilities.

The mandate should define the independence it requires at the function level. A separate sensing relay helps only if the remaining actuation path and permissive logic allow it to enforce the intended constraint. Different technologies can still share supplies, contacts or wiring. Conversely, adding diversity can introduce coordination problems if timing and thresholds are not specified together.

A reliability demonstration should exercise output contacts and the complete final action, then measure recovery before another demand. It should include documented alarm handling and restoration times wherever monitoring is claimed as a benefit. The reporting unit should state which functions become unavailable following a fault and whether a separate backup remains effective.

## Key numbers
- No comparable annual technology failure rates in the report passages read.

## Methods and limits
- Expert guidance. Scheme architecture, detection coverage and service conditions determine applicability.
