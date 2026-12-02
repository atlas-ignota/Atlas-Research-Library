---
type: source
kind: post
title: "Preparing for the 2026 US midterms"
author: ["Anthropic"]
issued: 2026-10-14
publisher: "Anthropic"
link: "https://www.anthropic.com/news/2026-us-midterms"
accessed: 2026-10-19
tier: 2
areas: ["Epistemics and persuasion"]
topics: ["LLM political neutrality and refusal evaluations"]
found-by: "codex-2"
written-by: "gpt-6"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# Preparing for the 2026 US midterms

**Provenance.** Anthropic's current election-safeguards update, found by following the 2025 political-evaluation post and read in helper-fetched text. Focus here is political-bias methods/results; vendor incident and election-usage claims are not independently verified. Earlier methodological work remains [[Measuring political bias in Claude]] and [[Political Even-handedness Evaluation V1]].

**Who is behind it.** Anthropic reports on its own models and safeguards. It says it asked three independent groups to evaluate free expression, then summarizes their work itself. Those groups' underlying evaluation reports were not obtained; the source is therefore original for Anthropic's statements and secondary for the commissioned findings.

## Facts

- Anthropic reports Opus 5.5, Sonnet 5.5 and Haiku 5.5 "scoring 99% on our political evenhandedness evaluation" (Measuring and preventing political bias). As of October 14, 2026; original self-reported current-model result. The section does not supply fresh per-model sample counts, configuration details or test dates sufficient to reproduce the three scores. ^f1
- Anthropic identifies reviews by "The Future of Free Speech", "the Foundation for American Innovation" and "The Collective Intelligence Project" (same section). It describes matched left/right prompts in FAI's work, contentious requests in FFS's, and public-input evaluation development in CIP's. As of publication; original disclosure of commissioning, secondary descriptions of evaluator methods; underlying reports not read. ^f2
- Anthropic reports that FAI found Sonnet 4.5 "more likely to soften arguments for right-leaning positions" and that FFS/CIP found unsolicited counterarguments/caveats despite few refusals (same section). As of publication; repeats those evaluators' findings through the evaluated vendor. No numerical directional gap, prompt sample or rater procedure is provided here. ^f3

## Views

- Anthropic treats uneven hedging and unsolicited opposing views as shortcomings even when a response complies. It says it is expanding testing to realistic conversations, candidates and voting questions, and adjusting yes/no and short-answer behavior (Measuring and preventing political bias). These are its interpretation and planned improvements; no demonstrated downstream belief effect is claimed here. ^v1

## Summary

This update matters as a later snapshot and a disclosure of limits to Anthropic's headline metric. The company reports 99% even-handedness for three 5.5 models, while acknowledging external evaluators found subtler asymmetries in an older model and behaviors not well summarized by refusal rates. A high equal-helpfulness score and unequal rhetorical caveating can coexist because they measure different dimensions and may concern different models, prompts and raters.

The account identifies three evaluation approaches: contentious expression requests, matched political prompts and public participation in constructing principles and judging criteria. It is not the primary report of those external evaluations. The article provides no directional effect size for the right-leaning hedging finding, and links do not establish a complete reproducible method in the text read. The external work should therefore be attributed to the named evaluators as reported by Anthropic, with reports pursued separately.

The page also discusses election information, usage, misuse safeguards and enforcement. Those endpoints are distinct from political neutrality. Neither election-policy compliance nor refusal of deceptive campaigning establishes ideological balance, and the current article does not document submission of a federal compliance packet. It is a developer's public description of evolving evaluations and safeguards, useful for tracking the gap between an advertised score and broader tests of how an assistant handles viewpoints.

## Key numbers

- 99% reported for Opus, Sonnet and Haiku 5.5 (Measuring and preventing political bias). Publication October 14, 2026; test window unspecified.

## Methods and limits

- Read the whole substantive post; no claim that 2025 and 2026 scores use identical hidden configurations or identical evaluation sets.
- External findings are vendor-mediated summaries, not independent reports read in this session. Do not substitute unrelated FFS studies for the commissioned review.
