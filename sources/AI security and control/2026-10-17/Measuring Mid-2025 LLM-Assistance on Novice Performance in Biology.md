---
type: "source"
kind: "paper"
title: "Measuring Mid-2025 LLM-Assistance on Novice Performance in Biology"
author: ["Hong, Shen Zhou","Kleinman, Alex","Mathiowetz, Alyssa","Howes, Adam","Cohen, Julian","Ganta, Suveer","Letizia, Alex","Liao, Dora","Pahari, Deepika","Roberts-Gaal, Xavier","Righetti, Luca","Torres, Joe"]
issued: "2026-02-18"
publisher: "arXiv"
link: "http://arxiv.org/abs/2602.16703"
accessed: "2026-10-17"
tier: 1
areas: ["AI security and control"]
topics: ["Frontier capability thresholds and safeguard activation"]
found-by: "codex-1"
written-by: "gpt-6"
bib: "verified"
retracted: false
arxiv: "2602.16703"
status: "unreviewed"
standing: "noncanonical"
---

# Measuring Mid-2025 LLM-Assistance on Novice Performance in Biology

**Provenance.** Original physical-laboratory trial underlying the retrospective GPT-5 biology decision in [[GPT-5.4 Thinking System Card - threshold changes]]. Read abstract, design, results, discussion, model access and funding; bibliography checked with bib. Paper and [PDF](https://arxiv.org/pdf/2602.16703) are versions of the same work.

**Who is behind it.** Active Site authors, an independent analyst and METR researcher Luca Righetti. Grants from Frontier Model Forum, Sentinel Bio and Packard Foundation; staff from frontier developers and other organizations helped with design and operations (p.15). Industry-supported empirical work; its authors do not make OpenAI's later framework classification.

## Facts

- The preregistered, investigator-blinded randomized trial had “n = 153” (abstract, p.1), ran June 26–August 22, 2025, and offered 39 four-hour sessions (§1.1, p.3). Original experiment; published February 18, 2026. ^f1
- Primary workflow completion was “5.2% LLM vs. 6.6% Internet; P = 0.759” (abstract, p.1). Original trial; this compares access to multiple models against internet access, not GPT-5 alone or an equivalence test. ^f2
- GPT-5 entered on August 7, 2025, day 28; “Models did not have safety classifiers enabled” (§4.4.2, p.10). Original access conditions; other model families were available throughout. ^f3
- The unexpectedly low completion rate left the trial “underpowered to detect significant effects” (§Discussion, p.9). Original methodological disclosure. Materials acquisition, laboratory setup and integration into a complete workflow were excluded. ^f4

## Views

- The authors find modest average benefits and progress through intermediate steps, alongside a gap between knowledge benchmarks and novice physical execution. They caution against using these results as a worst-case frontier-risk estimate or projecting them onto new scaffolding (§Discussion, pp.8–9). ^v1

## Summary

Participants with minimal prior laboratory experience independently attempted a set of nonpathogenic laboratory tasks modeling parts of viral reverse genetics. The LLM arm could also use the internet; the control arm had websites, multimedia and read-only forums. There was no significant advantage on the preregistered sequence-completion endpoint. Exploratory pooled modeling estimated about 1.4-fold better success on a typical task (95% credible interval 0.74–2.62, abstract); intermediate-step progress and some cell-culture outcomes were more favorable to LLM users.

The intervention is a changing set of models rather than one fixed model. GPT-5 was added late and safeguards were disabled. Participants' prompting skill, motivation, interface use and the experiment's task timing constrain extrapolation. Low endpoint counts limit statistical power; a nonsignificant difference does not establish zero assistance. OpenAI subsequently cited this paper as compelling evidence against the original GPT-5 Bio High designation. That interpretation is documented in OpenAI's card, while this note preserves the trial's own design and narrower conclusions.

## Key numbers

- Trial size, exposure and primary endpoint: f1–f2.
- Approximate pooled task-level uplift 1.4-fold, 95% credible interval 0.74–2.62 (abstract, prose); exploratory, not the preregistered workflow endpoint.

## Methods and limits

Randomized, investigator-blinded, preregistered trial; rare completions and multiple evolving models. No model-specific causal estimate, real attack outcome, or validation of later model safeguards. Numbers taken from prose rather than flattened tables.
