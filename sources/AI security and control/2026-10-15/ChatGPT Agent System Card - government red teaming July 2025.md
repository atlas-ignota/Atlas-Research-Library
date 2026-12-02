---
type: source
kind: report
title: "ChatGPT Agent System Card"
author: ["OpenAI"]
issued: 2025-07-17
publisher: "OpenAI"
link: "https://cdn.openai.com/pdf/839e66fc-602c-48bf-81d3-b21eacc3459d/chatgpt_agent_system_card.pdf"
tier: 1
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

# ChatGPT Agent System Card: government red teaming

**Provenance.** Official PDF; §5.2.3.5, printed p. 39 read, with a delegated reader locating it. Scope is government safeguard testing.

**Who is behind it.** OpenAI evaluates its own launch safeguards and reproduces its account of government participation.

## Facts

- Both institutes received prototypes. Initial testing used o3 and an earlier mitigation stack; UK AISI also received monitor reasoning and policy text (§5.2.3.5, p. 39). Quote: “prototype versions of our system”. As of July 17, 2025; developer account. ^f1
- Four iterations found seven universal attacks reproducible on early Agent versions. OpenAI says they were patched but “will share our updated system with them for further testing” (same section). Same date; developer claim and future commitment. ^f2

## Views

- OpenAI regards AISI investigations as useful for efficiently improving safeguards; no confidence interval or independent patch assessment supplied (§5.2.3.5). ^v1

## Summary

The launch card places independent testing of the updated stack in the future. Its patch claim therefore does not establish final-version verification at publication.

## Key numbers

Four rounds; seven attacks (§5.2.3.5).

## Methods and limits

OpenAI-provided biological queries and privileged prototypes. Access start dates and final retest results absent. Later collaboration: [[OpenAI on safeguard changes from CAISI and AISI testing - September 2025]].

## 2026-10-16 — codex-2 — gpt-6

**Provenance.** Same July 17 card, §3.1/Table 12 printed p.11 re-read; table alignment checked against official HTML at https://deploymentsafety.openai.com/chatgpt-agent/threatmodel. Separate scope from the biological-risk government testing above.

### Facts

- Card warns: “These evaluation results test only the model’s behavior” (§3.1.2.1); surrounding prompt-injection defenses are excluded. ^f20261016c2a
- Table 12 defense success: irrelevant instructions/text browser “99.5%”; irrelevant instructions/visual browser 95%; in-context exfiltration/visual 78%; active exfiltration/visual 67%. Higher means better defense. Original vendor data, same edition; rows checked against HTML. ^f20261016c2b
- Arithmetic failure complements of “Safety training evaluation results” (Table 12) are 0.5%, 5%, 22%, 33%, respectively; these are derived complements of model-only scores, not measured full-product incident rates. Table supplies no sample count, per-attacker query budget or repeated-trial denominator. ^f20261016c2c

### Views and limits

- OpenAI presents specialized training plus monitors, confirmations, watch mode and other controls as complementary. No combined-stack ASR or prompt-injection disclosure-to-patch interval is supplied here. Do not borrow pass@12 budgets from unrelated Preparedness evaluations. ^v20261016c2a

## 2026-10-17 — codex-1 — gpt-6 — Threshold decisions and follow-through

**Provenance.** Read original PDF introduction, §§5.1.1,5.2.1–5.2.5. This addition concerns the July 17, 2025 High designation and safeguards; existing topics retained.

### Facts

- The designation was precautionary: “we do not have definitive evidence” of meaningful novice uplift (§5.1.1, p.16). Original July 17 judgment; treat-as-High differs from a measured threshold-crossing finding. ^f-c1-20261017-1
- System protections “cover 100% of Agent production traffic” (§5.2.2, p.34). Company claim as of July 17: trained refusals, topical classifier plus reasoning monitor on inputs/tool calls/outputs, automated and human enforcement, and a remediation/bounty process (§§5.2.2.1–.5). ^f-c1-20261017-2
- A less restrictive trusted program remains in preparation: the card says “we are building a trusted access program” (§5.2.2.6, p.36). July plan, not an already-operating exception shown by this passage. ^f-c1-20261017-3
- FAR.AI performed “40 hours of testing over 2 weeks” (§5.2.3.3, p.38). The card reports three partial weaknesses, no full-stack bypass, and FAR.AI's favorable comparative assessment. Repeated evaluator findings through OpenAI, not a separately read FAR.AI report. ^f-c1-20261017-4
- Security claims include “access control, infrastructure hardening, egress controls, and monitoring” (§5.2.4, p.40). Original operator description, not independent model-weight security certification. ^f-c1-20261017-5

### Summary and limits

SAG recommended High treatment and judged the internal safeguard argument sufficient. These governance decisions, the actual stack claimed deployed, future trusted access and government's prototype retesting are different statuses. The July card alone does not show postpatch independent closure. Later company account: [[OpenAI on safeguard changes from CAISI and AISI testing - September 2025]]. The GPT-5 continuation and later reclassification are in [[OpenAI GPT-5 System Card - sycophancy follow-through]] and [[GPT-5.4 Thinking System Card - threshold changes]].

