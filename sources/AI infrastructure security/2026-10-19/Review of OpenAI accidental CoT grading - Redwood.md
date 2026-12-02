---
type: source
kind: post
title: "A review of “Investigating the consequences of accidentally grading CoT during RL”"
author: ["Shlegeris, Buck"]
issued: 2026-05-07
publisher: "Redwood Research blog"
link: "https://blog.redwoodresearch.org/p/openai-cot"
accessed: 2026-10-19
tier: 2
areas: ["AI infrastructure security"]
topics: ["Agent trace integrity and monitorability"]
found-by: "codex-1"
written-by: "gpt-6"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# A review of “Investigating the consequences of accidentally grading CoT during RL”

**Provenance.** Read complete review, linked by OpenAI's May disclosure. It reviews [[Investigating the consequences of accidentally grading CoT during RL]], not a new training experiment.

**Who is behind it.** Redwood's CEO; Alexa Pan and Ryan Greenblatt contributed. Specialist external critic given an early draft and discussions with OpenAI, without independent access to the full training evidence claimed here.

## Facts

- Shlegeris reports OpenAI added answers to his "most important questions" after draft feedback (How much does this analysis rely on information that wasn't provided?). Original account of the May 2026 review process. ^f1

## Views

- Shlegeris says the evidence "assuages 80%" of his adverse update from learning of CoT grading (Assessing the evidence). Subjective judgment, not a measured risk reduction; May 7, 2026. ^v1
- He assigns roughly 3% subjective plausibility to suppression of rare alarming disclosures despite mostly accepting the company's conclusion; stable aggregate monitorability may miss that failure. He also flags inherited SFT and output-to-CoT spillover (Assessing; Small amounts of RL training). ^v2

## Summary

The review accepts that weak reward differences and stable evaluation scores are moderately reassuring. It asks whether a rare, safety-relevant property could change without moving those metrics, and whether undisclosed training scale makes apparently weak pressure consequential. Its hypothetical power-seeking examples are counterexamples to an inference, not observed model behavior. External review improved the disclosure but did not independently replicate training.

## Key numbers

80% and roughly 3% are personal judgments (^v1–^v2); hypothetical trajectory proportions in the article are not measurements.

## Methods and limits

Document review and discussions, conditional on company-supplied evidence.
