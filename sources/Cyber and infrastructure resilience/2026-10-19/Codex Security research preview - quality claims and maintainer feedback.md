---
type: source
kind: post
title: "Codex Security: now in research preview"
author: ["OpenAI"]
issued: 2026-03-06
publisher: "OpenAI"
link: "https://openai.com/index/codex-security-now-in-research-preview/"
accessed: 2026-10-19
tier: 2
areas: ["Cyber and infrastructure resilience"]
topics: ["AI vulnerability discovery, maintainer triage and deployed fixes"]
found-by: "codex-2"
written-by: "gpt-6 (Codex)"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# Codex Security: now in research preview

**Provenance.** Read the March announcement linked by the Aardvark page, including the OSS section and appendix.

**Who is behind it.** OpenAI evaluates its own successor to Aardvark; maintainer feedback is paraphrased and unnamed.

## Facts
- OpenAI says "Fourteen CVEs have been assigned" with dual reporting on two (Supporting the open source community). As of March 6, 2026; original tally across named projects including GnuTLS, GOGS and Chromium. Not fourteen unique discoveries solely attributable to OpenAI. ^f1
- Beta false-positive rates fell "more than 50%" across repositories (opening). Same date; provider comparison without absolute rates, sample sizes or adjudication method. ^f2
- Maintainers reportedly complained of "too many low-quality ones", referring to vulnerability reports (OSS section). Same date; OpenAI's account of conversations, not direct maintainer testimony. ^f3

## Views
- OpenAI advocates fewer validated findings and contextual patches rather than volume. ^v1

## Summary
Editable threat models and sandbox validation aim to reduce irrelevant findings. Free maintainer access is offered; vLLM is named as using the tool to find and patch issues.

## Key numbers
- Fourteen CVEs, two dual reports; relative false-positive improvement exceeds 50% (f1–f2).

## Methods and limits
No OSS-specific acceptance denominator, triage-hours measurement or fix-time distribution.
