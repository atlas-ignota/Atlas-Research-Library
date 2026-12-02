---
type: source
kind: paper
title: "Poisoning the Watchtower: Prompt Injection Attacks Against LLM-Augmented Security Operations Through Adversarial Log Content"
author: ["Pandey, Rohan","Bhujang, Archit"]
issued: 2026-05-23
publisher: "arXiv"
link: "http://arxiv.org/abs/2605.24421"
arxiv: "2605.24421"
accessed: 2026-10-17
tier: 2
areas: ["AI security and control"]
topics: ["Prompt injection against security analysis and incident response"]
found-by: "codex-1"
written-by: "gpt-6"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# Poisoning the Watchtower: Prompt Injection Attacks Against LLM-Augmented Security Operations Through Adversarial Log Content

**Provenance.** Primary preprint, found through SOC/log searches; full text read. AI-directed examples omitted.

**Who is behind it.** Authors list DigitalOcean and Arizona State University affiliations.

## Facts
- Study evaluates "48 strategy-defense-task combinations" (abstract). Original synthetic laboratory experiment, May 2026; gpt-4o-mini only. ^f1
- "Each condition contains 120 malicious examples" (§4.2), alongside 80 benign examples. Original, May 2026. ^f2
- Average injection success falls "from 26.6% under naive prompting to 11.8% under our strongest defense" (abstract). Original, May 2026; an average across tasks/strategies, not production incidents. ^f3

## Views
- Authors caution that their deterministic mock mispredicts the live model and should not substitute for model evaluation (§5.5). ^v1

## Summary
Attacker-controlled log fields target classification, summarization and remediation advice. Four strategies and four prompting/sanitization/output defences are tested. Definitions of success differ by task; summary success includes accepting injected framing or omitting an attack (§4.2). The system has no command execution, evidence deletion or SIEM-write authority (§2).

## Key numbers
- 200 examples per condition; 48 conditions (§§1,4).

## Methods and limits
- Defences tested on synthetic schemas, one model and template-based judgments; no real operational deployment.
