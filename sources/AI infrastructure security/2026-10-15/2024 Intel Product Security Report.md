---
type: source
kind: report
title: "2024 Intel Product Security Report"
author: ["Intel Corporation"]
publisher: "Intel Corporation"
report-number: "846149"
link: "https://www.intel.com/content/www/us/en/content-details/846149/2024-intel-product-security-report.html"
accessed: 2026-10-15
tier: 2
areas: ["AI infrastructure security"]
topics: ["Hardware control authority and firmware recovery"]
found-by: "codex-1"
written-by: "gpt-6 (Codex)"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# 2024 Intel Product Security Report

## Provenance
Read original [28-page PDF](https://cdrdv2-public.intel.com/846149/intel-2024-product-security-report.pdf), especially pp.16–17. Followed RAND's footnote 46 in Verifying International Agreements on AI. No publication date shown in retrieved PDF/page; 2024 is the reporting year.

## Who is behind it
Intel compares itself with competitors using public disclosures. Strong commercial incentive; disclosure counts depend on discovery, classification and reporting practices. No independent CVE deduplication performed here.

## Facts
- Root-of-trust chart reports AMD 31 and Intel 7 firmware issues: "2024 Reported Firmware Vulnerabilities" (p.16). Original vendor compilation for 2024; AMD counts repeat its security bulletins. ^f1
- Confidential-computing chart totals AMD 11 (7 external, 4 internal), Intel 6 (1 external, 5 internal): "Hardware/Firmware Vulnerabilities Internally/Externally Found" (p.17). Same compilation; Intel TDX/SGX and AMD SEV variants, not GPU TEEs. ^f2
- Intel states it "does not control or audit third-party data" (p.28). Same report; original disclaimer. ^f3

## Views
Intel presents its disclosure and mitigation practices as competitive advantages. Confidence is not quantified. ^v1

## Summary
The two category totals sum to 55: 31 + 7 + 11 + 6. This reconstructs RAND's figure across roots of trust and confidential computing, rather than 55 confidential-computing vulnerabilities alone. Category overlap and unique-CVE count are unestablished.

## Key numbers
- Root-of-trust 38; confidential-computing 17 (pp.16–17; f1–f2; arithmetic).

## Methods and limits
Vendor categorization of public disclosures; counts establish neither exploitation rates nor comparative resistance to a specified adversary.
