---
type: source
kind: post
title: "GitHub Actions Supply Chain Attack: A Targeted Attack on Coinbase Expanded to the Widespread tj-actions/changed-files Incident: Threat Assessment (Updated 4/2)"
author: ["Unit 42"]
issued: 2025
publisher: "Palo Alto Networks"
link: "https://unit42.paloaltonetworks.com/github-actions-supply-chain-attack/"
accessed: 2026-10-13
tier: 3
areas: ["AI infrastructure security"]
topics: ["Attacks on AI infrastructure and model weights"]
found-by: "codex-1"
written-by: "gpt-6"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# GitHub Actions Supply Chain Attack: A Targeted Attack on Coinbase Expanded to the Widespread tj-actions/changed-files Incident: Threat Assessment (Updated 4/2)

**Provenance.** Original recovered CI-log investigation, updated April 2; targeted AgentKit sections read.

**Who is behind it.** Commercial security researchers with preserved workflow evidence; victim statements repeated, not independently audited.

## Facts

- On March 14, 2025, "The attacker obtained a GitHub token with write permissions" to AgentKit (A Smoking Gun). Original log-based finding. ^f1
- Coinbase told investigators the attack was "unsuccessful at causing any damage" (Contacting Coinbase). As of March 19–April 2, 2025; repeats victim conclusion within original investigation. ^f2

## Views

- Unit 42 recommends dependency and CI security controls; downstream repository usage is potential exposure, not verified infection. ^v1
