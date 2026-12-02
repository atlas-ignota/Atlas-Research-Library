---
type: "source"
accessed: "2026-10-18"
areas: ["Epistemics and persuasion"]
topics: ["Scientific publishing integrity and correction"]
found-by: "codex-1"
written-by: "gpt-6"
bib: "verified"
retracted: false
status: "unreviewed"
standing: "noncanonical"
kind: "paper"
title: "Tortured phrases: A dubious writing style emerging in science. Evidence of critical issues affecting established journals"
author: ["Cabanac, Guillaume","Labbé, Cyril","Magazinov, Alexander"]
issued: "2021-07-12"
publisher: "arXiv"
link: "http://arxiv.org/abs/2107.06751"
arxiv: "2107.06751"
license: "arXiv nonexclusive distribution license; no Creative Commons grant verified for paper"
tier: 2
---

# Tortured phrases: A dubious writing style emerging in science. Evidence of critical issues affecting established journals

**Provenance.** Read methods, case investigations, results and conclusion of [arXiv:2107.06751](https://arxiv.org/abs/2107.06751) through the downloaded PDF, with parallel reading and this lane's checks of the experiment and cautionary passage. bib verified. The associated [Zenodo record 5119079](https://zenodo.org/records/5119079) is supplementary data, not a separately licensed paper edition.

## Who is behind it
Cabanac (Toulouse/IRIT), Labbé (Grenoble/LIG) and Magazinov (Yandex) investigate integrity problems and develop screening methods. Digital Science provided Dimensions research access (Acknowledgements). They advocate follow-up of suspicious venues, not convictions based on detector scores.

## Facts
- The experimental set selected 389 Microprocessors and Microsystems papers in volumes 80–83 with editorial processing under 30 days: "a set of 389 articles, which we call the experimental set" (§5.1/experimental-set discussion). Original targeted 2021 sample, not random journal-wide or science-wide sampling. ^f1
- Control E used 139,236 randomly selected English Elsevier article abstracts from Web of Science: "We retrieved this sample from the Web of Science on May 21, 2021" (§5, control sets). Original comparison corpus; translation controls were also used. ^f2
- The authors explicitly caution about individual interpretation: "a high GPT score for an abstract" does not necessarily indicate a flaw (§5.3, p. 12). Original methodological qualification in 2021; this detector predates ChatGPT, and its scores do not establish a paper's authorship or fabrication. ^f3

## Views
- The authors interpret tortured phrases, suspicious editorial timelines, paraphrased plagiarism, missing references and nonsensical content as reasons to reassess journals and special issues. They regard concentrations of high detector scores as a venue-level lead rather than individual proof (§5.3 and Conclusion). ^v1

## Summary
This early investigation documents distorted substitutions for standard technical phrases and follows them into published papers. Its cases concern paraphrasing and older text-generation techniques, rather than a measurement of post-ChatGPT writing.

The authors examine papers from Microprocessors and Microsystems selected for unusually short editorial processing, then compare abstract-level GPT-detector scores with several controls. The 389-paper experimental set is deliberately enriched for suspected problems. A broad 139,236-abstract Web of Science comparison provides context, but does not turn a detector score into a verified label. Translation controls are especially relevant because legitimate transformations can also produce suspicious scores.

The work helped motivate fingerprint screening and human reassessment. Its strongest contribution is the combination of specific textual and publication anomalies that warrant examination. A high model score alone is insufficient to establish misconduct; neither the selected experimental set nor the paper's venue comparisons estimate the share of scientific papers fabricated or machine-written.

## Key numbers
- 389 selected papers, volumes 80–83; editorial processing under 30 days (f1).
- 139,236 Elsevier abstracts in control E, retrieved 2021-05-21 (f2).

## Methods and limits
Selected cases and detector comparisons; no universal ground truth for text origin. Table-based detector percentages were not visually checked in this pass and are deliberately not used as authorship prevalence. ArXiv's nonexclusive licence grants distribution rights to arXiv; no complete-paper redistribution grant was established.
