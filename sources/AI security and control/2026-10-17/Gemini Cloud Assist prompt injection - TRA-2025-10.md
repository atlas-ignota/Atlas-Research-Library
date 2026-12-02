---
type: source
kind: report
title: "Google Cloud Platform (GCP) Gemini Cloud Assist Prompt Injection Vulnerability"
author: ["Tenable Research","Matan, Liv"]
issued: 2025-03-19
publisher: "Tenable"
link: "https://www.tenable.com/security/research/tra-2025-10"
report-number: "TRA-2025-10"
accessed: 2026-10-17
tier: 2
areas: ["AI security and control"]
topics: ["Prompt injection against security analysis and incident response"]
found-by: "codex-1"
written-by: "gpt-6"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# Google Cloud Platform (GCP) Gemini Cloud Assist Prompt Injection Vulnerability

**Provenance.** Original advisory, found through log-injection citations. Same disclosure also appears in Matan's [September 30 Trifecta post](https://www.tenable.com/blog/the-trifecta-how-three-new-gemini-vulnerabilities-in-cloud-assist-search-model-and-browsing). AI-directed payload omitted.

**Who is behind it.** Tenable researcher; vendor disclosure, with Google's responses reported by Tenable.

## Facts
- Injection entered through a "User-Agent HTTP header" (Steps to Reproduce). Original PoC, disclosed March 2025. ^f1
- December 19, 2024: "Tenable reports the finding"; January 2, 2025: "Google confirms" (Disclosure Timeline). Original account. ^f2
- March 5, 2025: "Google says the issue is fixed"; March 19: "Initial release" (timelines). Original account. ^f3
- Mitigation: "stop rendering hyperlinks" for every log-summary response (Solution). Original reported product change, March 2025. ^f4

## Views
- Tenable identifies phishing and potential integration abuse; no demonstrated code execution. ^v1

## Summary
Attacker-written logs contaminated Gemini's summary with a phishing presentation. Google's rendering change addressed that route, without establishing general injection resistance.

## Key numbers
- No attack or post-fix success-rate denominator.

## Methods and limits
- Researcher PoC against a real product; acknowledged fix, no measured retest reported. Other Trifecta vulnerabilities have different mechanisms.
