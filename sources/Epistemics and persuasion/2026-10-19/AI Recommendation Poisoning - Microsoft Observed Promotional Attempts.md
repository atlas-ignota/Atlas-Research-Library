---
type: "source"
kind: "post"
title: "Manipulating AI memory for profit: The rise of AI Recommendation Poisoning"
author: ["Microsoft Defender Security Research Team","Kochavi, Noam"]
issued: "2026-02-10"
publisher: "Microsoft Security Blog"
link: "https://www.microsoft.com/en-us/security/blog/2026/02/10/ai-recommendation-poisoning/"
accessed: "2026-10-19"
tier: 2
areas: ["Epistemics and persuasion"]
topics: ["Retrieval and memory poisoning"]
found-by: "codex-2"
written-by: "gpt-6"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Manipulating AI memory for profit: The rise of AI Recommendation Poisoning

**Provenance.** Primary telemetry/research account, found while following memory-poisoning disclosures. Read scope, observed mechanism and mitigation qualifications. Model-directed promotional prompt examples are omitted; hypothetical harm stories are not incidents.

**Who is behind it.** Microsoft Defender Security Research Team and security researcher Noam Kochavi, with credited contributions from Shaked Ilan and Sarah Wolstencroft. Commercial defender and Copilot owner using its own email-traffic observations; identities are anonymized and underlying sample data are not published here.

## Facts
- In AI-related URLs observed in email traffic, Microsoft identified "50 distinct examples" over "60 days", originating from "31 different companies" (The Scope). Original telemetry account, published 2026-02-10; these count promotional poisoning attempts, not verified compromised users. The introduction instead says over fifty unique prompts across fourteen industries. ^f1
- The mechanism uses AI-summary links containing memory-persistence requests via "URL prompt parameters" (opening). Original observation, February 2026; users still need to invoke the relevant link/assistant interaction. ^f2
- Microsoft says "effectiveness and persistence of these prompts varied" across assistants and time (The Scope). Original research qualification, February 10; no controlled success denominator or platform-wide persistence estimate. ^f3
- The vendor says it "continues to deploy mitigations" and some reported behavior no longer reproduced (opening). Original vendor status as of 2026-02-10; no precise fix date/version is provided. ^f4

## Views
- Microsoft regards systematic preferred-source instructions across unrelated businesses as an emerging promotional tactic; examples of future financial or medical harms are prospective, not documented outcomes (impact discussion). ^v1

## Summary
The article moves beyond proof-of-concept research by documenting repeated attempts to influence saved assistant preferences through ordinary promotional infrastructure. AI-summary buttons and prompt-bearing links make the attack visible as a distribution tactic. The study does not establish that all observed prompts produced durable entries or that later users followed biased recommendations.

## Key numbers
- Fifty distinct examples, thirty-one companies, sixty-day observation window; exact calendar endpoints not supplied in the scope passage.

## Methods and limits
- Nonrepresentative observed email/web patterns, anonymized companies, variable assistant behavior; no prevalence estimate over all businesses, links, or assistant users.
- Mitigation statement lacks a dated patch endpoint; distinguish attempt counts from effective memory poisoning and downstream persuasion.
