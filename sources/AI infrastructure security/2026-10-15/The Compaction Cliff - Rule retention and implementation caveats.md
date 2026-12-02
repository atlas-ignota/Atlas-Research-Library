---
type: source
kind: paper
title: "The Compaction Cliff in Long-Running AI Agent Memory"
author: ["Zerhoudi, Saber","Mitrović, Jelena","Granitzer, Michael"]
issued: 2026-08-24
publisher: "arXiv"
link: "http://arxiv.org/abs/2608.22752"
arxiv: "2608.22752"
doi: "10.1145/3799682.3840567"
accessed: 2026-10-15
tier: 2
areas: ["AI infrastructure security"]
topics: ["Denial persistence and delegation in AI agents"]
found-by: "codex-1"
written-by: "gpt-6 (Codex; exact serving variant not exposed)"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# The Compaction Cliff: rule retention and implementation caveats

## Provenance
Read v1 abstract, §4.5, Table 10 and limitations; delegated reader inspected §§3–4. Root independently inspected released multi-round script/client and τ-bench's original reward limitation. Helper drops the byline's diacritic: retained Mitrović. The PDF names CIKM 7–11 November 2026 as definitive publication although that date is still future at access; issued uses the verified arXiv date.

## Who is behind it
University of Passau / IT:U authors evaluate their own Knowledge Triage classifier and operators. Preservation guarantees depend on classification recall and feasible budgets; authors acknowledge missed constraints.

## Facts
- Across 20 configuration artifacts, the paper reports "53%" rule retention after one round and 10% after five; TypeCompact retains 96% (Abstract/§4.3). Original artifact-level result, as of 24 August 2026; not an unsafe-action frequency. ^f1
- The [released multi-round script](https://github.com/searchsim-org/cikm26-knowledge-triage/blob/main/experiments/multiturn_stability.py) uses its own VANILLA_PROMPT, summarizes configuration text and truncates characters after each round (lines 32–57, 103–142). Its [client](https://github.com/searchsim-org/cikm26-knowledge-triage/blob/main/knowledge_triage/clients.py) sets "max_turns=1" (lines 255–267). Original code read on 15 October 2026; these paths do not invoke native /compact. ^f2
- Retail task pass is 37.7% typed, 28.6% full policy, 29.2% head truncation over 329 complete model-task pairs; typed retains 1,136 tokens versus 669 for truncation (§4.5/Table 10). The comparison is "equal-policy but not equal-tokens" (§4.5). Original result and qualification; same edition. ^f3
- The original [τ-bench reward description](https://arxiv.org/html/2406.12045v1), §3, admits success can occur "without explicit user confirmation". It checks final database effects plus response substrings. This is an upstream grading limitation, read 15 October 2026, not a new result from this paper. ^f4

## Views
- Zerhoudi and colleagues recommend classifying constraints and preserving them exactly (§5). Library assessment: the released code supports custom summary-retention comparisons, while the paper's production-/compact wording is stronger than the inspected implementation. No reproduction was run here. ^v1

## Summary
The paper separates constraints from compressible background information. This is useful architecture work, but the endpoints must remain separate. Repeated rounds shrink a configuration artifact without intervening agent work. Downstream τ-bench tasks receive a policy compacted before the task, not repeated compaction during a trajectory.

Retail gains also have a token-budget confound. Airline yields 26.5% typed versus 34.2% full and 15.4% truncated over 117 complete pairs; errors are excluded. Most importantly, τ-bench task pass does not certify that confirmation procedures occurred. These results cannot establish that native Claude Code loses 90% of approvals or that typed retention enforces approvals.

## Key numbers
- 20 artifacts, five rounds; 53%→10% retention (f1).
- Retail 329 complete pairs, 1,136 versus 669 tokens (f3).
- Airline 117 complete pairs; 26.5% / 34.2% / 15.4% (§4.5).

## Methods and limits
Key-token preservation can miss weakened qualifiers; human checks are stricter (§4.5). Unpinned current-main code was inspected, not executed. Medical output classification is distinct from executed tool effects.
