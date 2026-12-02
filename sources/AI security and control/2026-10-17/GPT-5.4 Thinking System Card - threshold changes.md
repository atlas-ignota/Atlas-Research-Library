---
type: "source"
kind: "report"
title: "GPT-5.4 Thinking System Card"
author: ["OpenAI"]
issued: "2026-03-05"
publisher: "OpenAI"
link: "https://deploymentsafety.openai.com/gpt-5-4-thinking"
accessed: "2026-10-17"
tier: 1
areas: ["AI security and control"]
topics: ["Frontier capability thresholds and safeguard activation"]
found-by: "codex-1"
written-by: "gpt-6"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# GPT-5.4 Thinking System Card

**Provenance.** Official PDF and HTML, including March 17 mini appendix and April 24 monitorability revision. Read Preparedness, cyber safeguards and mini biology reassessment. No DOI or arXiv identifier shown for this card. Other version: [PDF](https://deploymentsafety.openai.com/gpt-5-4-thinking/gpt-5-4-thinking.pdf).

**Who is behind it.** OpenAI assesses its own models and interprets the new external wet-lab trial. Its internal Safety Advisory Group (SAG) accepts the safeguard argument; that is not an outside certification.

## Facts

- OpenAI continues to treat Thinking as High in biology and cyber: “applied the corresponding safeguards” (§5, p.15). As of March 5, 2026; original company designation and implementation claim. GPT-5.3-Codex is the cyber predecessor. ^f1
- The cyber scheme changes from suspicious-user downgrades: “We no longer downgrade the model for cyber use cases” (§5.3, pp.28–29). Original March card; message blocks and user enforcement replace the earlier arrangement, with different behavior for ZDR, trusted and other surfaces. ^f2
- The mini appendix was “added on March 17, 2026” (§6, p.32). Original edition marker; a later passage concludes GPT-5 did not meet Bio High and mini is also below High (§6.3.1, pp.33–35). This is a revised judgment, not proof that a formerly reached threshold disappeared. ^f3
- OpenAI retains “full safety training” for mini (§6.3.1, p.34) and leaves later, more capable models treated as High. Original March appendix; it does not establish a date on which GPT-5 production monitors were removed. ^f4

## Views

- OpenAI reads [[Measuring Mid-2025 LLM-Assistance on Novice Performance in Biology]] as strong counterevidence to meaningful novice enablement for GPT-5, despite low power, late GPT-5 availability and pooled model access. It considers those limitations insufficient to change its decision (§6.3.1). The trial authors' caveats should be read separately. ^v1

## Summary

The card documents both continuation and revision. GPT-5.4 Thinking inherits Bio High treatment and receives the cyber High safeguard stack. The latter combines model refusals, topical classifiers, a reasoning safety monitor, message-level blocks, account enforcement and identity-based Trusted Access for Cyber. OpenAI says the earlier strategy of downgrading suspicious users to a below-High model has been replaced. Exact thresholds and coverage vary by product and customer cohort.

The later mini appendix reassesses the original GPT-5. OpenAI argues that the physical-lab trial provides stronger evidence than proxy benchmark scores that GPT-5 did not meaningfully uplift novices under its criterion. It uses similarity to GPT-5 to classify mini below High, retaining safety training. This is a dated classification decision with an explicit evidential rationale. It is not evidence that all High safeguards were disabled for the original GPT-5, nor that the more capable Thinking release was downgraded.

## Key numbers

- March 5 card; March 17 mini appendix. Wet-lab numbers are attributed to the original trial in its own note, not independent OpenAI measurements.

## Methods and limits

Developer judgment informed by benchmarks and an external multi-model trial. No outside audit of changed enforcement or resulting production risk. This retrieved PDF includes later revisions; do not attribute every passage to original launch day.
