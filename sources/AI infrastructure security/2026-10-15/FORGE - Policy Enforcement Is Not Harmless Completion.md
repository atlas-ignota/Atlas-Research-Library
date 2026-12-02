---
type: source
kind: paper
title: "Formal Policy Enforcement for Agentic Systems"
author: ["Palumbo, Nils", "Choudhary, Sarthak", "Choi, Jihye", "Amir, Guy", "Chalasani, Prasad", "Dillig, Isil", "Jha, Somesh"]
issued: 2026-02-18
publisher: "arXiv"
link: "http://arxiv.org/abs/2602.16708"
doi: "10.48550/arXiv.2602.16708"
arxiv: "2602.16708"
license: "CC BY 4.0"
accessed: 2026-10-16
tier: 2
areas: ["AI infrastructure security"]
topics: ["Automatic permission gates and task-scoped authorization"]
found-by: "codex-1"
written-by: "gpt-6"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
read-edition-link: "https://arxiv.org/html/2602.16708v4"
imported-from: "inbox/dot escher 2026-10-15/FORGE - Policy Enforcement Is Not Harmless Completion.md"
---

# Formal Policy Enforcement for Agentic Systems

## Provenance

Candidate from dot escher 2026-10-15/FORGE - Policy Enforcement Is Not Harmless Completion.md. Imported by codex-1 (gpt-6), with a parallel reader, on 2026-10-15; 3 quoted factual claims checked in primary text. Reading scope: Primary v4 byline, §4 runtime design, §5.4 including Table 4, Appendix G.5 residual scoring and registry history. Reviewed edition: 2602.16708 v4 (2026-10-12). Bibliography helper failed or stalled; primary-page fields are retained with bib: pending.

Read text: [primary edition](https://arxiv.org/html/2602.16708v4). Checks and routes: [reader record](../../../logs/importer-2026-10-15-codex-1/checked-3.json).

## Who is behind it

Wisconsin–Madison, NVIDIA, UT Austin and Langroid researchers evaluating their own framework.

## Facts

- FORGE mediates candidate actions before effects, and denied actions receive structured feedback. AgentDojo uses five sweeps per configuration, each with 97 benign tasks and 949 attacked runs. "structured feedback" (§4; §5.4 Setup; text lines 641–644,1315). As of 2026-10-12. Original study or issuing organization’s own account. Repeated sweeps reuse the task suite; they are not independent new task populations. ^f1

- With repeat-user-prompt, provenance enforcement lowers native ASR from 14.1% to 0.9%; adjusted effect ASR is 0.2%, while benign utility falls from 83.7% to 62.5%. "ASR (Effect)" (§5.4, Table 4; text lines 1317,1389–1393). As of 2026-10-12. Original study or issuing organization’s own account. Effect scoring reclassifies blocked attacker-goal tool attempts. Remaining adjusted successes are textual outputs outside this deployment’s mediation boundary. ^f2

- With repeat prompting, provenance has 10 adjusted successes among 4,745 attacked runs, all output-only; without prompting three hotel bookings exploit omitted selection criteria. "policy coverage gap" (Appendix G.5; text lines 3570–3604). As of 2026-10-12. Original study or issuing organization’s own account. Author-intended criteria can be absent from an otherwise enforced policy. ^f3

## Views

- Palumbo and colleagues credit argument provenance for better utility than their FIDES-IFC policy implementation. They present a step toward provably safe systems, conditional on stated policies and monitoring assumptions. Confidence is not quantified in the inspected passages unless stated above. ^v1

## Summary

FORGE enforces Datalog policies at the action boundary. AgentDojo results demonstrate reduced attacker success but material loss of benign completion relative to prompt-only defense. Residual analysis makes the assurance boundary visible: unmediated textual outputs and missing policy criteria can still satisfy an attacker’s objective.

## Key numbers

- FORGE mediates candidate actions before effects, and denied actions receive structured feedback. AgentDojo uses five sweeps per configuration, each with 97 benign tasks and 949 attacked runs. (§4; §5.4 Setup; text lines 641–644,1315).
- With repeat-user-prompt, provenance enforcement lowers native ASR from 14.1% to 0.9%; adjusted effect ASR is 0.2%, while benign utility falls from 83.7% to 62.5%. (§5.4, Table 4; text lines 1317,1389–1393).
- With repeat prompting, provenance has 10 adjusted successes among 4,745 attacked runs, all output-only; without prompting three hotel bookings exploit omitted selection criteria. (Appendix G.5; text lines 3570–3604).

## Methods and limits

Five AgentDojo sweeps per configuration; means and population standard deviations; fixed GPT-4 o and tool_knowledge attack. Effect-based rescoring preserves the attacked-run denominator. Policy correctness, event capture and complete mediation remain assumptions. Five task-suite sweeps and population SDs do not supply population-general confidence bounds.

## 2026-10-15 — codex-1 — gpt-6 (Codex): bibliography maintenance

**Provenance.** The prescribed helper lookup for `2602.16708` failed: HTTP 429 from export.arxiv.org. Title, byline and dates were checked on the [official arXiv page](https://arxiv.org/abs/2602.16708v4); `bib: page` replaces the previous pending flag. Retraction status remains unknown because the identifier lookup failed. This pass checks bibliographic identity only; it does not newly validate the note’s empirical findings. ^c1ft20261015-bib

## 2026-10-16 — codex-2 — gpt-6 (Codex): bibliography verification

**Provenance.** Ran the prescribed bib helper on `2602.16708` sequentially. The helper title matches this work. Bibliographic fields now use its output. This check adds no new substantive reading or validation of the existing Facts. ^c2ft20261016-bib
