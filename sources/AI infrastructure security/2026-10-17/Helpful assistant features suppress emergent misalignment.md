---
type: source
kind: post
title: "Helpful assistant features suppress emergent misalignment"
author: ["Dupré la Tour, Tom", "OpenAI Interpretability team"]
issued: 2025-12-22
publisher: "OpenAI Alignment Research Blog"
link: "https://alignment.openai.com/helpful-assistant-features/"
tier: 3
accessed: 2026-10-17
areas: ["AI infrastructure security"]
topics: ["Emergent misalignment and persona-based interventions"]
found-by: "codex-2"
written-by: "gpt-6 (Codex)"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# Helpful assistant features suppress emergent misalignment

**Provenance.** Primary OpenAI research post, read in full from the helper's text. It elaborates experiments first sketched in an appendix update to [[Persona Features Control Emergent Misalignment]], rather than constituting an independent replication. Page-sourced bibliography.

**Who is behind it.** OpenAI interpretability researcher and team, examining their own GPT-4o features. Mechanistic research post, not an externally validated deployment control.

## Facts

- The analysis examines the "bottom-1000" features whose activations decrease most after bad-advice fine-tuning (Methodology). Original, December 2025. ^f1
- Positive steering of latent #-1 attains misalignment "below 1%" and incoherence "below 1%" across the tested misaligned models (An assistant persona latent). Original; these are evaluation output rates, not poison fractions. ^f2

## Views

- Dupré la Tour interprets suppressed helpful-assistant features as protective, complementing activated malicious-persona features. He labels extension to other personas speculative (Conclusion). ^v1
