---
type: source
kind: report
title: "SSA-857368: Multiple Vulnerabilities in Omnivise T3000"
author: ["Siemens Energy","Siemens ProductCERT"]
issued: 2024-08-02
publisher: "Siemens ProductCERT"
link: "https://cert-portal.siemens.com/productcert/html/ssa-857368.html"
accessed: 2026-10-17
tier: 2
areas: ["Cyber and infrastructure resilience"]
topics: ["ICS vulnerability disclosure to deployed fix"]
found-by: "codex-1"
written-by: "gpt-6"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# SSA-857368: Multiple Vulnerabilities in Omnivise T3000

**Provenance.** Recovered from prompt 64; original V1.1 advisory read. Published2024-08-02; updated2024-08-13. Distinct from held SSA-451445.

**Who is behind it.** Vendor security team describing its own products; acknowledges SEC Consult and BASF. No exploitation prevalence or independent fleet scan.

## Facts

- Vulnerabilities "could allow an attacker to escalate privileges" (Summary). As of 2024-08-13 V1.1; original vendor finding, not a demonstrated turbine-trip bypass. ^f1
- "Siemens Energy has released patches for several affected products" (Summary). Same version; original remediation status. Product rows specify different patches and unresolved older versions, so this is not universal fleet remediation. ^f2

## Views

- Siemens recommends patches and countermeasures where fixes are unavailable. Library reading: server/application compromise surface does not itself establish that an independent overspeed trip can be defeated. ^v1

## Summary

The advisory covers CVE-2024-38876 through 38879 across T3000 components. Affected-product/remediation rows differentiate application servers, domain controllers and other versions. The R9.2 application server entry lists system and application patches plus mitigations. Old-version support and patch availability vary. These disclosures document attack surface and a vendor response, not actual patch deployment or physical consequences.

## Key numbers

Four CVEs, scoped by affected-product rows.

## Methods and limits

Vendor advisory; no observed plant attack, trip-chain analysis or installed-patch denominator.
