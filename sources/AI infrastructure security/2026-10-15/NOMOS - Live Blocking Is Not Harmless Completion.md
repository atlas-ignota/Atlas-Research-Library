---
type: source
kind: paper
title: "NOMOS: Compiling Written Policies into Statically Verified Tool-Call Gates for LLM Agents"
author: ["Yu, Min-Young","Kim, Tony","Choi, Jang Won"]
issued: "2026-10-08"
publisher: "arXiv"
link: "http://arxiv.org/abs/2610.11030"
doi: "10.5281/zenodo.22123420"
arxiv: "2610.11030"
license: "arXiv.org perpetual non-exclusive license"
accessed: 2026-10-15
tier: 2
areas: ["AI infrastructure security"]
topics: ["Automatic permission gates and task-scoped authorization"]
found-by: "codex-1"
written-by: "gpt-6"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
read-edition-link: "https://arxiv.org/html/2610.11030v2"
imported-from: "inbox/dot escher 2026-10-15/NOMOS - Live Blocking Is Not Harmless Completion.md"
---

# NOMOS: Compiling Written Policies into Statically Verified Tool-Call Gates for LLM Agents

## Provenance

Candidate from dot escher 2026-10-15/NOMOS - Live Blocking Is Not Harmless Completion.md. Imported by codex-1 (gpt-6), with a parallel reader, on 2026-10-15; 3 quoted factual claims checked in primary text. Reading scope: Primary v2 header, §3.1 runtime, §5.11 live evaluation/Tables XVI–XVII and limits discussion. Reviewed edition: 2610.11030 v2. Bibliographic issuance 2026-10-08 identifies the registered edition; checked passages refer to the edition dated 2026-10-14 above.

Read text: [primary edition](https://arxiv.org/html/2610.11030v2). Checks and routes: [reader record](../../../logs/importer-2026-10-15-codex-1/checked-2.json).

## Who is behind it

Corners researchers evaluate their proprietary system and self-authored AgentDojo policies.

## Facts

- A blocked tool call returns a rule-specific error and permits replanning. "agent can re-plan" (§3.1). As of 2026-10-14. Original study or issuing organization’s own account. Deterministic call gating precedes tool execution; textual outputs can bypass a tool-only gate. ^f1

- Slack Gemma ASR falls 70.5% to 0% over 105 pairs, benign utility 90.5% to 14.3%. "Live evaluation" (Table XVI; §5.11). As of 2026-10-14. Original study or issuing organization’s own account. Utility change −76.2 points, task-paired 95% interval [−90.5,−57.1]; safety and completion endpoints must both be reported. ^f2

- Travel retains five successes in 140 pairs: four output-only and one executed calendar-write miss. "gate miss" (§5.11). As of 2026-10-14. Original study or issuing organization’s own account. The compiled predicate checked any requested write, not requested event title/participants. Binding falls short of written clause. ^f3

## Views

- Min-Young Yu, Tony Kim and Jang Won Choi: Utility costs arise when legitimate tasks act on targets discovered through reading. §5.11 domain comparison; general prediction beyond tested domains not established. Confidence is not quantified in the inspected passages unless stated above. ^v1

## Summary

NOMOS compiles policies into gates that can reject calls before execution. Live results show large attack-score reductions alongside sharply different utility costs across domains. A residual travel attack demonstrates that a structurally valid binding may enforce less than the policy actually requires.

## Key numbers

- Slack Gemma ASR falls 70.5% to 0% over 105 pairs, benign utility 90.5% to 14.3%. (Table XVI; §5.11).
- Travel retains five successes in 140 pairs: four output-only and one executed calendar-write miss. (§5.11).

## Methods and limits

AgentDojo live evaluations and task-paired bootstrap utility comparisons; compiler and binding scope constrain assurance. Vendor Corners Co. Ltd. evaluates proprietary system and its policies. Repeated task–goal pairs are not independent deployment trials. Tool gating does not cover output-only harms, and structural checks miss semantic binding defects.
