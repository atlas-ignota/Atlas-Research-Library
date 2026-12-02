---
type: "source"
accessed: "2026-10-13"
areas: ["Cyber and infrastructure resilience"]
topics: ["ICS vulnerability disclosure to deployed fix","Industrial compensating controls and exploit-rejection tests"]
found-by: "codex-1"
written-by: "gpt-6 (Codex)"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
kind: "webpage"
title: "Talos Rules 2020-06-23"
author: ["Cisco Talos Intelligence Group"]
issued: "2020-06-23"
publisher: "Snort / Cisco"
link: "https://www.snort.org/advisories/talos-rules-2020-06-23"
tier: 2
---

# Talos Rules 2020-06-23: Ripple20 signature release

**Provenance.** Original subscriber-rule changelog, paired with [rule 1:54383 documentation](https://www.snort.org/rule_docs/1-54383).

**Who is behind it.** Cisco publishes its own commercial Snort rule history and coverage descriptions.

## Facts
- The update timestamp is "2020-06-23 11:51:29 UTC" (Snort 2091600 changelog). Original release record, as of that date. ^f1
- New SID 54383 ships "DISABLED" (New Rules). Its current documentation maps it to CVE-2020-11896 and describes a fragmented tunnel pattern. Original vendor records; documentation read October 13, 2026. ^f2

## Views
- The rule documentation reports no known false positives and no public usage information. These are vendor statements without a disclosed evaluation denominator. ^v1

## Summary
The dated package establishes availability seven calendar days after the [CERT disclosure](https://www.kb.cert.org/vuls/id/257161/). Library inference: this measures one rule's release, not coverage of Ripple20 as a whole. Downloading the package would not enable this rule automatically. A protection claim also needs an inline dropping action and a tested traffic path.

## Key numbers
- Derived release interval: seven calendar days; one mapped CVE.

## Methods and limits
Versioned changelog plus current rule documentation. No plant installation, prevention test or observed block outcome.
