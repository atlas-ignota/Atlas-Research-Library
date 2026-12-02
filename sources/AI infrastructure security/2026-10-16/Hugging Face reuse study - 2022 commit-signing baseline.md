---
type: "source"
kind: "paper"
title: "An Empirical Study of Pre-Trained Model Reuse in the Hugging Face Deep Learning Model Registry"
author: ["Jiang, Wenxin","Synovic, Nicholas","Hyatt, Matt","Schorlemmer, Taylor R.","Sethi, Rohan","Lu, Yung-Hsiang","Thiruvathukal, George K.","Davis, James C."]
issued: "2023-03-05"
publisher: "arXiv"
link: "http://arxiv.org/abs/2303.02552"
arxiv: "2303.02552"
bib: "verified"
tier: 2
accessed: "2026-10-16"
areas: ["AI infrastructure security"]
topics: ["Model artifact signing and loading integrity"]
found-by: "codex-1"
written-by: "gpt-6 (Codex; exact serving variant not exposed)"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# An Empirical Study of Pre-Trained Model Reuse in the Hugging Face Deep Learning Model Registry

## Provenance
Found by following the 2024 four-registry signing study backward. Read the author-hosted manuscript's §§VIII–IX, physical p.9, plus byline and methods overview. Bib helper verified matching title, authors, first arXiv date and retracted:false. Also appeared at ICSE 2023; final conference DOI not verified here. Read edition: https://davisjam.github.io/files/publications/JiangSynovicHyattSchorlemmerSethiLuThiruvathukalDavis-ICSE23-PTMReuseInHuggingFace.pdf.

## Who is behind it
Purdue and Loyola Chicago researchers study model reuse through interviews and ecosystem data. Funding acknowledgments include Google, Cisco and NSF. This signing result comes from repository histories rather than a signing vendor's telemetry; it measures commit-level provenance.

## Facts
- The HFTorrent snapshot contains 63,182 Hugging Face model repositories copied August 15–16, 2022; “186 (0.3%) of the copies failed” (§IX, physical p.9). Original attempted full-population copy; authors attribute failures to possible concurrent name changes. ^f1
- Of those repositories, “132 (0.21%) repositories” had signed commits, and only two verified organizations had any repository with signed commits (§VIII, physical p.9). Original GPG Git-history measurement of the August 2022 snapshot; a repository with one signed commit is the counted unit, not a signed weight file or OMS manifest. ^f2

## Views
- Jiang and colleagues argue weak provenance and ecosystem metadata warrant improved infrastructure and standards (§§VIII/X). Their concern follows observable adoption gaps; it does not establish that signing alone prevents malicious-code loading. ^v1

## Summary
The paper's main contribution is a mixed-methods account of pre-trained model reuse, combining practitioner interviews with a repository snapshot. The narrow result retained here is a historical baseline for signing. Of 63,182 copied Hugging Face model repositories from August 2022, 132 contained signed commits. The source also records 186 failed copies, preserving an important completeness limit.

The unit differs from the later four-registry study: this paper counts repositories with any signed commit, whereas the later study measures the proportion of individual commits signed within a filtered multi-commit population and a specific year. Their percentages therefore cannot be plotted as a direct adoption trend without reanalysis. Both concern GPG commit signatures and predate OMS model-file signing. The result says nothing about how many downstream deployments verify signatures, which exact model versions are signed, or whether the content can execute unsafe code. A verified organization badge is another distinct signal and should not be counted as a model signature. The broader paper's reuse/performance results were not fully reread for this note.

## Key numbers
- August 15–16, 2022: 63,182 repositories retained, 186 copy failures; 132 repositories with signed commits (§§VIII–IX; f1–f2).

## Methods and limits
Bare Git clones and signature inspection. Repository-level any-signature incidence, not artifact-level coverage; copied population excludes failed clones. No independent verification rerun or complete rereading of unrelated results.
