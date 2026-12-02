---
type: "source"
author: ["ABB"]
publisher: "ABB"
accessed: "2026-10-17"
areas: ["Cyber and infrastructure resilience"]
topics: ["Turbine protection and digital control dependencies"]
found-by: "codex-2"
written-by: "gpt-6 (Codex; exact serving variant not exposed)"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
kind: "report"
title: "ABB Ability™ Symphony® Plus Product Catalog"
issued: "2026"
report-number: "2VAA005340 en G"
link: "https://library.e.abb.com/public/67f6b20f64d0443da36258e62a597791/2VAA005340%20en%20G%20Symphony%20Plus%20Product%20Catalog.pdf"
tier: 1
---

# ABB Ability™ Symphony® Plus Product Catalog

**Provenance.** Official ABB catalog; read turbine-protection entries. Back-cover reproduction notice: “prohibited without ABB’s prior written permission”; no full text made.

**Who is behind it.** Manufacturer's architecture/catalog claims, not independent cyber testing.

## Facts

- SPTPS13 in TPS mode performs electronic overspeed protection “independent of the Symphony Plus Bridge Controller (BRC)” and of data highways (printed p.140). Dedicated microprocessor modules and a relay termination unit implement it. As of 2026; original vendor specification. ^f1
- In FCS mode, “no protection functions are being applied locally”; the module only reports speed. TSA mode selects overspeed thresholds using digital inputs (p.141). Original mode-specific specification; a model name alone cannot identify protection independence. ^f2

## Views

- ABB promotes redundancy and local protection for reliability; no hostile-engineering validation. ^v1

## Summary

The catalog provides a concrete separate-hardware protective option within the Symphony Plus ecosystem. It remains programmable and communicates with the control system. TP01 and TP800 are additional dedicated protective options (pp.136,146). None establishes immutable hardwiring or the architecture deployed at a named station. Boiler protection and final generator electrical-protection independence remain unresolved by the read entries.

## Key numbers

- TPS mode uses three modules and two-out-of-three protection logic (p.140).

## Methods and limits

Vendor specifications; no fleet census or independent attack.
