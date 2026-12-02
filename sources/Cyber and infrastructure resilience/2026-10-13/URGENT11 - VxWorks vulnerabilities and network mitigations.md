---
type: "source"
accessed: 2026-10-15
areas: ["Cyber and infrastructure resilience"]
topics: ["Industrial compensating controls and exploit-rejection tests"]
found-by: "codex-1"
written-by: "gpt-6 (Codex)"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
kind: "report"
title: "Critical vulnerabilities to remotely compromise VxWorks, the most popular RTOS"
author: ["Seri, Ben","Vishnepolsky, Gregory","Zusman, Dor"]
issued: "2019-07-29"
publisher: "Armis"
link: "https://info.armis.com/rs/645-PDC-047/images/Urgent11%20Technical%20White%20Paper.pdf"
tier: 1
---

# URGENT/11: VxWorks vulnerabilities and network mitigations

**Provenance.** Original discoverers' technical whitepaper; read attack overview and mitigation sections. Edition footer: 20190729.1. Found through IPS searches.

**Who is behind it.** Armis security researchers; original vulnerability analysis from a vendor selling device-security services.

## Facts
- The dated edition supplies four Snort examples: "Snort rules to detect any use of LSRR or SSRR options" (p.43). As of July 29, 2019; original publication, not a subscriber-package timestamp. ^f1
- Broad urgent-pointer filtering can affect legitimate traffic: "The above rule can cause some false positives" (p.42). Same date; original caveat concerning RLOGIN/TELNET. ^f2

## Views
- Armis argues URG-flag drops prevent internet-origin exploitation of four TCP flaws; source-routing filtering addresses another flaw (pp.42–43). Mechanism-based claim, without quantified confidence or production block observations. ^v1

## Summary
The report gives a concrete disclosure-date countermeasure. Its examples alert; an enforcing gateway must separately drop traffic. Library inference: availability is only the beginning of protection. A plant still needs compatible traffic paths, approved rules and a test that attacks fail while required control traffic passes. Narrowing a noisy rule also requires checking what protection is lost.

## Key numbers
- Four rule examples; five named RCE flaws addressed (pp.42–43).

## Methods and limits
Reverse engineering and exploitation research; no mitigation deployment clock or field efficacy cohort. Page 42 abbreviates several CVE numbers incorrectly; use the complete identifiers in its rule references.

## Full-text upkeep — 2026-10-14

Public Armis PDF retrieved; copyright notice present, but no permissive reproduction license established. No explicit blanket redistribution ban inferred.

Checked route: [https://info.armis.com/rs/645-PDC-047/images/Urgent11%20Technical%20White%20Paper.pdf](https://info.armis.com/rs/645-PDC-047/images/Urgent11%20Technical%20White%20Paper.pdf). The library does not contain a new complete reproduction from this pass.
