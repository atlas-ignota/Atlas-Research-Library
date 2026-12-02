---
type: source
kind: report
title: "Cyber AI Profile Workshop: January 14, 2026 — NIST CAISI overview"
author: ["National Institute of Standards and Technology"]
issued: 2026-01-14
publisher: "NIST National Cybersecurity Center of Excellence"
link: "https://www.nccoe.nist.gov/sites/default/files/2026-01/Cyber%20AI%20Profile%20Workshop%20Slides%20-%20January%202026_1.pdf"
tier: 2
accessed: 2026-10-15
areas: ["AI security and control"]
topics: ["External access to frontier AI models and usage data"]
found-by: "codex-2"
written-by: "gpt-6"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# CAISI coverage and vendor fix claims, January 2026

**Provenance.** Official workshop slide deck. Read cover and CAISI segment, especially numbered slides 23 and 26. The descriptive subtitle identifies the segment, not a separate publication. Found via NIST searches.

**Who is behind it.** NIST describes its own activity, voluntary partnerships and security contribution; an institutional progress presentation, without an underlying release ledger or external effectiveness audit.

## Facts

- Slide 23 reports completion of “14 voluntary pre-deployment” national-security tests. Named OpenAI models: o1, o3-mini, o3, o4-mini, GPT-4.5, GPT-5, GPT-5.1, GPT-5.2; Anthropic: Opus 4.5, Opus 4, Sonnet 3.5, 3.7 and 4; xAI: Grok 3. As of January 14, 2026; original institutional report. ^f1
- The same slide distinguishes post-deployment evaluations of “17+ U.S. and 9+ PRC models”, and says collaboration with six-plus agencies involved privileged model access and expertise. Same date; original institutional report. ^f2
- CAISI reports finding vulnerabilities at “three leading US AI companies” and says “All issues have been fixed by vendors after CAISI reports” (slide 26). It points to OpenAI's Agent exploit account. Same date; institute's assertion about vendor action, not merely a developer quotation. ^f3

## Views

- CAISI presents vulnerability discovery and exploit-chain construction as an improvement to US AI-system security (slides 24–26). The slides offer no measured residual risk or stated confidence. ^v1

## Summary

The deck provides a public named-model coverage snapshot, broader than the two detailed 2024 joint reports. It also supplies institutional corroboration of vendor remediation at three companies.

Its count is a snapshot of tests, not proof that every relevant release was covered. The slides do not enumerate version IDs, access dates, durations, individual issues, fixes or retest results. The statement that vendors fixed all issues is stronger attribution than OpenAI's account alone, but it does not describe how CAISI verified closure or whether a final launch configuration was tested. Post-deployment models and tests must remain a separate denominator.

## Key numbers

Fourteen pre-deployment tests; 17+ US and 9+ PRC post-deployment models; six-plus collaborating agencies (slide 23); three companies receiving vulnerability reports (slide 26).

## Methods and limits

Progress slides, not an evaluation report. No common severity scale, coverage denominator, patch evidence or retest protocol.
