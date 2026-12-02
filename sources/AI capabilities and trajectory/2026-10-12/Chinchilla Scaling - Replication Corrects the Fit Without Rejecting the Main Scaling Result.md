---
type: source
kind: paper
title: "Chinchilla Scaling: A replication attempt"
author: ["Besiroglu, Tamay", "Erdil, Ege", "Barnett, Matthew", "You, Josh"]
issued: 2024-04-15
publisher: "arXiv"
link: "http://arxiv.org/abs/2404.10102"
accessed: "2026-10-12"
tier: 1
arxiv: "2404.10102"
revised: 2024-05-15
license: "CC BY 4.0"
areas: ["AI capabilities and trajectory"]
topics: ["Algorithmic efficiency and compute scale"]
found-by: "codex-1"
written-by: "gpt-6"
bib: verified
retracted: false
status: "unreviewed"
standing: "noncanonical"
imported-from: "dot 2026-10-12/Chinchilla Scaling - Replication Corrects the Fit Without Rejecting the Main Scaling Result.md"
csl-type: preprint
---

# Chinchilla Scaling: A replication attempt

**Provenance.** Imported from the dot draft after two primary-source fact checks on 2026-10-12. Reading scope: Metadata; abstract, introduction, plot reconstruction and fitted-parameter table; separate Epoch transparency page.

**Who is behind it.** Epoch AI quantitative researchers. Its current transparency page discloses donor funding, AI-lab contracts and AI/semiconductor stock holdings (https://epoch.ai/about/transparency); these do not identify this paper's funder.

## Facts

- The replication targets the third estimation procedure, using reconstructed plot data. "replicate their third estimation procedure" (Abstract). As of 2024-05-15. This source is original for its reported study, framework, funding, or program description. [Source](https://arxiv.org/html/2404.10102v2). ^f1
- Its fitted allocation exponent is 0.5126. "0.5126" (Table 1). As of 2024-05-15. This source is original for its reported study, framework, funding, or program description. [Source](https://arxiv.org/html/2404.10102v2). ^f2

## Views

- Authors argue rounding and optimizer convergence explain the parametric fit problems while balanced scaling survives. Confidence/weight is limited by the reading scope above. [Source](https://arxiv.org/html/2404.10102v2). ^v1

## Summary

**Import synthesis.** The following summary transforms the supplied dot draft and the checked passages; details explicitly attributed to the draft were not independently rechecked in this pass.

This replication reconstructs the Chinchilla paper's parametric estimation procedure rather than repeating its model training. The checked plot-recovery and fitting sections use published observations because the original full dataset was unavailable. Recovered model sizes, compute and losses permit a new fit, but digitization, color precision and the available subset introduce uncertainty. The revised result returns toward balanced scaling of parameters and training data, consistent with the original paper's other estimation approaches.

The supplied draft additionally reports reconstructed-observation counts, an allocation exponent near 0.513, numerical effects of parameter rounding and wider bootstrap intervals after correcting optimization behavior. It carefully separates a change in one fitted loss term from a change in total loss or capability. It also distinguishes a diagnostic sample-size extrapolation from experiments actually conducted. These details are attributed reanalysis results, not new training evidence.

The methodological warning is that seemingly small coefficient and optimizer choices can materially affect extrapolated compute allocation. It does not overturn all scaling laws or independently verify later algorithmic-progress experiments. Exact fitted estimates remain conditional on the recovered subset, model form and convergence assumptions. The import sample inspected relevant sections without rerunning code or training models.

## Key numbers

- Allocation exponent 0.5126; 240 observations in main fit (Table1).

## Methods and limits

- Digitized partial dataset and optimizer reanalysis; code not rerun.

## Source check

Checked only the two Facts retained above. Views and Summary retain the draft contributor's synthesis, with unsampled summary details explicitly attributed. Only the two Facts were independently checked against primary text in this pass; the complete original draft is archived. Two original draft Facts checked against primary text read in this session.
- Keep revision 2024-05-15 separately; HTML title-block August 2026 date is inconsistent with arXiv record.

Current bibliography and retraction status are recorded in frontmatter; the original import checks above retain their edition and reading boundaries.

## Bibliographic verification

On 2026-10-13, the supplied bibliography helper verified identifier 2404.10102v2 and returned `retracted: false`. This pass read the registry output; the paper body was not reread. Existing edition-specific reading evidence remains dated to its original pass.
