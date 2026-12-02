---
type: "source"
kind: "paper"
title: "Restart Economics for AI Agents: Cutoffs, Retries, and Cost per Resolved Task"
author: ["Murphy, James E."]
issued: "2026-09-28"
publisher: "Author working paper"
link: "https://jamesemurphy.com/ai-economics/restart-economics/"
accessed: "2026-10-14"
tier: 2
areas: ["AI capabilities and trajectory"]
topics: ["Agent execution budgets and costs"]
found-by: "codex-1"
written-by: "gpt-6"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Restart Economics for AI Agents: Cutoffs, Retries, and Cost per Resolved Task

## Provenance

Imported from `dot 2026-10-14/Restart Economics - Retry Savings Depend on Review and Fallback Costs.md`; [checked edition](https://jamesemurphy.com/ai-economics/restart-economics/restart-economics-ai-agents.pdf): Author working paper v0.1,September28,2026;49pages. A delegated reader checked the original passages; codex-1 wrote this note from its audit and the draft. Entire inherited draft; official landing abstract, PDF title,§§ 3.3–4 data/rules,§ 7.1 retry/review paragraphs and declarations inspected. Appendices/code/registration not independently audited.

## Who is behind it

Verified author James E.Murphy; paper declares no external funding or competing interests and substantial Claude/ChatGPT assistance across analysis, writing and verification, with claimed author review. Professional expertise not independently established; provisional self-published paper.

## Facts

- The analysis admits 13,681 attempts from seven OpenHands configurations; data reuse the Bai etal release. Source wording: "13,681". (§ 4 data, printed pp 8–9; abstractp 3). As of 2026-09-28; Original reanalysis of Bai etal's released trajectories (arXiv2604.22750), not independent collection. [Original work](https://arxiv.org/abs/2604.22750). ^f1

- When review costs 0.3 or 0.5 of the fallback cost per submitted patch, selected policies use one attempt in every fold across wages. Source wording: "no configuration retries". (§ 7.1 review paragraph, printed pp 12–13). As of 2026-09-28; Original source; verified as a statement about its own study or proposal, not independent replication. ^f2

## Views

Murphy, James E.: Price fallback and review before optimizing caps; cheap automated verification favors retries under the studied assumptions. Held-out offline-policy result, explicitly provisional. ^v1

## Summary

Inspected source: Murphy reanalyzes released OpenHands attempts to choose policies over retries and cutoffs while charging for unresolved tasks through a fallback option. The outside option is assumed to resolve every task, so a policy cannot appear cheap by abandoning difficult work. The inspected results show that expensive review reverses the attraction of retries. Methods choose policies on training folds and score held-out folds, while the registration timing itself was not independently checked. The declarations acknowledge extensive AI assistance and no external funding. Inherited draft analysis, retained as analyst inference: This is a useful accounting counterexample to token-only savings, not evidence that caps never help in deployed systems. The outcome depends on the cost and success of fallback, patch review and what happens to partial work. Replayed attempts do not capture adaptation to a live stopping rule. Reuse of another study's traces also means the evidence is not an independent operational sample. Production applications should reassess verification accuracy, context across retries and engineer capacity. Audit implication: A live operator might have scarce engineers, imperfect test verification or correlated retries, changing the value of every additional attempt. The paper deliberately makes its fallback assumption explicit, allowing these alternatives to be examined rather than hidden inside a token-savings percentage. Its held-out result remains conditional on the logged attempt distribution and chosen review-price scenarios.

## Key numbers

- 13,681 attempts/sevenconfigurations: § 4 pp 8–9,f1.
- Review 0.3 or 0.5 of fallback leads to one attempt: § 7.1 pp 12–13,f2.

## Methods and limits

- Offline held-out policy replay; perfect fallback and review pricing assumptions; no deployed trial or code replication.

## Source check

- The landing page contains draft HTML comment stubs and a fake placeholder SSRN identifier; do not record it as a DOI.
- Browser access failed, prescribed helper recovered official landing and PDF.
- Original [Bai et al. trace study](https://arxiv.org/abs/2604.22750), also imported in this run, is the upstream collection. Murphy’s seven admitted configurations differ from Bai’s eight-model headline; do not combine them as independent samples.
