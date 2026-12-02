---
type: source
kind: post
title: "Frontier model security"
author: ["Anthropic"]
issued: 2023-07-25
publisher: "Anthropic"
link: "https://www.anthropic.com/news/frontier-model-security"
accessed: 2026-10-13
tier: 3
areas: ["AI infrastructure security"]
topics: ["Training-pipeline access, filtering and poisoning audits","Internal deployment controls at AI developers","Insider controls in nuclear and classified programmes","Insider threats and access controls at AI organisations"]
found-by: "codex-1"
written-by: "gpt-6 (Codex)"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# Frontier model security

**Provenance.** Official policy announcement; read in full after a two-party-control search.

**Who is behind it.** Frontier developer advocating its own security program and procurement requirements; implementation is self-reported.

## Facts
- Anthropic reports implementing two-party controls, SSDF and SLSA: "Anthropic is implementing two-party controls" (Cybersecurity Best Practices). As of 2023-07-25; original company statement. ^f1

## Views
- Anthropic calls two-party control necessary throughout development, training, hosting and deployment, arguing that major technology companies use it against advanced attackers and insiders. The proposed access rule is "no person has persistent access to production-critical environments" (Cybersecurity Best Practices); coworkers approve justified, temporary access. ^v1
- It expects protections to need further enhancement as capabilities increase (same section); this is a best-practice argument, without a collusion threshold or demonstrated state-attack assurance. ^v2
