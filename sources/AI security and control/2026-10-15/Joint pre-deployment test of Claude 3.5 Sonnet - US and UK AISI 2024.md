---
type: source
kind: report
title: "US AISI and UK AISI Joint Pre-Deployment Test: Anthropic’s Claude 3.5 Sonnet (October 2024 Release)"
author: ["US AI Safety Institute", "UK AI Safety Institute"]
issued: 2024-11-19
publisher: "NIST and Department for Science, Innovation and Technology"
link: "https://www.nist.gov/system/files/documents/2024/11/19/Upgraded%20Sonnet-Publication-US.pdf"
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

# Joint pre-deployment test of Claude 3.5 Sonnet

**Provenance.** Original joint government technical report, found through NIST's evaluation publications. Read introduction, disclaimer, methodology and relevant safeguard passages, with a delegated reader checking the same sections. Other edition: [UK-hosted PDF](https://cdn.prod.website-files.com/663bd486c5e4c81588db7a1d/673b689ec926d8d32e889a8e_UK-US-Testing-Report-Nov-19.pdf). Full text: Joint pre-deployment test of Claude 3.5 Sonnet - US and UK AISI 2024 - Full text.

**Who is behind it.** US AISI within NIST and UK AISI within DSIT; government evaluators collaborating with the developer. The report separates their experiments and disclaims certification or endorsement. It is their own account of testing, without the access agreement or a release decision audit.

## Facts

- Target: “claude-3-5-sonnet-20241022” (§2.2, printed p. 2); the introduction identifies the October 22, 2024 release. Original evaluation, as of November 19, 2024. The old June Sonnet, o1-preview and GPT-4o are comparison models, not additional pre-deployment tests in this exercise. ^f1
- The institutes used a “limited period of access” before release (§2.1, pp. 1–2) and shared initial findings with Anthropic before launch (§1, p. 1). Neither passage specifies access dates or a day count. Same date; original procedural account. ^f2
- Agents used a “tool use or function calling API” (§2.3, p. 3), with institute-built prompts, tools and containers. These passages do not establish weights access. Same date; original methods. ^f3
- Domains: “biological capabilities, cyber capabilities, software and AI development capabilities, and safeguard effectiveness” (§1, p. 1). The report distinguishes a tested pre-deployment version from possible updated versions (§1.1). Same date; original scope. ^f4
- Method iteration included “adjusted prompts and environments” (§2.1, p. 1). These are evaluator changes, not evidence of a developer model or safeguard fix. Same date; original methods, with the distinction drawn by this reader. ^f5

## Views

- The institutes say longer testing and greater resources would support more robust conclusions (§2.1, p. 2). They explicitly decline to characterize a system as safe or appropriate for release (§1.1). No quantified confidence is given. ^v1

## Summary

This is an unusually detailed public record of a named, jointly evaluated release. Both institutes ran their own tests and exchanged methodological insights. They provided findings to Anthropic before launch and published methods afterward.

It is much less informative about the evaluation's operational leverage. The report gives no access start date, duration, advance notice requirement, change-control obligation or developer response ledger. API-based agent evaluation establishes meaningful interaction with the model, but does not establish access to its weights or a comprehensive inspection of its production stack.

The disclaimer matters for remediation: the institutes evaluated a pre-deployment version and warn that updated versions could differ. Their iterative testing process repairs prompts, environments and task bugs to improve capability elicitation. Those repairs must not be counted as changes Anthropic made to the model. No concrete developer-attributed fix or final-version fix verification was established in the sections read.

## Key numbers

- Four evaluation domains (§1); release October 22, 2024 (§1).
- Access duration: not quantified (§2.1). Publication is not an access date.

## Methods and limits

ReAct-style agents, software tools and benchmark/domain-specific testing. Selected procedural and safeguards sections read; this note does not summarize every capability result. §2.2 says October 10 in one sentence, contradicting the introduction and model ID. The [dated Anthropic launch](https://www.anthropic.com/news/3-5-models-and-computer-use) confirms October 22. The contradictory date cannot support an inference of twelve days' access.
