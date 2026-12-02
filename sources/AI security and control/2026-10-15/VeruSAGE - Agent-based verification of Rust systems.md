---
type: source
kind: paper
title: "VeruSAGE: A Study of Agent-Based Verification for Rust Systems"
author: ["Yang, Chenyuan", "Neamtu, Natalie", "Hawblitzel, Chris", "Lorch, Jacob R.", "Lu, Shan"]
issued: 2025-12-20
publisher: "arXiv"
arxiv: "2512.18436"
link: "http://arxiv.org/abs/2512.18436"
license: "CC BY 4.0"
tier: 1
bib: verified
accessed: 2026-10-15
areas: ["AI security and control"]
topics: ["AI-assisted proof generation and specification validation"]
found-by: "codex-2"
written-by: "gpt-6"
retracted: false
status: unreviewed
standing: noncanonical
---

# VeruSAGE: A Study of Agent-Based Verification for Rust Systems

## Provenance

Found through searches for measured Verus developer studies and contamination checks. Read [v2, April 15, 2026](https://arxiv.org/pdf/2512.18436v2), especially §§3–5 and 7, using the helper's PDF text. v1 appeared December 20, 2025. The paper includes a prompt addressed to an AI model; that text is omitted from the retained full text. Bibliography verified by the supplied helper.

## Who is behind it

UIUC, Carnegie Mellon, Microsoft Research and University of Chicago authors; NSF CISE Graduate Fellowships grant 2313998 disclosed. Authors include Verus and proof-synthesis researchers; this is their own benchmark and agent evaluation, not an independent replication of KVerus or production trial.

## Facts

- Sonnet 4.5 with a CLI agent proves "81%" of 849 extracted tasks, averaging 7.2 agent minutes and $5.61 per task (§§5.1,5.5; Table6). The more precise single-run rate is 80.9% (§5.7). Original evaluation in v2, April 2026. ^f1
- Atmosphere "was not released online" until the authors contacted its developers in November 2025 (§5.1), after the tested models' releases. Sonnet 4.5 succeeds on 83% of its 157 extracted tasks. Original temporal contamination check, not a pretraining audit of every dependency. ^f2
- On unfinished Atmosphere work, the model proposes "five lemmas whose specification requires adjustment", confirmed by experts; it proves ten previously unproved lemmas and 23/25 other incomplete functions (§5.2). Original case study; specification corrections, not measured production defects. ^f3
- The authors acknowledge "fully defined spec functions" and supplied pre/postconditions (§7). Extracted tasks retain dependency signatures as trusted external bodies; difficult unsafe-datatype permission APIs and state-machine macros are excluded (§3.1). Original construction, v2. ^f4

## Views

- Yang and colleagues recommend incorporating LLMs into verified-system development while retaining human responsibility for decomposition, specifications and code/proof design (§7). They expect benefits, without measuring total human labor. ^v1

## Summary

VeruSAGE supplies stronger evidence against simple memorization than merely observing that generated scripts differ from public originals: one source project was withheld until after model release. The unfinished-obligation case also demonstrates proof and specification assistance on work humans had not completed.

These results remain bounded by substantial human-provided structure. Whole-system specifications, helper-lemma statements and dependency extraction are already available. Individual tasks assume those dependencies rather than verifying an entire new system. In the unfinished-work case, five statements had to change; proof completion and statement preservation therefore need separate accounting.

Runtime is the agent's time. The cited expert user study uses different small tasks, so its human times are not a matched control. Supplying human partial proofs improved 17 selected tasks from six completions to sixteen, with agent time on the six common successes falling from 7.3 to 4.7 minutes (§5.2). This excludes the cost of writing the supplied prefixes. Neither maintained deployment nor a changed production defect rate is measured.

## Key numbers

- Table6: 849 tasks; 81% rounded success, 7.2 minutes and $5.61 per task (f1).
- §5.2: ten unproved lemmas; 23/25 incomplete functions; five expert-confirmed specification adjustments (f3).

## Methods and limits

Supplied statements; extracted single-file tasks; omitted difficult language features. Whole-project case studies were costlier and one selected task exceeded a one-hour CLI limit (§5.7). The static cheat checker can reject valid proofs (§5.6). No local rerun, independent replication or controlled developer trial here.
