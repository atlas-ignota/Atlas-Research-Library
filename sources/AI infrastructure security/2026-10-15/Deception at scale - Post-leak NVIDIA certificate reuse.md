---
type: "source"
kind: "report"
title: "Deception at scale: How malware abuses trust"
author: ["VirusTotal"]
issued: "2022"
publisher: "VirusTotal"
link: "https://assets.virustotal.com/reports/2022deception.pdf"
accessed: "2026-10-15"
tier: 2
areas: ["AI infrastructure security"]
topics: ["Model artifact signing and loading integrity"]
found-by: "codex-2"
written-by: "gpt-6 (Codex; exact serving variant not exposed)"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Deception at scale: How malware abuses trust

## Provenance

Original VirusTotal report, cover marked JUNE 22. Read methodology p.3 and signed-certificate analysis pp.5–7, including Figure 5. Retained for post-disclosure observation rather than its wider impersonation analysis. It repeats news of the NVIDIA theft; this note uses NVIDIA’s own notice for the awareness date.

## Who is behind it

VirusTotal analyzes submissions to its multi-engine malware service, which provides broad but selected visibility and has a commercial interest in threat intelligence. Its submission stream is not a census of executed malware or victim infections.

## Facts

- The report studies a "representative subset of submissions from our users" (Methodology p.3) and warns counts change with contributors, polymorphism and crawlers. Original methods statement; as of June 2022. ^f1

- Figure 5 is explicitly the timeline of NVIDIA-signed malicious samples "as first seen in VirusTotal" (p.7), spanning March–June 2022. It documents receipt of files after disclosure, not execution or acceptance by Windows clients. Original telemetry analysis; as of June 2022. ^f2

- The report observes two waves of such samples, the latter "still deciding to reuse the revoked certificates" (p.7). The report describes those certificates as revoked but supplies no CA revocation-publication timestamp. Original observation plus report’s revocation characterization; as of June 2022. ^f3

## Views

VirusTotal argues signing and familiar software identities can exploit users’ and security software’s trust (pp.5–7). The NVIDIA wave interpretation is exploratory (the report says it looks like two waves), without causal attribution or quantified confidence. ^v1

## Summary

This telemetry view adds a post-warning observation that a vendor notice alone cannot supply. Malware files carrying the stolen NVIDIA signing identities kept appearing in VirusTotal after public disclosure. The report’s Figure 5 shows two waves rather than an instantaneous end to use.

The endpoint must remain precise. VirusTotal first receipt is neither the signing date nor the first distribution date, and neither is a measured infection. Continued use of a revoked key could reflect weak client validation, social engineering value, experimentation or simply collection delays. This report does not distinguish those causes or test whether certificate revocation stopped execution. Its use of revoked does not supply a date that can be combined with NVIDIA’s awareness statement into a measured revocation delay.

The case motivates monitoring beyond the owner’s response declaration. A post-loss exercise can look for subsequent artifact reuse and verify downstream action. It should still distinguish observing a copy, demonstrating usable inference and measuring harm. A circulating model file is a different outcome from a deployed malicious capability.

## Key numbers

- Figure 5’s observation window covers March–June 2022; no reliable per-wave count is transcribed from the graphic (p.7; f2).

- Broader report counts mix malware and potentially unwanted applications; those totals are not used as NVIDIA-case harm measures.

## Methods and limits

Selected submission telemetry, classification thresholds and first-seen timestamps. No direct client-enforcement test, victim denominator or causal estimate of the effect of revocation.
