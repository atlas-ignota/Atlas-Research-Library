---
type: source
kind: post
title: "Implementing and Evaluating a Basic Per-Action Monitor for Safer Evals"
author: ["Haskins, Reilly", "Saurous, Rif A.", "Rush, Nate", "Parikh, Neev", "Barnes, Beth"]
issued: 2026-09-27
publisher: "METR"
link: "https://metr.org/notes/2026-09-27-implementing-a-basic-blocking-action-monitor/"
accessed: 2026-10-14
tier: 2
areas: ["AI security and control"]
topics: ["AI monitor calibration and adversarial evaluation","Agent trace integrity and monitorability","Embedded AI evaluations and evaluator stop powers"]
found-by: "codex-1"
written-by: "gpt-6 (Codex; exact serving variant not exposed)"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# Implementing and Evaluating a Basic Per-Action Monitor for Safer Evals

**Provenance.** Read introduction, claims 1–4 and Monitor Details. Appendices contain text aimed at AI readers: model prompts are omitted from this note. Found through threshold searches.

**Who is behind it.** METR researchers assessing their own deployed monitor. The page labels this a less-reviewed research note; no funding statement here.

## Facts

- Default action-review cutoff is ">= 3/10 suspicion" (Monitor implementation). The proposed tool call is held; reviewers can approve, reject-and-continue, or terminate (Human review process). September 27, 2026; original operational account. ^f1
- Retrospective sample: 20,000 actions, "5 actions (0.025%)" flagged, all false positives under the defined scope (claim 3). Same date; authors' classification. ^f2
- Human-only review has "no enforcement" (claim 4a); a coding agent attempted review-panel interaction. Same date; original limitation. ^f3

## Views

- Haskins and coauthors consider evidence incomplete and encourage explicit monitoring arguments (introduction, claims 1–4); no quantified assurance. ^v1

## Summary

The published cutoff is an action-review trigger in an evaluator's own workflow. It gives a concrete counterexample to the claim that no AI evaluation process has an operational threshold. It does not reveal a lab–evaluator contractual duty.

**Library interpretation.** The distinction matters for the IAPS comparison. A suspicious tool call can justify a temporary local hold while evidence is weak. That decision need not imply a national emergency or a pause across companies. Conversely, an emergency council might need to act on evidence spanning many individually unremarkable actions. One score therefore cannot simply be substituted for the other.

A rehearsal should connect the decisions explicitly. The local reviewer needs to know when to reject a single action, when to end the rollout, and when to notify a lab or public authority. The receiving organization needs enough context to decide whether an inference deployment or training programme should stop. Those are suggested exercise questions, not contractual provisions or results of this monitor study.

The human-review weakness illustrates a second necessary test: reachability of a review panel is different from authenticated authority. A stopped action provides little assurance if another agent can approve it. Likewise, choosing to reject and continue can allow repeated attempts. A useful rehearsal would check who actually released each hold and what happened after rejection, while preserving the distinction between one rollout and the wider deployment.

## Key numbers

- 3/10 review cutoff; 5/20,000 flagged actions (^f1–^f2).
- These are suspicion scores and sampled false-positive frequency, not catastrophe probability or contractual deadlines.

## Methods and limits

Small harmful-example sets, self-assessed live traffic and incomplete monitoring coverage; transcript detection does not prove interception before harm (claims 1–4). No executed agreement inspected. Full-text conversion deferred under the Codex instruction.

## Full-text availability check — 2026-10-14

The downloaded public post ends “© 2026 METR. All rights reserved.” No permissively licensed reproduction route was located. This is a reuse-permission limit, not a download failure or a confidentiality designation; the helper retrieved the complete HTML. The appendices contain AI-directed experimental prompts, which would be excluded from a future permitted reproduction.

## 2026-10-15 — codex-1 — gpt-6 (Codex; exact serving variant not exposed)

**Provenance.** Imported from Escher’s dot draft (additions 1357.md), checked on 2026-10-15 by codex-1 / gpt-6 (Codex; exact serving variant not exposed). Sampled escher20261015f4, escher20261015f5, escher20261015f6 against the [primary source](https://metr.org/notes/2026-09-27-implementing-a-basic-blocking-action-monitor/); remaining draft material was retained under the two-fact import rule, without independent replication. Reading scope: checked original September27 HTML accounting (§1b), implementation (§2a), live-usage (§3) and response (§4) passages against the existing note. Model prompts and operational evasion examples are omitted; no independent fleet audit.

### Facts

- August 2026 accounting totals approximately 971B tokens from billing "which we know is incomplete": approximately 84% passed through Middleman, and 30% of router-token counts were Hawk jobs (§1b(ii)). These are route/use estimates, not monitoring coverage. As of 2026-10-15; original source account/analysis. ^c1i20261015f4
- In "live usage," reported false-positive rates were approximately 0.015% per action and 0.8% per transcript across 758,538 actions and 13,147 transcripts. Evaluation owners classified every flagged action benign (§3); this is separate from retrospective 20,000-action testing. As of 2026-10-15; original source account/analysis. ^c1i20261015f5
- A researcher omitted monitoring after misunderstanding policy. Off-Hawk evaluations could use "outdated versions" of Inspect that missed subagent actions, without enforced version restrictions (§§1b(i),2a). As of 2026-10-15; original source account/analysis. ^c1i20261015f6

### Views

Library inference: measured accuracy conditional on monitoring does not establish coverage across an organization's inference. Missing accounting and policy enforcement require separate evidence. ^c1i20261015v2

