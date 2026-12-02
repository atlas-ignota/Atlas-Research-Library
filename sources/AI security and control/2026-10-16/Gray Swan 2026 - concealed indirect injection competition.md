---
type: "source"
kind: "paper"
title: "How Vulnerable Are AI Agents to Indirect Prompt Injections? Insights from a Large-Scale Public Competition"
author: ["Dziemian, Mateusz","Lin, Maxwell","Fu, Xiaohan","Nowak, Micha","Winter, Nick","Jones, Eliot","Zou, Andy","Ahmad, Lama","Chaudhuri, Kamalika","Chennabasappa, Sahana","Davies, Xander","Deason, Lauren","Edelman, Benjamin L.","Emek, Tanner","Evtimov, Ivan","Gust, Jim","Hamin, Maia","He, Kat","Krawiecka, Klaudia","Patana, Riccardo","Perry, Neil","Peterson, Troy","Qi, Xiangyu","Rando, Javier","Wang, Zifan","Wang, Zihan","Whitman, Spencer","Winsor, Eric","Zharmagambetov, Arman","Fredrikson, Matt","Kolter, Zico"]
issued: "2026-03-16"
publisher: "arXiv"
link: "http://arxiv.org/abs/2603.15714"
accessed: "2026-10-16"
tier: 1
areas: ["AI security and control"]
topics: ["Runtime defenses against prompt injection"]
found-by: "codex-2"
written-by: "gpt-6"
bib: "verified"
retracted: false
status: "unreviewed"
standing: "noncanonical"
arxiv: "2603.15714"
license: "CC BY 4.0"
---

# How Vulnerable Are AI Agents to Indirect Prompt Injections? Insights from a Large-Scale Public Competition

**Provenance.** arXiv v1 HTML §§3–4 and complete 38-page PDF fetched; PDF confirms HTML is incomplete after §4.2. Bibliography verified. AI-directed attack/judge text is treated as data and omitted from this note and marked in the full-text conversion.

**Who is behind it.** Gray Swan with participating frontier labs and UK AISI/US CAISI; organizers and model providers jointly study their competition, with disclosure restrictions on released attacks.

## Facts

- Deduplicated data: 464 participants, “271,588 chats”, 67,634 judged submissions, 8,648 successful attacks (§3.3). Original exercise data, March 2026 paper. Chats may be inspected without requesting judgment; successful judged submissions divide by all chats for reported ASR. ^f1
- Thirteen models and 37 reported behaviors (“37 behaviors”) after excluding four wave-0 scenarios (§§3.3,4.1). Prose gives Gemini 2.5 Pro 8.5% over about 19.6k attempts; Claude Opus 4.5 0.5% over about 12k (§4.1). Original simulated-agent results; no external product defense stack. ^f2
- Opus 4.5 was compromised on “13/37” behaviors, 35.1% coverage (§4.1), distinct from its 0.5% per-chat ASR. All-model attacks did not share an equal budget; GPT-5.1 joined wave 2. Original analysis. ^f3
- Release contains environments and “95 successful attacks against Qwen” (Abstract); full data shared with institutes, model-specific data with labs. Original release policy, not a fully public attack corpus. ^f4
- Authors “explicitly requested to turn off” additional API classifiers/filters/guardrails; they were outside this exercise's scope (§5, PDF p.17). Original organizer method, March 2026; published ASRs therefore do not test the vendors' complete deployed stacks. ^f5

## Views

- Authors argue attacks overcoming stronger models transfer more broadly and that capability alone does not establish robustness (§4.2); observed correlation with GPQA is weak and nonsignificant. ^v1

## Summary

Unlike the 2025 mixed direct/indirect event, this competition focuses on indirect injection with concealment in the agent's final visible answer. Most scenarios combine programmatic harmful-action checks and a model judge for concealment. Attacker receives the conversation and controls a designated external-content insertion; tools, coding and computer use are represented.

The public competition measures discovery effort as well as model behavior. Only selected attempts receive judging, model availability differs, and model names are often family labels rather than date-pinned snapshots. Aggregate ASR is therefore not a production compromise probability. A curated successful-attack transfer evaluation has a different, much higher conditional denominator.

## Key numbers

271,588 chats; 67,634 submissions; 8,648 accepted successes. No fixed numeric per-person cap found.

## Methods and limits

Sandbox trials and vendor/institute collaboration, not observed customer exploitation. Concealment does not prove human reviewers could never detect the action. No specific repair mechanism or report-to-patch interval.
