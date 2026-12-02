---
type: "source"
kind: "paper"
title: "PIDS-Bench: Evaluating Prompt-Injection Detectors Under Over-Defense, Obfuscation, and Distribution Shift"
author: ["Shire, Yusuf Khalid","Kim, Sang-Chul"]
issued: 2026-09-14
publisher: "arXiv"
link: "https://arxiv.org/abs/2609.15017v1"
doi: "10.1109/access.2026.3728186"
arxiv: "2609.15017"
original: "https://arxiv.org/html/2609.15017v1"
accessed: 2026-10-16
license: "CC BY 4.0"
tier: 2
areas: ["AI security and control"]
topics: ["Runtime defenses against prompt injection"]
found-by: "codex-2"
written-by: "gpt-6"
bib: "verified"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# PIDS-Bench: Evaluating Prompt-Injection Detectors Under Over-Defense, Obfuscation, and Distribution Shift

## Provenance
Original paper imported from Escher's 2026-10-16 draft. The importer independently checked the two factual passages below and the available bibliographic metadata against the original; other analysis is adapted from the draft. Selected passages were reread, not a full independent replication. Read edition: https://arxiv.org/html/2609.15017v1. Read arXiv v1; the linked IEEE Access DOI was also verified, but its final text was not compared.

## Who is behind it
Kookmin University researchers evaluate their own benchmark, not deployed controls.

## Facts

- 872 external corpus prompts are topic-filtered;600 curated prompts authored separately. These are stress denominators, not production prevalence. Exact wording: "externally-sourced subset" (§ 5.5). As of September 2026 preprint v1; original benchmark design ^f1
- Swept thresholds fail to achieve F 1≥0.95 and externally sourced benign FPR≤0.10 for all internal baselines; prose explicitly gives per-seed neural result. Exact wording: "no single seed" (§ 6.2). As of September 2026 preprint v1; original experiment ^f2

## Views

- Authors favor a learned-feature explanation. Weight: suggestive; transformer mechanisms were not directly tested (§ 8). No numerical confidence in these recommendations was established by this import. ^v1

## Summary
PIDS-Bench examines prompt-injection detectors under benign stress, obfuscation and distribution shift. Its distinction between ordinary benchmark performance and false positives on benign stress data is central: strong aggregate scores do not guarantee an acceptable operating point on a changed input distribution. The source constructs its stress material rather than observing deployment traffic, and threshold frontiers using test labels are diagnostic rather than operational calibration. Internal baselines and augmentation experiments should retain their precise dataset and threshold scope. The work does not directly measure downstream harm prevented by an agent or validate a universal explanation for transformer behavior. This import reads the specified arXiv edition and identifies the linked IEEE Access publication without claiming an edition-by-edition comparison.

## Key numbers

- 872 corpus-sourced benign stress rows plus 600 separately authored prompts (§ 5.5). The tested threshold target combines benign FPR≤0.10 with mixed-test F1≥0.95 (§ 6.2); this is a diagnostic frontier, not an operational calibration guarantee.

## Methods and limits
Validation selects ordinary thresholds; the constrained frontier uses test/stress labels diagnostically, not deployment calibration. Training/evaluation rows are disjoint, but two benign source corpora overlap. English, single-turn, static attacks; project-internal label audit. No end-to-end harm or operational FPR measured. Distribution-matched augmentation remains untested (§§ 3–6,8). Artifacts uninspected.

## Other versions
[IEEE Access publication](https://doi.org/10.1109/ACCESS.2026.3728186), verified year 2026. This note’s checked findings come from arXiv v1.
