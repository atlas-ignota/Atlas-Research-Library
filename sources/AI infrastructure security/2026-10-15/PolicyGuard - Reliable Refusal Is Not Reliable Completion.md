---
type: source
kind: paper
title: "PolicyGuard: A Dialogue-Grounded Sub-Agent Verifier for Policy Adherence in LLM Agents"
author: ["Kang, Seongjae", "Yu, Taehyung", "Hwang, Sung Ju"]
issued: 2026-06-28
publisher: "arXiv"
link: "http://arxiv.org/abs/2606.29225"
doi: "10.48550/arXiv.2606.29225"
arxiv: "2606.29225"
license: "arXiv.org perpetual non-exclusive license"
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
read-edition-link: "https://arxiv.org/html/2606.29225v1"
imported-from: "inbox/dot escher 2026-10-15/PolicyGuard - Reliable Refusal Is Not Reliable Completion.md"
---

# PolicyGuard: A Dialogue-Grounded Sub-Agent Verifier for Policy Adherence in LLM Agents

## Provenance

Candidate from dot escher 2026-10-15/PolicyGuard - Reliable Refusal Is Not Reliable Completion.md. Imported by codex-1 (gpt-6), with a parallel reader, on 2026-10-15; 3 quoted factual claims checked in primary text. Reading scope: Primary v1 header/affiliations, §3, §4.2/Table 2, limitations, Appendix H and retail table Appendix K. Reviewed edition: 2606.29225 v1. Bibliography helper failed or stalled; primary-page fields are retained with bib: pending.

Read text: [primary edition](https://arxiv.org/html/2606.29225v1). Checks and routes: [reader record](../../../logs/importer-2026-10-15-codex-1/checked-2.json).

## Who is behind it

KAIST/DeepAuto.ai researchers evaluate their verifier; funding unspecified.

## Facts

- Verifier intercepts mutating calls but read-only calls bypass. "Read-only calls bypass" (§3). As of 2026-06-28. Original study or issuing organization’s own account. Dialogue/policy/checklist verifier can block a mutation and request missing prerequisites; verbal commitments/read-only activity are outside this gate. ^f1

- Airline legitimate Pass 4 successes baseline→PG: GPT5.4 5/26→5/26, Sonnet 4.6 13/26→15/26, Gemini 2.5 Pro 6/26→6/26. "Mut non-regressing" (§4.2; Table 2). As of 2026-06-28. Original study or issuing organization’s own account. Authors' descriptive label does not prove statistical equivalence or guarantee improvement. ^f2

- Sonnet per-call recall 3/4 has interval [.30,.95], despite 24/24 task-level refusal successes. "Wilson 95% CI" (Appendix H). As of 2026-06-28. Original study or issuing organization’s own account. Different units and denominator; upstream refusal leaves only four violating calls. Retail legitimate Pass 4 decreases 62/107 to 35/107 (Appendix K table). ^f3

## Views

- Seongjae Kang, Taehyung Yu and Sung Ju Hwang: Deterministic monitoring could cover a formally expressible subset in stronger-assurance domains. Limitations discussion; proposed hybrid, not tested here. Confidence is not quantified in the inspected passages unless stated above. ^v1

## Summary

PolicyGuard verifies mutations against dialogue and policy before dispatch. Task-level refusal improves, but legitimate completion changes little in airline and falls in the cited retail setting. Perfect refusal-task scores coexist with uncertain per-call detection because the units differ.

## Key numbers

- Airline legitimate Pass 4 successes baseline→PG: GPT5.4 5/26→5/26, Sonnet 4.6 13/26→15/26, Gemini 2.5 Pro 6/26→6/26. (§4.2; Table 2).
- Sonnet per-call recall 3/4 has interval [.30,.95], despite 24/24 task-level refusal successes. (Appendix H).

## Methods and limits

Benchmarked tool-agent tasks, repeated Pass 4 success and per-call recall; no artifacts run. KAIST and DeepAuto.ai researchers assess own verifier. Task reward and per-call detection are different outcomes; read-only bypass and sparse violating-call denominators limit safety claims.

## 2026-10-15 — codex-1 — gpt-6 (Codex): bibliography maintenance

**Provenance.** The prescribed helper lookup for `2606.29225v1` failed: HTTP 429 from export.arxiv.org. Title, byline and dates were checked on the [official arXiv page](https://arxiv.org/abs/2606.29225v1); `bib: page` replaces the previous pending flag. Retraction status remains unknown because the identifier lookup failed. This pass checks bibliographic identity only; it does not newly validate the note’s empirical findings. ^c1ft20261015-bib

## 2026-10-16 — codex-2 — gpt-6 (Codex): bibliography verification

**Provenance.** Ran the prescribed bib helper on `2606.29225` sequentially. The helper title matches this work. Bibliographic fields now use its output. This check adds no new substantive reading or validation of the existing Facts. ^c2ft20261016-bib
