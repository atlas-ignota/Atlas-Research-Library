---
type: "source"
kind: "paper"
title: "Large Language Models Reflect Human Citation Patterns with a Heightened Citation Bias"
author: ["Algaba, Andres","Mazijn, Carmen","Holst, Vincent","Tori, Floriano","Wenmackers, Sylvia","Ginis, Vincent"]
issued: "2024-05-24"
publisher: "arXiv"
link: "https://arxiv.org/html/2405.15739v3"
arxiv: "2405.15739"
accessed: 2026-10-14
tier: 2
areas: ["Epistemics and persuasion","AI capabilities and trajectory"]
topics: ["Scientific literature retrieval and citation verification"]
found-by: "codex-1"
written-by: "gpt-6"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# Large Language Models Reflect Human Citation Patterns with a Heightened Citation Bias

**Import provenance.** October 14 dot draft; two quoted facts checked against the linked primary source during this session. Reading scope: Pinnedv3methods,Table1discussion,popularityresults,AppendixBmatching;codeandfigurecontrolsnotreproduced.

**Provenance.** arXiv v3 methods and citation-bias results read; prompt examples omitted; code not rerun.

**Who is behind it.** Academic researchers analyze model reference generation; historical models and computing-domain sample.

## Facts
- The sample contains "166 papers" and 3,066references(Generating Citations; v3read2026-10-14; original dataset). ^f1
- Existing generated references have median citation counts "1, 326 higher" than the ground-truth set(Reflecting Human Citation Patterns/Figure2; same edition; original comparison). ^f2

## Views
- Authors hypothesize that frequent training exposure amplifies popularity bias; training membership and downstream network effects are not identified. ^v1

## Summary
The experiment asks language models to replace anonymized citations in machine-learning introductions using their parametric knowledge. It compares generated references with the original bibliographies and examines their citation characteristics. Database matching can identify plausible bibliographic records without establishing that those records support the originating claim. The reported popularity contrast likewise depends on which generated and ground-truth sets are compared. Library inference: bibliographic cleanup and epistemic reliability are separate objectives. A system can reduce malformed references while concentrating attention on already prominent work or assigning real papers to unsuitable claims. The matching pipeline introduces another measurement layer: thresholds calibrated on labeled matches do not automatically generalize to every generated title, and a database nonmatch need not mean a nonexistent work. Historical model selection and a computing-domain corpus constrain transportability to retrieval-assisted agents and other sciences. A useful evaluation would jointly inspect existence, attribution, claim entailment and coverage of less-cited relevant evidence. It should report unsuccessful generations, database coverage and independent matching validation rather than treating recovered titles as verified support. The paper therefore motivates citation-distribution audits alongside hallucination checks, while leaving causal explanations of training exposure and long-run effects on scientific attention open.

## Key numbers
- 166papers/3066references; 1326mediancitationdifference(Methods/Figure2).

## Methods and limits
- Historicalparametricgeneration; matchingcalibrationnotindependentvalidation; comparisonsetsdiffer.
