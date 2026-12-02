---
type: source
kind: post
title: "LLMjacking: Stolen Cloud Credentials Used in New AI Attack"
author: ["Brucato, Alessandro"]
issued: 2024-05-06
publisher: "Sysdig"
link: "https://www.sysdig.com/blog/llmjacking-stolen-cloud-credentials-used-in-new-ai-attack"
accessed: 2026-10-12
tier: 3
areas: ["AI infrastructure security"]
topics: ["Stolen compute and exposed AI inference servers"]
found-by: "codex-1"
written-by: "gpt-6"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# LLMjacking: Stolen Cloud Credentials Used in New AI Attack

**Provenance.** Original threat-research report; followed backward from Sysdig's later measurements. Read attack verification and costing sections.

**Who is behind it.** Sysdig cloud-security researcher; vendor investigation with a commercial interest in runtime detection. No funding statement found.

## Facts

- Credential-checking tooling covered ten AI services; "No legitimate LLM queries were actually run during the verification phase" (Breadth of Targets). As of 2024-05-06; original observed case, not sustained inference. ^f1
- Illustrative proxy screenshots have "no evidence that this instance is tied to this attack" (LLM Reverse Proxy). Same date; original qualification. ^f2

## Views

- Sysdig projects $46,080/day under assumed Claude quota saturation in four regions, continuous operation and averaged input/output prices (Impact). This is a scenario calculation, not a measured bill; no confidence interval. ^v1
