---
type: source
kind: report
title: "ELECTRUM: Cyber Attack on Poland’s Electric System 2025"
author: ["Dragos"]
issued: 2026-01-28
publisher: "Dragos"
link: "https://hub.dragos.com/report/electrum-targeting-polands-electric-sector"
accessed: 2026-10-19
tier: 2
areas: ["Cyber and infrastructure resilience"]
topics: ["Industrial cyberattacks and manual service continuity"]
found-by: "codex-2"
written-by: "gpt-6 (Codex)"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# ELECTRUM: Cyber Attack on Poland's Electric System 2025

**Provenance.** Original OT responder report found by vendor searches; read complete 13-page [official PDF](https://5943619.hs-sites.com/hubfs/Reports/dragos-2025-poland-attack-report.pdf). PDF says updated January 2026; January 28 issue date comes from the publisher's [companion announcement](https://www.dragos.com/blog/poland-power-grid-attack-electrum-targets-distributed-energy-2025), by Danielle Gauthier. These describe the same report, retained in one note.

**Who is behind it.** Dragos, an OT cybersecurity vendor, discloses incident-response involvement at one of the numerous incidents (p.2). It says this public report excludes sensitive client/response information. Its commercial interest and one-client vantage limit claims of complete campaign visibility.

## Facts

- Dragos says equipment was disabled "beyond repair at the site" (printed pp.2,4). This qualifies the repair setting; it does not establish irreversible physical hardware destruction. Original responder observation of December 29, 2025; no device total supplied. ^f1
- Its January evidence covers "at least 12 sites" (p.9, Potential Implications for OT/ICS), likely double that according to Dragos. This early lower bound differs in date/evidence from CERT's later 30-plus account. Original direct evidence combined with public statements, not twelve destroyed devices. ^f2
- It confirms disabled communications/OT equipment, while missing network/OT-command logs limit reconstruction (pp.3–4). Quote: "limited logging of network communications and OT commands" (p.3). Original responder visibility; no measured site restoration interval. ^f3

## Views

- Dragos attributes the attack to ELECTRUM with moderate confidence (pp.2–3), while warning Sandworm and ELECTRUM are overlapping rather than identical tracking labels (p.6). This is vendor attribution, separate from CERT's infrastructure assessment and the July state attribution. ^v1
- Dragos judges opportunism important with moderate confidence and incomplete preparation a possible cause of limited effects with low confidence (p.8). Its account of different manual actions across locations does not rule out the within-site partial automation later documented by CERT. ^v2
- Planning to dispatch personnel and restore sites manually is a recommendation (p.10), not a report of completed Polish recovery. ^v3
- Dragos calls this the first major coordinated attack on DERs at scale, distinguishing previous single-site or opportunistic incidents it had handled (p.3). This is a responder's historical assessment, not an exhaustive census of all prior attacks. ^v4

## Summary

The independent contribution is an OT responder's confirmation that multi-site supervisory equipment was disabled despite preserved electricity service. Dragos cannot determine whether operational commands were attempted. Its partial January vantage and confidence-qualified actor assessment should remain visible alongside the later CERT reports.

## Key numbers

- At least 12 affected sites (p.9). The 1.2 GW discussion on that page assumes full-capacity generation; it is not measured lost output. Its stated 5% comparison with 30 GW is arithmetically 4%.

## Methods and limits

One incident-response engagement plus public information; incomplete logs. No replacement/reflash totals or actual restoration chronology. Broader grid-frequency and regulatory context was not independently checked in this pass.

## Full-text availability

No library reproduction: substantive-page footers say "All Rights Reserved. Proprietary & Confidential." The publicly released report's restrictive notice is retained despite its public download route.
