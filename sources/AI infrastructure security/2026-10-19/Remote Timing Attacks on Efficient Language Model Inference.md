---
type: source
kind: paper
title: "Remote Timing Attacks on Efficient Language Model Inference"
author: ["Carlini, Nicholas", "Nasr, Milad"]
issued: 2024-10-22
publisher: "arXiv"
link: "http://arxiv.org/abs/2410.17175"
arxiv: "2410.17175"
accessed: 2026-10-19
tier: 2
areas: ["AI infrastructure security"]
topics: ["Encrypted LLM traffic analysis and padding"]
found-by: "codex-2"
written-by: "gpt-6 (Codex)"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# Remote Timing Attacks on Efficient Language Model Inference

**Provenance.** Original attack paper found through Whisper Leak's prior-work discussion; read the arXiv v1 HTML, focusing on the mechanisms and production experiments in §§V–VI. Bibliographic metadata verified by the helper. No separate assertion is made that the entire manuscript or every local experiment was reviewed.

**Who is behind it.** Nicholas Carlini and Milad Nasr, security/privacy researchers. The inspected article identifies Google DeepMind affiliation. This is original researcher-controlled testing of local inference and named production services; hypotheses about proprietary inference optimizations are not provider-confirmed internal details.

## Facts

- A real OpenAI API experiment distinguishes sequential-number from random-number prompts: "94.7% accuracy at distinguishing these two queries" (Figure 4 and §V-B). Original controlled GPT-3.5 traffic test reported October 2024, exact collection date unstated, using 500 training requests and another 500 testing requests, observed over HTTPS by an on-path host. This is two-class prompt discrimination, not arbitrary prompt reconstruction or cross-tenant cache extraction. ^f1
- Web-interface topic classification reaches 79% for GPT-4 and 82% for GPT-4o: "For the topic identification task the overall accuracy is" introduces those model-specific rates (§V-E, Figure 10; percentages also stated in prose). Original controlled captures: forty medical/programming questions, twenty repetitions per question, a CNN using timing and packet sizes over the first 400 packets. The collection date is unstated; the paper is dated October 22, 2024. ^f2
- The disclosure chronology is "OpenAI in January 2024, and Anthropic in April 2024" (Introduction, disclosure paragraph). Original researchers' account of notification, not evidence of a patch or a mitigation rollout date. ^f3

## Views

- Carlini and Nasr argue that data-dependent inference optimizations create remotely visible timing signatures. They reason from controlled speculative-decoding behavior and measured API speed patterns, but explicitly do not identify the exact optimization used by the proprietary services (§V-A). A timing signature should not be labeled confirmed speculative decoding without that qualification. ^v1

## Summary

The paper broadens LLM side-channel analysis beyond output token lengths and shared caches. Efficient inference may generate predictable text faster than unpredictable text, making prompt properties distinguishable even when content remains encrypted. Its passive attack first learns timing distributions for known query classes, then classifies an observed response. Active attacks additionally require influence over part of the victim's conversation; that stronger access should not be merged into the passive threat model.

The inspected production sections include OpenAI and Anthropic API traffic and OpenAI's web interface. A GPT-3.5 two-query task achieves 94.7% accuracy (§V-B, Figure 4). That favorable binary task differs from classifying broader sensitive topics: a web-interface experiment distinguishes medical advice from programming assistance at 79% and 82% for GPT-4 and GPT-4o (§V-E). Those results combine timing and packet sizes, rather than isolating the contribution of cache sharing. Vendor transport grouping can alter the observed timing, and the researchers adapt their analysis to clustered tokens.

This is a primary historical demonstration against actual commercial interfaces in controlled sessions. It does not show interception of unrelated customers, nor verify a vendor's internal implementation. Notification dates are given, but a dated effective provider fix is not established in the sections read. Its main value for this lane is showing that removing a token-length signal or isolating a cache does not by itself settle every inference-dependent traffic channel.

## Key numbers

- GPT-3.5 two-query accuracy 94.7%; 500 training and 500 test requests (§V-B, Figure 4).
- Web topic accuracy: GPT-4 79%, GPT-4o 82%; forty questions × twenty repetitions (§V-E).

## Methods and limits

- Query classes, access model, transport and packet preprocessing differ across experiments; no single universal leak rate is justified.
- Production architecture/optimization attribution remains inference.
- Sections outside the stated reading focus are not treated as independently reviewed here.
