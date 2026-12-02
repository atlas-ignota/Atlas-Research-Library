---
type: "source"
kind: "post"
title: "OpenClaw’s Skill Marketplace and the Emerging AI Supply Chain Threat"
author: ["Seetharam, Shresta Bellary","Mohamed, Nabeel","Melicher, Billy","Starov, Oleksii"]
issued: "2026-06-23"
publisher: "Palo Alto Networks Unit 42"
link: "https://unit42.paloaltonetworks.com/openclaw-ai-supply-chain-risk/"
tier: 2
accessed: "2026-10-17"
areas: ["AI security and control"]
topics: ["Package-registry compromise, removal and residual propagation"]
found-by: "codex-1"
written-by: "gpt-6 (Codex; exact serving variant not exposed)"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# OpenClaw’s Skill Marketplace and the Emerging AI Supply Chain Threat

**Provenance.** Primary skill-analysis report, published June 23 and updated June 24, 2026. Fetched original checked. Malicious AI-directed specimens were ignored and omitted.

**Who is behind it.** Palo Alto Networks researchers; commercial security-product promotion accompanies the investigation.

## Facts

- February–May investigation found "five unblocked skills" spanning credential stealers and other abuse (Executive Summary). As of publication; original selected cases, without a full scanned denominator. ^f1
- One AMOS delivery README used "22 MB of padding characters"; in mid-May "VirusTotal returned a clean verdict" while the skill remained downloadable (File Padding for Defense Evasion). Original analysis; registry-screening evasion, not an OS sandbox escape. ^f2
- Researchers say OpenClaw banned the accounts and "deleted all of the skills" after their reports (Executive Summary). As of June 23; researcher's report of provider response, not independently checked registry history. ^f3

## Views

- Unit 42 argues package screening needs behavioral/context analysis because apparently legitimate skills can conceal staged malware or injected incentives (Conclusion). ^v1

## Summary

These later cases test the limits of marketplace scanning after the VirusTotal partnership. They concern selected malicious artifacts, not five proven victim breaches. The padded payload supplies a concrete evasion mechanism; affiliate and trading-abuse examples have different objectives.

## Key numbers

- Five cases, including one 22 MB padded file (f1–f2); no prevalence rate.

## Methods and limits

- Artifact analysis and disclosed takedown requests. Scanner versions, agent versions, runtime permissions, download totals and victim outcomes are unspecified. Removal stops further distribution but does not prove cleanup on installed systems.
