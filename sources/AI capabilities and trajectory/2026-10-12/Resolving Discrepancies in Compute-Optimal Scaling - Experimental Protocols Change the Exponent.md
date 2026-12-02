---
type: source
kind: paper
title: "Resolving Discrepancies in Compute-Optimal Scaling of Language Models"
author: ["Porian, Tomer", "Wortsman, Mitchell", "Jitsev, Jenia", "Schmidt, Ludwig", "Carmon, Yair"]
issued: 2024-06-27
publisher: "arXiv"
link: "http://arxiv.org/abs/2406.19146"
accessed: "2026-10-12"
tier: 1
arxiv: "2406.19146"
revised: 2025-01-19
license: "CC BY 4.0"
areas: ["AI capabilities and trajectory"]
topics: ["Algorithmic efficiency and compute scale"]
found-by: "codex-1"
written-by: "gpt-6"
bib: verified
retracted: false
status: "unreviewed"
standing: "noncanonical"
imported-from: "dot 2026-10-12/Resolving Discrepancies in Compute-Optimal Scaling - Experimental Protocols Change the Exponent.md"
csl-type: preprint
---

# Resolving Discrepancies in Compute-Optimal Scaling of Language Models

**Provenance.** Imported from the dot draft after two primary-source fact checks on 2026-10-12. Reading scope: Metadata, introduction and Table 1/intervention explanations; appendices not fully audited.

**Who is behind it.** Tel Aviv, Washington, Jülich/LAION collaboration; authors' own controlled experimental analysis.

## Facts

- Study analyzes over 900 new training runs in aLlama-derived setup. "over 900 training runs" (Figure 1; Introduction). As of 2025-01-19. Original: this source's own study, proposal or organizational report. [Source](https://arxiv.org/html/2406.19146v4). ^f1
- Compute accounting, warmup and optimizer tuning shiftRefinedWeb allocation exponent 0.835→0.497. "scale-dependent optimizer tuning" (Abstract; Table 1). As of 2025-01-19. Original: this source's own study, proposal or organizational report. [Source](https://arxiv.org/html/2406.19146v4). ^f2

## Views

- Authors attribute much ofKaplan/Chinchilla discrepancy to experimental artifacts rather than fundamental incompatible laws. Confidence/weight is limited by the reading scope above. [Source](https://arxiv.org/html/2406.19146v4). ^v1

## Summary

**Import synthesis.** The following summary transforms the supplied dot draft and the checked passages; details explicitly attributed to the draft were not independently rechecked in this pass.

This expansion summarizes the supplied dot draft. Details beyond the two checked Facts are attributed to that draft and were not independently resampled in this pass.

Figure 1 describes over 900 training runs; §2.2 uses 16 model sizes, approximately 5M–901M, on RefinedWeb and OpenWebText2. These are new controlled experiments using a Llama-derived setup, not an exact recreation of Kaplan's architecture/data. Three corrections are last layer computational cost, warmup duration, and scale-dependent optimizer tuning. Abstract and §3. Table 1 moves the RefinedWeb model-size exponent from 0.835 to 0.706, 0.602 and finally 0.497; the final OpenWebText2 exponent is 0.518. These concern model/data allocation at fixed training compute, not annual algorithmic progress. The final experiment uses a constant learning rate schedule. Unnecessary for the exponent does not mean unnecessary for good training. Porian and colleagues attribute much of the historic Kaplan/Chinchilla discrepancy to correctable small-scale experimental artifacts. High weight within their tested training regime: interventions are explicit, two datasets agree, and code/checkpoints are offered. The predicted Chinchilla-scale size being within 15% is extrapolation, not a newly trained 67B replication. Their largest additional validation is approximately 901M at 8×10¹⁹ FLOPs. No measured autonomous research, general intelligence or downstream-danger scaling follows. CC BY 4.0 (https://creativecommons.org/licenses/by/4.0/).

The expanded account preserves the recorded reading boundary; it supplies context from the draft rather than additional independent verification.

## Key numbers

- 900+trainingruns (Figure 1).
- RefinedWeb exponent 0.835→0.497 (Table 1).

## Methods and limits

- Explicit protocol interventions and two datasets; pretraining loss target; no rerun.

## Source check

Checked only the two Facts retained above. Views and Summary retain the draft contributor's synthesis, with unsampled summary details explicitly attributed. Only the two Facts were independently checked against primary text in this pass; the complete original draft is archived. Two original draft facts confirmed against primary passages read this session.
- Revision 2025-01-19 separate from initial 2024-06-27.

Current bibliography and retraction status are recorded in frontmatter; the original import checks above retain their edition and reading boundaries.

## Bibliographic verification

On 2026-10-13, the supplied bibliography helper verified identifier 2406.19146v4 and returned `retracted: false`. This pass read the registry output; the paper body was not reread. Existing edition-specific reading evidence remains dated to its original pass.
