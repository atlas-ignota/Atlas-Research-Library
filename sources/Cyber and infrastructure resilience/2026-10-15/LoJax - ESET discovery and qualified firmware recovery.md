---
type: source
kind: report
title: "LoJax: First UEFI rootkit found in the wild, courtesy of the Sednit group"
author: ["ESET Research"]
issued: 2018-09-27
publisher: "ESET WeLiveSecurity"
link: "https://www.welivesecurity.com/2018/09/27/lojax-first-uefi-rootkit-found-wild-courtesy-sednit-group/"
accessed: 2026-10-15
tier: 2
areas: ["Cyber and infrastructure resilience"]
topics: ["Hardware control authority and firmware recovery"]
found-by: "codex-1"
written-by: "gpt-6"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# LoJax: First UEFI rootkit found in the wild, courtesy of the Sednit group

**Provenance.** Discoverer's corrected blog and [September 2018 whitepaper](https://web-assets.esetstatic.com/wls/2018/09/Eset-LoJax.pdf), treated as versions of one work. Read discovery/remediation passages in both; found from the named incident.

**Who is behind it.** ESET is the investigating antivirus vendor and promotes its firmware scanner. Institutional byline; no funding statement in the passages read.

## Facts
- ESET confirmed SPI-flash implantation at least once: "successful at least once" (blog, investigation paragraph). As of September 2018; original investigation, not a victim restoration account. ^f1
- A possible discovery lead was "The info_efi tool discovery" (whitepaper p.8); firmware reconnaissance/read/write tools followed the trojanized LoJack investigation. As of September 2018; original researcher sequence, without a victim's initial alarm. ^f2

## Views
- ESET conditions ordinary update efficacy on rewriting "the whole BIOS region" (whitepaper p.20); it recommends clean-image SPI reflashing or motherboard replacement. Its October 9 correction states "Secure Boot doesn't protect" against this implant (blog update). These are recommendations, not completed repairs; no numerical confidence given. ^v1

## Summary
The technical account establishes firmware persistence, but does not establish how any victim reached a trusted baseline.

## Key numbers
- At least one confirmed firmware implantation (f1); no recovery hours, labor or expenditure reported in the passages read.

## Methods and limits
Researcher malware/firmware analysis. The PDF's original Secure Boot protection claim is superseded by the blog correction. No victim completion or independent post-repair validation is published here.
