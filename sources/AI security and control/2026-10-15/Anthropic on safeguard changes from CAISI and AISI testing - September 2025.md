---
type: source
kind: post
title: "Strengthening our safeguards through collaboration with US CAISI and UK AISI"
author: ["Anthropic"]
issued: 2025-09-12
publisher: "Anthropic"
link: "https://www.anthropic.com/news/strengthening-our-safeguards-through-collaboration-with-us-caisi-and-uk-aisi"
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

# Anthropic on safeguard changes from institute testing

**Provenance.** Developer's original post, found through NIST's September 25 endorsement; entire article read from its fetched text.

**Who is behind it.** Anthropic describes its own safeguards and voluntary government partnership. It benefits from confidence in both; no independent patch audit accompanies the post.

## Facts

- Opus 4/4.1 classifier prototypes were evaluated before deployment, alongside later testing. Access included unprotected/helpful-only variants, architecture/policies and “direct access to classifier scores” (Uncovering vulnerabilities; Key lessons). As of September 12, 2025; developer's original account. ^f1
- Anthropic says “We have patched these vulnerabilities” for prompt-injection findings, and credits another discovery with forcing it to “fundamentally restructure our safeguard architecture” (Uncovering vulnerabilities). Same date; developer attribution, not independent verification. ^f2

## Views

- Anthropic favors sustained, deep access; critical phases involved “daily communication channels” (Key lessons). No quantified confidence. ^v1

## Summary

Reported responses include architecture changes, injection patches and improved cipher/obfuscation filtering. These are concrete safeguard changes attributed to institute discoveries. The post combines pre- and post-deployment findings and does not identify which institute found each issue.

## Key numbers

Opus 4 and 4.1 named; release-specific access dates absent.

## Methods and limits

Iterative red teaming with privileged access. No patch-level dates, residual attack rates or final-version institute retest results.
