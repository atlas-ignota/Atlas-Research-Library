---
type: "source"
kind: "paper"
title: "Models Are Codes: Towards Measuring Malicious Code Poisoning Attacks on Pre-trained Model Hubs"
author: ["Zhao, Jian","Wang, Shenao","Zhao, Yanjie","Hou, Xinyi","Wang, Kailong","Gao, Peiming","Zhang, Yuanchao","Wei, Chen","Wang, Haoyu"]
issued: "2024-10-27"
publisher: "Proceedings of the 39th IEEE/ACM International Conference on Automated Software Engineering"
link: "http://dx.doi.org/10.1145/3691620.3695271"
doi: "10.1145/3691620.3695271"
arxiv: "2409.09368"
bib: "verified"
tier: 1
license: "https://www.acm.org/publications/policies/copyright_policy#Background"
accessed: "2026-10-16"
areas: ["AI infrastructure security"]
topics: ["Malicious model artifacts and scanner coverage"]
found-by: "codex-1"
written-by: "gpt-6 (Codex; exact serving variant not exposed)"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Models Are Codes: Towards Measuring Malicious Code Poisoning Attacks on Pre-trained Model Hubs

## Provenance
ASE 2024 paper, found through model-hub security searches and scanner-paper citations. Read the arXiv v1 PDF, especially §§3–5 and limitations; canonical DOI metadata verified by the bib helper. Other version: https://arxiv.org/abs/2409.09368. The arXiv API lookup failed, but the conference DOI lookup succeeded and matched this work.

No library full text made: the PDF's p.1 notice says “To copy otherwise, or republish, to post on servers or to redistribute to lists, requires prior specific permission and/or a fee.” The helper retrieved the actual 12-page manuscript; this restriction, rather than download failure, prevents reproduction.

## Who is behind it
Huazhong University of Science and Technology researchers and MYbank/Ant Group researchers built and deployed MalHug on Ant Group's internal Hugging Face mirror. This provides operational access but is an evaluation of their own detector, without independent measurement of missed attacks. No claim of a representative malicious ground-truth corpus is justified.

## Facts
- The July 12, 2024 metadata snapshot covered 760,999 model repositories and 176,849 datasets; after excluding access-restricted artifacts the mirror contained “705,991 models and 176,386 datasets” (§5.1, pp.7–8), totaling 179.4 TB. Original collection; as of that snapshot. These are repository populations, not model-file counts. ^f1
- Of 705,991 mirrored model repositories, 133,058 contained only README/.gitattributes. The authors report “335,893 (51.0%) instances” of PyTorch formats and 26,696 (4.1%) explicit Pickle variants (§5.2, p.8; Figure 3). Original measurement, July 2024 corpus. Each repository can contain several formats, so the reported combined >55% is a distribution over format incidences, not a verified fraction of unique repositories or files. The counts and caveat come from prose; the pie chart was not independently digitized. ^f2
- Three months of mirror monitoring identified “91 malicious models and 9 malicious dataset loading scripts” (§5.2, pp.8–9), including 76 Pickle variants and 15 Keras Lambda models; publication dates ran March 2022–June 2024. Original detector/manual-review classifications, as reported September 2024. The paper explicitly says some were “proof-of-concept experiments by researchers, posing no direct harm”; these are not 91 established criminal uploads or victim incidents. ^f3

## Views
- Zhao and colleagues argue semantic analysis and taint tracking address blind spots in import-based scanning (§§4–5), reasoning from their extracted payloads and operational deployment. They give no calibrated confidence or independently measured false-negative rate. ^v1

## Summary
MalHug combines extraction of dataset scripts, Pickle decompilation, Keras structure analysis, taint analysis and heuristic/YARA matching. Its large accessible mirror is more informative about hub contents than a hand-picked collection of exploits. The restricted-access exclusions, empty repositories and overlapping format categories nevertheless matter when interpreting prevalence. The authors' PyTorch and explicit Pickle numbers identify a substantial executable-serialization surface, but their format percentages cannot be directly applied to all repositories or to the files downstream deployments actually load.

The detected-artifact result is also narrower than its headline. The 91 model classifications include demonstrations, while the nine dataset loaders are a separate artifact type. Manual review distinguishes some proofs of concept from harmful behavior, but the paper does not supply a comprehensive independently labeled negative set or an estimate of undetected malicious uploads. The three-month deployment is an observation window over a mirror; artifact publication dates span a much longer period. Static extraction depends on supported formats and recognizable execution paths. Nothing here measures signature adoption or establishes a hub-wide malicious-file rate.

## Key numbers
- July 12, 2024: 705,991 accessible model repositories, 176,386 datasets, 179.4 TB (§5.1; f1).
- 335,893 PyTorch format instances plus 26,696 explicit Pickle variants; overlapping repository formats (§5.2; f2).
- 91 author-classified model artifacts: 76 Pickle, 15 Keras; nine dataset scripts separate (§5.2; f3).

## Methods and limits
Automated mirroring and static analysis followed by experienced researchers' review. A count of identified artifacts is a lower bound under this detector's coverage, not a random-sample prevalence estimator. Scanner versions, changing hub contents and researcher uploads limit comparisons with vendor counts. No artifacts or malicious payloads were executed in this library run.
