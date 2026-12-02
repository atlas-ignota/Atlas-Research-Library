---
type: "source"
kind: "webpage"
title: "Deployment — CERT Guide to Coordinated Vulnerability Disclosure"
author: ["CERT Coordination Center"]
publisher: "Carnegie Mellon University Software Engineering Institute"
link: "https://certcc.github.io/CERT-Guide-to-CVD/topics/phases/deployment/"
accessed: "2026-10-16"
tier: 3
areas: ["AI infrastructure security"]
topics: ["Defensive preparation during coordinated disclosure and restricted AI access"]
found-by: "codex-2"
written-by: "gpt-6 (Codex; exact serving variant not exposed)"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Deployment — CERT Guide to Coordinated Vulnerability Disclosure

**Provenance.** Read the current guide chapter including CVD Goes to Washington, which reflects on Spectre/Meltdown. Repository README distinguishes the living guide from its original 2017 PDF; no initial date assigned to this revised chapter.

**Who is behind it.** CERT/CC practitioners coordinate vulnerability disclosures. Their operational guidance is authoritative about process, not proof of measured deployment coverage.

## Facts
- The chapter documents congressional requests to distinguish "availability, not application, of patches" after Spectre/Meltdown (Patch Availability is not Patch Deployment). As accessed October 16, 2026; original account of the request, not a quantitative audit. ^f1

## Views
- CERT/CC recommends monitoring deployment through inventories, scans or update telemetry (Post-Publication Monitoring). It considers privately notifying every affected stakeholder impractical, with public disclosure usually the best notification route (Patch Availability). ^v1
- It recommends advance warning where feasible for infrastructure operators requiring additional testing (Close-hold software communities). No quantified optimum delay or coverage target is supplied. ^v2
