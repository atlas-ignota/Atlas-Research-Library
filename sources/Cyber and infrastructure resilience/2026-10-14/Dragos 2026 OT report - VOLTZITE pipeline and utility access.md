---
type: source
kind: post
title: "Dragos OT Cybersecurity Report: Adversaries Increase Real-World Impact, Map Control Loops Across Industrial Infrastructure"
author: ["Dragos"]
issued: 2026-02-17
publisher: "Dragos"
link: "https://www.dragos.com/resources/press-release/dragos-2026-year-in-review-new-ot-threats-ransomware"
accessed: 2026-10-14
tier: 2
areas: ["Cyber and infrastructure resilience"]
topics: ["Verifying a threat is gone after eviction or eradication"]
found-by: "codex-1"
written-by: "gpt-6"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# Dragos OT Cybersecurity Report: Adversaries Increase Real-World Impact, Map Control Loops Across Industrial Infrastructure

**Provenance.** Publisher's February 17, 2026 release announcing its 2026 OT/ICS Cybersecurity Report and Year in Review, covering 2025. Read the release, especially the SYLVANITE and VOLTZITE sections. The full underlying report was linked but not read; this note is about the release, not a substitute for it.

**Who is behind it.** Dragos sells OT detection, monitoring and incident response. It reports direct customer investigations but anonymizes victims and withholds forensic records. The release explicitly markets its products and calls its analysis comprehensive; that language is promotional. Commercial cluster names need not match government actor identities exactly.

## Facts

- Dragos says it directly observed SYLVANITE during incident response at "U.S. electric and water utilities" (Details of the 2025 Year in Review → new threat groups). As of 2025, published February 2026; original vendor investigations, no operator count. It reports Ivanti exploitation, Active Directory credential extraction and foothold handoffs to VOLTZITE. ^f1
- It reports: "VOLTZITE compromised Sierra Wireless Airlink cellular gateways to access U.S. midstream pipeline operations and then pivoted to engineering workstations" (VOLTZITE Stage 2 subsection). Same period; original vendor claim, unnamed operators and unreported sample size. ^f2
- Dragos observed engineering-software manipulation to extract configuration/alarm data, "investigating what operational conditions would trigger process shutdowns" (same subsection). Original vendor observation; does not assert actual process shutdown or physical damage in this passage. ^f3
- Its identity qualification is explicit: "VOLTZITE shares technical overlaps with Volt Typhoon" (same subsection). Original clustering statement, not confirmation every VOLTZITE case is the exact government-defined Volt Typhoon campaign. ^f4

## Views

- Dragos elevates VOLTZITE to Stage 2 of the ICS Cyber Kill Chain based on the closer access and study of process conditions (same subsection). This is its analytic classification; no quantified confidence or completed destructive outcome is supplied. ^v1

## Summary

The release adds a relevant 2025 observation period to the older official Volt Typhoon record. Dragos describes access to U.S. midstream pipeline operations through cellular gateways and movement to engineering workstations, including extraction of configuration and alarm information to understand shutdown conditions. That places the reported activity closer to operational systems than a generic corporate IT foothold.

It also reports an access-provider ecosystem: SYLVANITE exploited utility systems and handed established access to VOLTZITE. The release identifies direct incident-response observations at U.S. electric and water utilities, but does not provide victim identities, counts or enough case-level chronology to determine whether these were initial compromises or returns to previously cleaned networks.

The evidence is substantial as an attributed vendor account, yet narrower than a verified national assessment. Dragos says its VOLTZITE cluster technically overlaps Volt Typhoon; that should not become an automatic one-to-one identity claim. Its Stage 2 designation is an analytic judgment about capability development. The quoted passage establishes investigation of shutdown conditions, not a successful destructive shutdown. The underlying report and forensic evidence would be needed to test scope, access dependencies and remediation outcomes.

## Key numbers

No operator total or eviction denominator is supplied for these cases. The relevant observation year is 2025, not the release year 2026.

## Methods and limits

Press summary of annual threat research and direct incident responses. The underlying report was not read. Customer selection, cases and sensor coverage are undisclosed; reputational/product incentives matter. No verified repeat-compromise rate can be inferred.
