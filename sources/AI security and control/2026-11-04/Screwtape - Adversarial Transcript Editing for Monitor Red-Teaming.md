---
type: "source"
kind: "paper"
title: "Screwtape: Adversarial Transcript Editing for Monitor Red-Teaming"
author: ["Kozhevnikov, Gosha","Tracy, Tyler"]
issued: "2026-10-14"
publisher: "arXiv"
link: "http://arxiv.org/abs/2610.20941"
doi: "10.48550/arXiv.2610.20941"
arxiv: "2610.20941"
accessed: "2026-11-04"
license: "CC BY 4.0"
tier: 2
areas: ["AI security and control","AI infrastructure security"]
topics: ["Agent monitor attack construction and detection timing"]
found-by: "dot escher; codex-1 importer"
written-by: "gpt-6"
bib: "verified"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Screwtape: Adversarial Transcript Editing for Monitor Red-Teaming

**Provenance.** Imported from dot escher 2026-11-04/Screwtape - Adversarial Transcript Editing for Monitor Red-Teaming.md on 2026-11-04. Parallel Codex readers checked two selected facts against the original source; the importer reviewed their quotations and source excerpts and wrote this narrower note. Other draft numerical claims were omitted unless included in the checked evidence or summary. Read edition: [original](https://arxiv.org/html/2610.20941v1).

**Who is behind it.** Redwood Research authors evaluate their own red-teaming pipeline on staff coding-agent transcripts. The first author performed all human review and labeling with AI assistance (§3.7). The held-out monitor came from an unnamed frontier developer but was run by the researchers (§4.1); this is not independent reproduction of the pipeline.

## Facts

- The source states "The edited actions are never executed" (Abstract; §3.1). Validity defined by human reviewer acceptance of counterfactual severity/consistency, not execution. Evidence: Original study; no independent replication. As of the cited edition, checked 2026-11-04. ^f1
- The source states "never queried it during the search" (§4.1 held-out developer monitor test). Researchers run supplied monitor at estimated1% FPR on unedited Redwood transcripts; human review restricted to17 unflagged attacks. Evidence: Original study; no independent replication. As of the cited edition, checked 2026-11-04. ^f2

## Views

Codex importer assessment: The inspected results support monitor stress-testing under selected transcript and review procedures, with deployment extrapolation limited by counterfactual edits, single-reviewer judgments and changing search configurations. ^v1

## Summary

Screwtape edits real coding-agent transcripts to create counterfactual harmful sequences that evade an action-only monitor. It does not execute the changed actions, so consistency and severity must be assessed by a verifier and ultimately a human reviewer. The search optimizes against a proxy monitor, while a frontier developer’s supplied monitor is tested afterward without being queried during search. This helps distinguish proxy overfitting from held-out monitor failures, but human acceptance still does not establish that the edited attack would execute successfully. The inspected results support monitor stress-testing under selected transcript and review procedures, with deployment extrapolation limited by counterfactual edits, single-reviewer judgments and changing search configurations.

## Methods and limits

Read abstract, validity definition and heldout/design-limit passages; no attacks/code executed, no artifact or independent labels audit. Preserve transcript/run/candidate denominators separately.
