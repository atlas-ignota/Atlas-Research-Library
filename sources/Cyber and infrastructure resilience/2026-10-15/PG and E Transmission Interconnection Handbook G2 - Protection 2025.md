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
title: "PG&E Transmission Interconnection Handbook, Section G2: Protection and Control Requirements for Transmission Generation Entities"
author: ["Pacific Gas and Electric Company"]
issued: "2025-07-10"
publisher: "Pacific Gas and Electric Company"
report-number: "Transmission Interconnection Handbook G2"
link: "https://www.pge.com/content/dam/pge/docs/about/doing-business-with-pge/g2.pdf"
tier: 2
---

# PG&E Transmission Interconnection Handbook — G2 protection requirements

## Provenance
Original public handbook section dated July 10, 2025. Read purpose/applicability and G2.2–G2.4 (G2-1, G2-8–11). Found following the 2014 500-kV design paper. No DOI; this is a different work from that project paper.

## Who is behind it
PG&E's transmission interconnection requirements for generation entities at 50 kV and above. Primary design-policy evidence, not a current asset inventory.

## Facts
- General redundancy may use the "same manufacture and model number" (G2.2, G2-8–9). Original policy, July 2025. ^f1
- For PG&E-owned 500-kV equipment, G2.2.2 requires "dual vendor relays", including applicable lines, buses and high-side transformer protection (G2-9). Original policy, July 2025. ^f2
- Its 500-kV line requirement specifies "four concurrently independently operating protection relays", dual batteries, separated supporting paths and dual trip coils (G2-9). Original policy, July 2025. ^f3
- Communication-aided interconnection schemes can require matching remote-end "manufacture and firmware" (G2.4, G2-11). Original coordination requirement, July 2025. ^f4

## Views
- Library inference: PG&E's explicit dual-vendor requirement demonstrates an established high-consequence design option. The broader same-model permission prevents extrapolating that option to all PG&E generation interconnections. ^v1

## Summary
The handbook connects relay diversity to supporting DC, communications and trip-path provisions for 500-kV assets. Matching devices within one communications scheme and diversity across redundant schemes can coexist.

## Key numbers
- Four operating relays for the stated 500-kV line design; not four manufacturers (f2–f3).
- Section applicability starts at 50 kV; its 500-kV class operates at 525 kV (G2-1/G2-9).

## Methods and limits
Requirements establish intended design, not installation compliance or firmware-compromise resistance. Digital protection and exact firmware qualification remain part of the specified architecture. No incremental cost is supplied.
