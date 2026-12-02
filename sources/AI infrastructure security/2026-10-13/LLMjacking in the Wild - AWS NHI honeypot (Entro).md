---
type: source
kind: post
title: "LLMjacking in the Wild: How Attackers Recon and Abuse GenAI with AWS NHIs"
author: ["Cabra, Peleg"]
issued: 2025-03-04
publisher: "Entro"
link: "https://entro.security/blog/llmjacking-in-the-wild-how-attackers-recon-and-abuse-genai-with-aws-nhis/"
accessed: 2026-10-13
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

# LLMjacking in the Wild: How Attackers Recon and Abuse GenAI with AWS NHIs

**Provenance.** Named lead, read by the delegated AI-service reader through the web tool's original article extraction on October 13, 2026. Its extraction supplied title/date/author and the methods/results. Parent opening of the same URL redirected to a SailPoint product page; current live availability of the article was not established. No archive URL was found.

**Who is behind it.** Peleg Cabra, Entro's Director of Product Marketing. Vendor-controlled leaked-credential experiment monitored through its own product; a marketing report with undisclosed sample size and observation duration.

## Facts

- First reconnaissance arrived “within 17 minutes on average”, fastest nine minutes after deliberate AWS credential exposure (Fast & Curious). Original honeypot result reported in March 2025; this is exposure-to-attacker activity. ^f1
- The experiment ensured “no actual AI workloads could be executed” (LLMJacking Live). Original test constraint; no successful workload whose persistence or removal could be measured. ^f2

## Views

- Cabra promotes credential governance and detection based on the rapid reconnaissance (Conclusion). Product advocacy, not measured alert-to-containment performance. ^v1
