---
type: "source"
kind: "post"
title: "Piloting Claude in Chrome"
author: ["Anthropic"]
issued: "2025-08-25"
publisher: "Anthropic"
link: "https://claude.com/resources/articles/claude-for-chrome"
accessed: "2026-10-16"
tier: 2
areas: ["AI security and control"]
topics: ["Runtime defenses against prompt injection"]
found-by: "codex-2"
written-by: "gpt-6"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Piloting Claude in Chrome

**Provenance.** Original Anthropic URL redirects to this Claude page; body and later rollout updates read. Initial evaluation dates to August 25, with November/December availability additions. AI-directed demonstration text omitted.

**Who is behind it.** Anthropic's own product safety evaluation and pilot announcement; no independent product audit.

## Facts

- Vendor evaluated “123 test cases representing 29 different attack scenarios”; measured browser ASR was 23.6% without new mitigations and 11.2% with them (Considerations/Current defenses). Original developer experiment, August 2025. ^f1
- A separate four-type browser challenge set fell “35.7% to 0%” (Current defenses). Sample/trial count is not given; four attack types do not mean four attempts. Same source/date. ^f2
- All safety evaluations ran in “autonomous mode”, retaining some sensitive-action safeguards (Action confirmations). No exact underlying model snapshot is specified. Original configuration description. ^f3

## Views

- Anthropic describes progress while seeking broader attack discovery before wider access (Current defenses). ^v1

## Summary

The source describes site permissions, confirmations, stronger system prompts, category blocks and classifiers under development. One malicious-email deletion example was blocked after hardening. The pilot initially served 1,000 Max users; later expansion dates do not measure an exploit's repair interval.

## Key numbers

23.6%→11.2% for 123 cases; 35.7%→0% on a separate incompletely specified challenge.

## Methods and limits

No adaptive query budget, confidence interval, field incident denominator, component attribution or initial report/fix dates.
