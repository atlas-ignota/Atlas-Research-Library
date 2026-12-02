---
type: source
kind: paper
title: "Decoding bacterial methylomes in four public health-relevant microbial species: nanopore sequencing enables reproducible analysis of DNA modifications"
author: ["Galeone, Valentina","Dabernig-Heinz, Johanna","Lohde, Mara","Brandt, Christian","Kohler, Christian","Wagner, Gabriel E.","Hölzer, Martin"]
issued: 2025-04-23
publisher: "BMC Genomics"
link: "https://doi.org/10.1186/s12864-025-11592-z"
doi: "10.1186/s12864-025-11592-z"
license: "CC BY 4.0"
accessed: 2026-10-18
tier: 1
areas: ["The field"]
topics: ["Focused research organizations: funding, outputs and transitions"]
found-by: "codex-2"
written-by: "gpt-6"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# Decoding bacterial methylomes in four public health-relevant microbial species: nanopore sequencing enables reproducible analysis of DNA modifications

**Provenance.** Read abstract, dataset/methods, MicrobeMod results, discussion, affiliations and declarations from official Europe PMC JATS/full-text extraction. DOI verified. Licensed archive: Cultivarium external use - Decoding bacterial methylomes - Full text.

**Who is behind it.** RKI and European university researchers, without Cultivarium affiliations. The paper reports no specific research funding and no competing interests. Open-access support is through Projekt DEAL.

## Facts
- The methods state: "We used MicrobeMod on all samples, running both available pipelines" (Integrating methylation detection and analysis with MicrobeMod). Original outside-use evidence, published 2025-04-23. It concerns Cultivarium's software, whose repository is [cultivarium/MicrobeMod](https://github.com/cultivarium/MicrobeMod). ^f1
- The dataset contains three strains from each of four bacterial species, with sequencing data from three laboratories (Dataset). Quote: "three strains per species". Original reanalysis design; data were generated in an earlier study, linked in the article. ^f2
- Results identify missed motifs and less-specific calls; discussion says Modkit results were "more complete than those from MicrobeMod". Original measured limitations, not a blanket endorsement. ^f3
- The authors release their own Nextflow analysis pipeline and intermediate material, with scripts on GitHub/OSF (Methods; Data availability). Quote: "publicly available on GitHub". Original reproducibility statement. ^f4

## Views
- The authors recommend combining complementary methods and careful parameter/coverage choices. Their confidence is conditioned by motif frequency, coverage and basecalling performance. ^v1

## Summary
Researchers outside Cultivarium actually ran MicrobeMod while testing bacterial methylation analysis with updated nanopore data. They compared it with Modkit, integrated findings and investigated discrepant motifs. This establishes a concrete external scientific use of a FRO-associated output.

The paper's substantive question is methylome reproducibility, not organizational effectiveness. It shows utility accompanied by diagnostic shortcomings: MicrobeMod could merge related motifs into less-specific patterns or miss calls that another tool detected. Combining methods was more informative.

## Key numbers
- Twelve isolates: four species times three strains; three laboratory datasets (Dataset, f2). No table-derived performance percentage is promoted here.

## Methods and limits
Reanalysis of selected isolates, some chosen for problematic earlier sequencing performance. No random adoption sample, user census, cost-effectiveness estimate or causal attribution to FRO structure. This is evidence of outside use, not proof of broad field transformation.
