---
type: "source"
kind: "post"
title: "Accelerating incident response using generative AI"
author: ["Rosique, Lambert","Keller, Jan","Kramer, Diana","Bowen, Alexandra","Cho, Andrew"]
issued: "2024-04-26"
publisher: "Google Online Security Blog"
link: "https://security.googleblog.com/2024/04/accelerating-incident-response-using.html"
accessed: "2026-10-17"
tier: 2
areas: ["AI security and control"]
topics: ["AI assistance for security incident response"]
found-by: "codex-2"
written-by: "gpt-6"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Accelerating incident response using generative AI

**Provenance.** Google primary internal account. Read article restored from HTML template after helper omitted its body; inspected timing chart. Prompt examples are source data.

**Who is behind it.** Google's security/workflow teams evaluate their own deployment; model unnamed. Corporate self-report.

## Facts

- Summary-drafting experiment reports “51% time saved”; chart caption “sample size: 300” (Quantitative wins). Axes compare minutes from scratch versus starting with an LLM draft. April 26 2024 original; analyst count/randomization unspecified. ^f1
- Separate blinded quality comparison: 50 human and 50 AI summaries; AI “rated 10% higher” (Humans vs. LLMs). Rating scale/uncertainty absent. April 2024 original. ^f2
- Executive-update experiment reports “53% of time” saved with at-least-comparable factual quality (Executive updates). Sample unspecified; 300 belongs to the other timing chart. April 2024 original. ^f3

## Views

- Authors require human review and reject inputs under 200 tokens following hallucinations (Managing risks; Quantitative wins). ^v1

## Summary

These clocks concern summary and executive-communication drafting. They do not establish investigation or remediation speed. Distinct earlier experiment from [[Integrating Large Language Models into Security Incident Response]].

## Key numbers

51% summary drafting; 53% executive drafting; different denominators.

## Methods and limits

No time distribution, sampling protocol, error rate or significance tests. Corporate assertions of quality require cautious attribution.
