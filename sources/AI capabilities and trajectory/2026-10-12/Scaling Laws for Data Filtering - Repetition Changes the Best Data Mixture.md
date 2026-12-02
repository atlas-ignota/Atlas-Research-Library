---
type: source
kind: paper
title: "Scaling Laws for Data Filtering -- Data Curation cannot be Compute Agnostic"
author: ["Goyal, Sachin", "Maini, Pratyush", "Lipton, Zachary C.", "Raghunathan, Aditi", "Kolter, J. Zico"]
issued: 2024-04-10
publisher: "arXiv"
link: "http://arxiv.org/abs/2404.07177"
accessed: "2026-10-12"
tier: 2
arxiv: "2404.07177"
areas: ["AI capabilities and trajectory"]
topics: ["Algorithmic efficiency and compute scale"]
found-by: "codex-1"
written-by: "gpt-6"
bib: verified
retracted: false
status: "unreviewed"
standing: "noncanonical"
imported-from: "dot 2026-10-12/Scaling Laws for Data Filtering - Repetition Changes the Best Data Mixture.md"
csl-type: preprint
---

# Scaling Laws for Data Filtering—Data Curation cannot be Compute Agnostic

**Provenance.** Imported from the dot draft after two primary-source fact checks on 2026-10-12. Reading scope: §3.1/3.2 and Figure 2

**Who is behind it.** Named authors or publisher reporting the work described; the inspected passages provide the evidence. Additional affiliations and funding were not independently checked.

## Facts

- Experiments use a 128 M image-caption pool and 18 downstream tasks; compute is processed samples. "18 downstream tasks" (§3.1). As of 2024-04-10. Original source account. [Source](https://arxiv.org/html/2404.07177v1). ^f1
- Figure 2 reports unfiltered data surpassing the aggressively filtered subset after 450 M processed samples as examples repeat. "450M samples" (Figure 2 caption). As of 2024-04-10. Original source account. [Source](https://arxiv.org/html/2404.07177v1). ^f2

## Views

- The supplied draft attributes the following assessment to the named source authors: Sachin Goyal and colleagues argue that data quality must be evaluated jointly with diversity, repeated exposure and compute budget. Their filtering results do not imply that all filtering eventually becomes harmful. This attribution was not resampled in this pass. [Source](https://arxiv.org/html/2404.07177v1). ^v1

## Summary

**Import synthesis.** The following summary transforms the supplied dot draft and the checked passages; details explicitly attributed to the draft were not independently rechecked in this pass.

This expansion summarizes the supplied dot draft. Details beyond the two checked Facts are attributed to that draft and were not independently resampled in this pass.

Experiments use DataComp's 128M image-caption pool and evaluate 18 downstream tasks. Compute budgets mean total samples processed, not unique examples or parameter counts. Figure 2 reports reversal after 450M samples: aggressive LAION-style filtering loses to the less-filtered pool as selected examples repeat. Footnote 1 clarifies this is not the original LAION dataset. Mixture predictions use individual-pool fits: do not train on the combination to estimate those curves. Separate mixture runs validate predictions; this is not evidence that validation required no computation. Section 8 fixes batch size at 4096 and leaves hundredfold pool-size transfer unresolved. Authors argue data quality must be evaluated jointly with diversity, repetitions and compute. Stronger support within CLIP-style contrastive training than for universal LLM efficiency multipliers. Diminishing returns to repeated filtered samples do not show all filtering becomes harmful. CVPR paper, CMU/Bosch affiliations, mixed public/industry support. The nominally unfiltered DataComp pool already has baseline curation, including safety/privacy processing. Do not reinterpret the result as endorsing removal of those protections.

The expanded account preserves the recorded reading boundary; it supplies context from the draft rather than additional independent verification.

## Key numbers

- Quantitative values and their locations are recorded in the two Facts above; no additional draft numbers are asserted here.

## Methods and limits

- Only the identified source passages were sampled; no code, underlying data or independent replication was checked.

## Source check

Checked only the two Facts retained above. Views and Summary retain the draft contributor's synthesis, with unsampled summary details explicitly attributed. Only the two Facts were independently checked against primary text in this pass; the complete original draft is archived. 128M pool and reversal around450M samples match; processed samples differ from unique examples.

Bibliography and retraction status await the Claude bib pass; identifiers have not been registry-verified by this Codex importer.

## Bibliographic verification

On 2026-10-13, the supplied bibliography helper verified identifier 2404.07177v1 and returned `retracted: false`. This pass read the registry output; the paper body was not reread. Existing edition-specific reading evidence remains dated to its original pass.
