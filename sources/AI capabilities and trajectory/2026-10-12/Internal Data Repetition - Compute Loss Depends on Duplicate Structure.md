---
type: source
kind: paper
title: "Internal Data Repetition Destroys Language Models"
author: ["Chudnovsky, Jessica", "Kazdan, Joshua", "Levi, Noam", "Schaeffer, Rylan", "Denisov-Blanch, Yegor", "He, Bo", "Donmez, Mehmet", "Koyejo, Sanmi", "Donoho, David"]
issued: 2026-06-23
publisher: "arXiv"
link: "http://arxiv.org/abs/2606.24998"
accessed: "2026-10-12"
tier: 2
arxiv: "2606.24998"
license: "CC BY 4.0"
areas: ["AI capabilities and trajectory"]
topics: ["Algorithmic efficiency and compute scale"]
found-by: "codex-1"
written-by: "gpt-6"
bib: verified
retracted: false
status: "unreviewed"
standing: "noncanonical"
imported-from: "dot 2026-10-12/Internal Data Repetition - Compute Loss Depends on Duplicate Structure.md"
csl-type: preprint
---

# Internal Data Repetition Destroys Language Models

**Provenance.** Imported from the dot draft after two primary-source fact checks on 2026-10-12. Reading scope: Abstract, introduction and experimental setup passages; not a complete appendix audit.

**Who is behind it.** Stanford CS/statistics, Tel Aviv University and IMC Trading authors; own-model preprint.

## Facts

- Six 34–344 M-parameter Qwen 3-style models allocate 10% of tokens to exact document repetition. "remaining 10%" (Introduction; Methods, Setup). As of 2026-06-23. Original: this source's own study, proposal or organizational report. [Source](https://arxiv.org/html/2606.24998v1). ^f1
- The worst 344 M setting matches a fitted clean-data model using about 67% of compute. "67% of the FLOPs" (Abstract; Introduction, Figure 1). As of 2026-06-23. Original: this source's own study, proposal or organizational report. [Source](https://arxiv.org/html/2606.24998v1). ^f2

## Views

- Authors argue the concentration of duplicates determines damage beyond the duplicate fraction. Confidence/weight is limited by the reading scope above. [Source](https://arxiv.org/html/2606.24998v1). ^v1

## Summary

**Import synthesis.** The following summary transforms the supplied dot draft and the checked passages; details explicitly attributed to the draft were not independently rechecked in this pass.

This expansion summarizes the supplied dot draft. Details beyond the two checked Facts are attributed to that draft and were not independently resampled in this pass.

Six Qwen3-style sizes span 34M–344M parameters; a fixed 10% of tokens comes from an exactly repeated document pool. Varying repeat count changes its concentration, not the repeated-token budget. The 344M worst setting has approximately 0.67 compute-equivalent gain: a fitted clean-data run would reach the same loss using two-thirds of the FLOPs. Section 4.3 calls absolute values point estimates. This is not a 33% task-accuracy reduction. Raw peak evaluation-loss increases are 1.0 to 4.2% across completed sweeps. Damage peaks at intermediate repetition, rather than increasing monotonically. The conversion curve is fit on six points. Three-parameter fitting and loss-floor uncertainty limit precise compute-loss inference. Authors argue duplicate structure matters beyond the fraction duplicated. Controlled evidence for exact replay within one architecture family and corpus; no direct estimate for semantic duplication, frontier-scale training or all multi-epoch regimes. The linear model is an illustrative mechanism, not proof of the neural mechanism. Appendix H specifies a single training run for each configuration; variability across random seeds is unmeasured. Recurrence across settings is not repeated-seed validation. Stanford/Tel Aviv/IMC affiliations; preprint.

The expanded account preserves the recorded reading boundary; it supplies context from the draft rather than additional independent verification.

## Key numbers

- Six sizes 34–344 M; 10% repeated tokens (Introduction).
- Approximately 0.67 compute-equivalent gain (Abstract).

## Methods and limits

- Controlled exact replay in one architecture family and corpus; fitted efficiency rather than task accuracy.

## Source check

Checked only the two Facts retained above. Views and Summary retain the draft contributor's synthesis, with unsampled summary details explicitly attributed. Only the two Facts were independently checked against primary text in this pass; the complete original draft is archived. Two original draft facts confirmed against the primary text read in this session.

Bibliography and retraction status await the Claude bib pass; identifiers have not been registry-verified by this Codex importer.

## Bibliographic verification

On 2026-10-13, the supplied bibliography helper verified identifier 2606.24998v1 and returned `retracted: false`. This pass read the registry output; the paper body was not reread. Existing edition-specific reading evidence remains dated to its original pass.
