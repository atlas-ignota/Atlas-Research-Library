---
type: "source"
kind: "article"
title: "Meet the Brains Behind the Malware-Friendly AI Chat Service ‘WormGPT’"
author: ["Krebs, Brian"]
issued: "2023-08-08"
publisher: "Krebs on Security"
link: "https://krebsonsecurity.com/2023/08/meet-the-brains-behind-the-malware-friendly-ai-chat-service-wormgpt/"
accessed: "2026-10-17"
tier: 2
areas: ["AI infrastructure security"]
topics: ["AI-assisted cyber misuse incidents"]
found-by: "codex-2"
written-by: "gpt-6"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Meet the Brains Behind the Malware-Friendly AI Chat Service ‘WormGPT’

**Provenance.** Original interview and forum-account investigation, read article text before comments. Found through Cato/Trend references. No personal contact details or generated attack examples retained.

**Who is behind it.** Security journalist Brian Krebs; model attribution is an interviewed operator's claim, not inspected weights.

## Facts

- Rafael Morais said WormGPT had used "the GPT-J 6B model since the service was launched" (An Open Book). As of 2023-08-08; original interview, no checkpoint/training verification. ^f1
- The claimed differentiator was "our dataset [library] is big" (same section). This does not establish a training method or malware-specific fine-tune. ^f2
- Krebs recounts a SlashNext test generating an invoice-fraud lure (opening section), repeating [Daniel Kelley's investigation](https://slashnext.com/blog/wormgpt-the-generative-ai-tool-cybercriminals-are-using-to-launch-business-email-compromise-attacks/). The original URL redirected to unrelated Varonis marketing during this run; no victim payment is documented here. ^f3

## Views

- Morais presents attempted restrictions and benign uses while earlier marketing promoted illegality; self-interested claims, untested. ^v1

## Summary

Forum history and a direct interview corroborate who operated the service more strongly than what weights it ran. GPT-J attribution remains operator testimony. No training logs, malware dataset, measured capability gain or completed victimization chain is published.

## Key numbers

- GPT-J 6B is the claimed base; no independently measured customer or harm total.

## Methods and limits

Public-account tracing and interview; promotional statements cannot authenticate model internals.
