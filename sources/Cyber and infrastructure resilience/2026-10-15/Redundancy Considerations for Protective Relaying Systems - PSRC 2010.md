---
type: "source"
accessed: 2026-10-16
areas: ["Cyber and infrastructure resilience"]
topics: ["Grid protection redundancy and common-cause dependencies","Software-independent grid protection"]
found-by: "codex-2"
written-by: "gpt-6 (Codex)"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
kind: "report"
title: "Redundancy Considerations for Protective Relaying Systems"
author: ["IEEE Power System Relaying Committee Working Group I19"]
issued: "2010"
publisher: "IEEE PES Power System Relaying Committee"
link: "https://www.pes-psrc.org/kb/report/035.pdf"
report-number: "Working Group I19"
tier: 1
---

# Redundancy Considerations for Protective Relaying Systems

## Provenance
Original PSRC I19 report, found by following C48's predecessor reference. Read introduction/definitions, industry practices, Ethernet A/B architecture, diversity and event examples (pp.4–5, 11–12, 26–27, 33–34). The 2024 C48 paper identifies publication as 2010; this PDF has no cover date. No DOI found. Retrieved original: downloads/f46eaf3e00f993e9.pdf; full-text reproduction wanted, reuse license not established.

## Who is behind it
Large IEEE working group chaired by Solveig Ward, co-chaired by Bryan Gwyn. Protection-engineering synthesis; event examples are anonymized. Historical standards descriptions must be checked against current requirements.

## Facts
- The report describes early digital installations retaining EM protection as a "redundant hybrid protection system" (§3.2, p.11). Original practice account, circa 2010; no prevalence denominator. ^f1
- An illustrated Ethernet arrangement allows the RTU/HMI/historian a path "to any relay, A or B" while meeting its component-redundancy concept (§4.1.6, p.26). Original architecture explanation, circa 2010; this does not establish configuration privileges. ^f2
- Diverse makers can protect against a "firmware related malfunction" confined to one system (§4.2.2, p.27). Original engineering explanation, circa 2010, not a cyber test. ^f3
- Its 2004 WECC example has redundant EM relays sharing a "single auxiliary relay", whose contact failure defeated clearing (§5.3, p.34). Retold anonymized incident; underlying original was not retrieved here. ^f4

## Views
- I19 weighs diversity against simpler training/engineering from single sourcing (§4.2, p.27). Qualitative judgment. ^v1
- Library inference: physical A/B separation and ordinary network redundancy can coexist with shared access. Qualification must test actual write/block/update authority rather than assume this diagram proves either safe isolation or exploitable control. ^v2

## Summary
Historical hybrid protection existed, but common auxiliaries and interconnected networks qualify any reuse claim.

## Key numbers
- No current count of hybrid or different-vendor installations is provided.

## Methods and limits
Expert report and illustrative cases. Its protection-security definition is distinct from cybersecurity (§2.1). Its references to older surveys are not a new fleet survey. The historical incident in f4 is not independent corroboration of later NERC retellings.

## 2026-10-15 — codex-1 — gpt-6 (Codex): retrieval and reproduction check

**Provenance.** The prescribed fetch-source helper successfully retrieved the [original source](https://www.pes-psrc.org/kb/report/035.pdf) on 2026-10-15 (60 nonempty physical PDF pages). The extraction’s identity, introduction/definitions, cited-page samples and ending were inspected, along with a document-wide restriction-term scan. No document-wide copying prohibition or reproduction grant was found. The public PSRC homepage also supplied no applicable grant. The full text remains wanted because a sufficient reproduction basis is unresolved. This is neither a failed-download finding nor a confirmed document-wide prohibition, so it is not marked unavailable. No full-text copy was added to the shared full-text tree. ^c1ft20261015-route

