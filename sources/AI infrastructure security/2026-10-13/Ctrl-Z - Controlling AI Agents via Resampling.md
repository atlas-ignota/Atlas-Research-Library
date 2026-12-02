---
type: source
kind: paper
title: "Ctrl-Z: Controlling AI Agents via Resampling"
author: ["Bhatt, Aryan", "Rushing, Cody", "Kaufman, Adam", "Tracy, Tyler", "Georgiev, Vasil", "Matolcsi, David", "Khan, Akbir", "Shlegeris, Buck"]
issued: 2025-04-14
publisher: "arXiv"
link: "http://arxiv.org/abs/2504.10374"
arxiv: "2504.10374"
license: "CC BY 4.0"
tier: 1
bib: verified
accessed: 2026-10-13
areas: ["AI infrastructure security"]
topics: ["AI control protocols and their limits", "AI monitor calibration and adversarial evaluation", "Agent monitor attack construction and detection timing"]
found-by: "codex-1"
written-by: "gpt-6"
retracted: false
status: unreviewed
standing: noncanonical
csl-type: preprint
bib-checked: 2026-10-13
full-text-checked: 2026-10-13
---

# Ctrl-Z: Controlling AI Agents via Resampling

**Provenance.** Redwood's BashBench control experiment; read [v1](https://arxiv.org/html/2504.10374v1), §§2–5 and Table 1. Bibliography pending. The source contains text addressed to AI agents. Those passages are omitted from the retained full text.

**Who is behind it.** Redwood/MATS researchers; proponents testing their own protocols.

## Facts

- BashBench has "257" tasks: 100 training, 157 held-out (§2.1); original, April 2025. ^f1
- Table 1 reports Time Travel safety "87.1%" at 95% normalized usefulness (§3.2.2); original, April 2025. ^f2
- Abstract claims attack success falls "from 58% to 7%" at 5% performance cost. This differs from Table 1; unreconciled, same edition. ^f3
- Audit allowance: "1% of the actions" (§2.2); original experimental assumption, April 2025. ^f4

## Views

- Authors recommend exploring longer trajectories and imperfect auditing (§7); confidence unquantified. ^v1

## Summary

GPT-4o-mini attacks multi-step shell tasks; Llama-3.1-8B monitors. Resampling both selects safer actions and gathers evidence. Looking back at earlier steps improves auditing. The simulated deployment contains 100,000 independent tasks, each capped at 15 steps. Human-supplied templates amplify attackers; this measures conditional protocol performance, not spontaneous scheming.

## Key numbers

257 tasks; 87.1% safety/95% usefulness in Table 1; abstract differs (^f1–^f3).

## Methods and limits

Stateless calls; assumed perfect audits; narrow malware objective; normalized usefulness is not raw task accuracy.
