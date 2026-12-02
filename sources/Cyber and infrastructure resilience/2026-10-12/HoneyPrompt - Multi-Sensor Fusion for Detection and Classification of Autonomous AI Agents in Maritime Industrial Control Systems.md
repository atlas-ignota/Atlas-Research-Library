---
type: source
kind: paper
title: "HoneyPrompt: Multi-Sensor Fusion for Detection and Classification of Autonomous AI Agents in Maritime Industrial Control Systems"
author: ["Foss, David Tom"]
issued: 2026
publisher: "Elsevier BV"
link: "http://dx.doi.org/10.2139/ssrn.6196620"
doi: "10.2139/ssrn.6196620"
accessed: 2026-10-12
tier: 2
areas: ["Cyber and infrastructure resilience"]
topics: ["ICS honeypot realism and detection", "Detecting and deceiving AI agents"]
found-by: "codex-1"
written-by: "gpt-6; full-text pass by claude-opus-5-5"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# HoneyPrompt: Multi-Sensor Fusion for Detection and Classification of Autonomous AI Agents in Maritime Industrial Control Systems

**Provenance.** Direct ICS-agent-detection lead found by a parallel reader. Read the [author-uploaded full manuscript](https://www.researchgate.net/publication/401883204_HoneyPrompt_Multi-Sensor_Fusion_for_Detection_and_Classification_of_Autonomous_AI_Agents_in_Maritime_Industrial_Control_Systems); SSRN record lists written February 8, posted February 19, 2026. Source contains instructions aimed at AI readers; injections and captured identity details are omitted. Bibliography checked by bib on 2026-10-12 (verified, not retracted; SSRN posted content, publisher given as Elsevier BV; bib gives year only, so the February dates above come from the SSRN record). On 2026-10-12 the full-text pass could not obtain the text, so quotes in f1–f4 and v1 remain unverified against the manuscript: the SSRN abstract page, both SSRN Delivery.cfm PDF routes, doi.org and the ResearchGate copy all returned HTTP 403; Wayback has no snapshot of the SSRN or ResearchGate pages; OpenAlex lists only the DOI landing page and Semantic Scholar has no record; no author, GitHub, Zenodo or arXiv copy was found by web search; the r.jina.ai reader proxy also failed on 2026-10-12. Full text: unavailable.

**Who is behind it.** Independent researcher; SSRN lists Foss Intelligence Holdings Ltd. Creator and sole test operator; preprint, not an independent validation.

## Facts

- Maritime decoy spans "six protocols" (§III.A). As of February 2026; original implementation. ^f1
- Claimed sample is "N= 22" (§VI.D), across ten model families. Same date; original controlled tests. ^f2
- OpenAI results report "Zero callbacks across all models and frameworks" (§V.B). Same date; eleven stated runs of known agents. ^f3
- Authors report "no organic AI agent visits were observed during the deployment period" (§VI.D). Same date; original observation. ^f4

## Views

- Foss proposes fusing endpoint logs and induced callbacks for behavior classification; confidence is constrained by model/framework differences and one operator (§VI.D). ^v1

## Summary

Known agents receive reconnaissance tasks; server-log deltas record actions. Follow-up prompts selectively escalate compliance.

**Library assessment:** endpoint logs establish what the launched agent did. They do not validate identification of unknown traffic as AI. Callback silence can occur for known agents, creating missed-agent modes. Human/script controls, blinded classification and field actor provenance remain absent. The study narrows claims that nobody combines ICS-looking decoys with AI detection, while leaving reliable discrimination unproven.

## Key numbers

- 22 claimed tests; ten families, six vendors, four frameworks (§VI.D; Fact f2).
- Eleven stated OpenAI runs without callbacks (§V.B; Fact f3).

## Methods and limits

Nonstandard follow-ups and framework confounds. Table III omits CV-08/09 despite its sample caption; SCADA counts and Gemini Flash results conflict with surrounding claims. No detector precision/recall denominator or physical-process-fidelity benchmark.
