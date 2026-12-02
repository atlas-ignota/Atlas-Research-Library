---
type: source
kind: paper
title: "Rethinking LLM Advancement: Compute-Dependent and Independent Paths to Progress"
author: ["Sanderson, Jack", "Foley, Teddy", "Guo, Spencer", "Qu, Anqi", "Josephson, Henry"]
issued: 2025-05-07
publisher: "arXiv"
link: "http://arxiv.org/abs/2505.04075"
accessed: "2026-10-12"
tier: 2
arxiv: "2505.04075"
license: "CC BY 4.0"
areas: ["AI capabilities and trajectory", "AI policy and governance"]
topics: ["Algorithmic efficiency and compute scale"]
found-by: "codex-1"
written-by: "gpt-6"
bib: verified
retracted: false
status: "unreviewed"
standing: "noncanonical"
imported-from: "dot 2026-10-12/Rethinking LLM Advancement - Small-Scale Evidence and Governance Extrapolation.md"
csl-type: preprint
---

# Rethinking LLM Advancement: Compute-Dependent and Independent Paths to Progress

**Provenance.** Imported from the dot draft after two primary-source fact checks on 2026-10-12. Reading scope: Experiments, CEG definitions, Table 3 and opening

**Who is behind it.** Named authors or publisher reporting the work described; the inspected passages provide the evidence. Additional affiliations and funding were not independently checked.

## Facts

- Two roughly 50 M/110 M-parameter nanoGPT variants trained on OpenWebText for 50,000 iterations rather than convergence. "50,000" (Experiments). As of 2025-06-05. Original source account. [Source](https://arxiv.org/html/2505.04075v2). ^f1
- The LayerNorm/RoPE/FlashAttention bundle achieved CEG 3.483 in the compact model and 1.800 in the larger one. "3.483" (Table 3). As of 2025-06-05. Original source account. [Source](https://arxiv.org/html/2505.04075v2). ^f2

## Views

- The supplied draft attributes the following assessment to the named source authors: Jack Sanderson and colleagues argue that hardware restrictions cannot eliminate every form of algorithmic improvement, while they can constrain advances that depend on additional scale. The small-model experiments do not establish future progress rates or real export-control effectiveness. This attribution was not resampled in this pass. [Source](https://arxiv.org/html/2505.04075v2). ^v1

## Summary

**Import synthesis.** The following summary transforms the supplied dot draft and the checked passages; details explicitly attributed to the draft were not independently rechecked in this pass.

This expansion summarizes the supplied dot draft. Details beyond the two checked Facts are attributed to that draft and were not independently resampled in this pass.

Experiments use roughly 50M and 110M parameters, OpenWebText and 50,000 iterations rather than convergence. This predates Gundlach's November paper and is not its frontier-scale replication. Table 3's LayerNorm/RoPE/FlashAttention bundle yields 3.483 CEG in the compact model and 1.800 in the larger one. Positive gains at both scales do not establish a constant multiplier across scales. When an intervention misses the baseline target, the paper switches to an auxiliary CEG using another loss threshold. Comparisons must preserve target definitions. FlashAttention has formal FLOP CEG near one, separately from a speedup range of 1.27–1.51 in wall-clock time. Do not multiply these as independent efficiency gains. Authors argue hardware restrictions cannot eliminate all algorithmic improvement, but can constrain scale-dependent advances. Bounded supporting experiments; much weaker evidence about future progress rates or actual export-control effectiveness. MoE is reviewed, not experimentally implemented; data and post-training are excluded. University of Chicago Existential Risk Laboratory preprint, explicit governance motivation. Two small scales and incomplete convergence leave substantial extrapolation uncertainty.

The expanded account preserves the recorded reading boundary; it supplies context from the draft rather than additional independent verification.

## Key numbers

- Quantitative values and their locations are recorded in the two Facts above; no additional draft numbers are asserted here.

## Methods and limits

- Only the identified source passages were sampled; no code, underlying data or independent replication was checked.

## Source check

Checked only the two Facts retained above. Views and Summary retain the draft contributor's synthesis, with unsampled summary details explicitly attributed. Only the two Facts were independently checked against primary text in this pass; the complete original draft is archived. Both small-model training budget and bundled CEG match; version date is June 5, 2025.

Bibliography and retraction status await the Claude bib pass; identifiers have not been registry-verified by this Codex importer.

## Bibliographic verification

On 2026-10-13, the supplied bibliography helper verified identifier 2505.04075v2 and returned `retracted: false`. This pass read the registry output; the paper body was not reread. Existing edition-specific reading evidence remains dated to its original pass.
