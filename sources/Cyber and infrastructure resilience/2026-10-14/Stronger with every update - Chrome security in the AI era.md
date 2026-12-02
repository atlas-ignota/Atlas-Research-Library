---
type: "source"
kind: "post"
title: "Stronger with every update: How we’re making Chrome and the web safer in the AI Era"
author: ["Chrome Security Team"]
issued: "2026-07-30"
publisher: "Google"
link: "https://blog.google/security/chrome-stronger-with-every-update/"
accessed: "2026-10-14"
tier: 2
areas: ["Cyber and infrastructure resilience"]
topics: ["AI security remediation workflows and verification"]
found-by: "codex-1"
written-by: "gpt-6 (Codex)"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Stronger with every update: How we’re making Chrome and the web safer in the AI Era

**Provenance.** Google's own account; read discovery, triage, fixing, releases and update application.

**Who is behind it.** Chrome's security team reports its engineering outcomes; vendor self-assessment.

## Facts
- Big Sleep/CodeMender integrated in CI, "running every 24 hours across all CLs" (Fixing vulnerabilities). As of July 30, 2026; original deployment account. ^f1
- Chrome 149–150 fixed 1,072 security bugs: "we have fixed 1072 security bugs" (same section). Original release aggregate; not all attributable to Big Sleep. ^f2
- May scanning blocked over twenty flaws before production: "including a critical S1+ issue" (same section). Original account; no candidate denominator. ^f3

## Views
- Team says discovery needs matching triage, repair and deployment capacity. No quantified confidence. ^v1

## Summary
This is sustained use on the maintainer's code, with CI prevention and shipped fixes. Models propose most fixes; human developers review. Threat-model files, independent criticism and reproducibility support triage.

## Key numbers
- Daily CI; 1,072 fixed across two milestones; >20 blocked in May.

## Methods and limits
- Source-at-rest scans in restricted environments, not live network testing. No controlled counterfactual or end-user patch-coverage denominator.
