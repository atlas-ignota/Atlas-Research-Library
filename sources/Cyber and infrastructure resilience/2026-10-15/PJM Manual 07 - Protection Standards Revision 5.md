---
type: "source"
accessed: "2026-10-15"
areas: ["Cyber and infrastructure resilience"]
topics: ["Protective relay reliability and maintenance"]
found-by: "codex-2"
written-by: "gpt-6 (Codex)"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
kind: "standard"
title: "PJM Manual 07: PJM Protection Standards, Revision 5"
author: ["PJM Interconnection System Planning Division, Transmission Planning Department"]
issued: "2025-09-25"
publisher: "PJM Interconnection"
report-number: "Manual 07, Revision 5"
link: "https://learn.pjm.com/-/media/DotCom/documents/manuals/m07.ashx"
tier: 2
---

# PJM Manual 07: PJM Protection Standards, Revision 5

## Provenance
Original PJM manual, effective September 25, 2025. Read applicability, §§2.1, 3.1, 7.1–7.3 and 8.1; not the entire manual. Found through utility/ISO philosophy searches. No DOI.

## Who is behind it
Regional transmission organization defining protection requirements. Primary normative evidence; §1 acknowledges older nonconforming facilities and does not establish present fleet compliance.

## Facts
- §7.3 permits "Relays from the same manufacturer" for both line systems; different models are recommended, not required (p.24). Original policy, effective 2025-09-25. ^f1
- §7.1 requires independent instrument sources and protected DC circuits for covered lines; §7.3 additionally requires "a non-communications-assisted tripping scheme" (pp.23–24). Original policy, same date. ^f2
- Bulk network transformers can use two differential schemes or differential plus sudden-pressure protection; other covered transformers have related alternatives (§8.1, p.26). Exact option fragment: "one sudden pressure relay scheme". Original policy, same date. ^f3
- Generator phase faults require two differential schemes with independent current/DC sources (§3.1.1, p.11). Ground-fault redundancy has an under-500-MVA exemption (§3.1.2, pp.11–12). Exact exemption: "under 500 MVA". Original policy, same date. ^f4

## Views
- Library inference: required independent circuits are potential reusable infrastructure; the accepted same-vendor choice leaves shared software exposure possible. Sudden-pressure alternatives warrant site-specific investigation as an existing technology-diverse trip. ^v1

## Summary
PJM requires redundancy in important applications without universally requiring vendor diversity. Generator, line and transformer requirements differ.

## Key numbers
- General scope includes ≥100-MVA generators and ≥200-kV transmission, with additional critical 100–200-kV facilities (§1, p.8).
- The ground-fault exemption in f4 must not be applied to generator phase-fault redundancy.

## Methods and limits
Design requirements, not installation counts. New projects follow the applicable revision; older equipment may be retrofitted when modified (§1). A pressure scheme's physical coverage, speed, lockout and supply still need auditing. Independent DC circuits do not necessarily mean separate batteries.
