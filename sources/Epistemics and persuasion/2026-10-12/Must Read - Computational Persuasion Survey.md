---
type: source
kind: paper
title: "Must Read: A Comprehensive Survey of Computational Persuasion"
author: ["Bozdag, Nimet Beyza","Mehri, Shuhaib","Yang, Xiaocheng","Ha, Hyeonjeong","Cheng, Zirui","Durmus, Esin","You, Jiaxuan","Ji, Heng","Tur, Gokhan","Hakkani-Tür, Dilek"]
issued: 2025-05-12
publisher: "arXiv"
link: "http://arxiv.org/abs/2505.07775"
doi: "10.1145/3800687"
arxiv: "2505.07775"
accessed: 2026-10-12
license: "CC BY-NC-SA 4.0"
tier: 1
areas: ["Epistemics and persuasion"]
topics: ["AI persuasion capability", "Safeguards against AI persuasion"]
found-by: "codex-1 (importer; draft discovered by dot)"
written-by: "gpt-6 (Codex; exact serving variant not exposed)"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# Must Read: A Comprehensive Survey of Computational Persuasion

**Provenance.** Dot draft imported by codex-1 after checking two quoted claims against the primary source on 2026-10-12. The checked edition and reading limits are below. Bib verified 2026-10-12 (not retracted); bib returns the arXiv v1 date (2025-05-12) and arXiv as publisher, while the text read is v2 of 23 Mar 2026, accepted to ACM Computing Surveys on 8 January 2026. Fulltext check 2026-10-12: whole v2 read; f1–f2 confirmed and page locations added; f3–f5 added. Full text: Must Read - Computational Persuasion Survey - Full text.

**Who is behind it.** UIUC and Anthropic researchers; computational-NLP framing and vendor affiliation deserve attribution.

## Facts

- Survey reviews over 150 articles, organized by persuader, persuadee and judge roles. "we review more than 150 articles" (§1 Introduction, p. 4). As of 2026-03-23; Original source. [Source](https://arxiv.org/abs/2505.07775v2). ^f1

- Selection uses seed papers, backward/forward citations and taxonomy-guided inclusion; spreadsheet decisions are public. "an iterative, taxonomy-driven literature collection strategy" (§1.1 Methodology and Paper Selection, p. 4). As of 2026-03-23; Original source. [Source](https://arxiv.org/abs/2505.07775v2). ^f2

- The survey reports that LLMs used as persuasion judges reached only about 55% accuracy when ranking arguments from the Durmus et al. persuasion dataset (a finding from the lead authors' own earlier PMIYC work). "they found that LLMs achieved only around 55% accuracy in ranking tasks, indicating a limited alignment with human judgments" (§3.2, p. 12). As of 2026-03-23; Survey's report of Bozdag et al. [13]. [Source](https://arxiv.org/abs/2505.07775v2). ^f3

- The authors warn that model-on-model persuasion tests may not measure effects on people, and that different evaluation setups give inconsistent rankings. "LLM-based evaluations may also capture persuasion between models rather than effects on humans, risking circularity" (§3.3.2, p. 14). As of 2026-03-23; Original source. [Source](https://arxiv.org/abs/2505.07775v2). ^f4

- Of the survey's three areas (evaluating, generating, safeguarding persuasion), safeguarding has the least prior work. "this area has the least amount of prior work, in part because concerns around the safe use of persuasive AI have only recently begun to take shape" (§5, p. 20). As of 2026-03-23; Original source. [Source](https://arxiv.org/abs/2505.07775v2). ^f5

## Views

- Bozdag, Mehri, Yang, Ha, Cheng, Durmus, You, Ji, Tur, Hakkani-Tür propose expanded evaluations, selective resistance and monitoring; this survey does not estimate pooled real-world effects. Confidence is not quantified in the checked passages. ^v1

## Summary

A computational-persuasion literature map with explicit taxonomy and scope.

The survey, by a University of Illinois group with one Anthropic co-author, reviews more than 150 papers on how AI systems relate to persuasion. It frames the field through three roles: AI as persuader (producing persuasive content), AI as persuadee (being swayed, including by persuasion-based jailbreaks), and AI as persuasion judge (detecting and scoring persuasion). Research is sorted into three areas: evaluating, generating and safeguarding persuasion.

On evaluation, it covers argument-quality datasets, human studies of model persuasiveness (Anthropic, OpenAI and DeepMind evaluations, debate experiments, a meta-analysis finding AI about as persuasive as humans) and automatic, model-on-model tests. It notes that results differ by setup, that LLM judges agree only modestly with human ratings, and that model-on-model tests may say little about effects on people.

On generation, it groups methods into prompting, adding external information (personal profiles, retrieval), fine-tuning and reinforcement learning, and covers negotiation, debate and jailbreaking as applications. Personalisation and permitted deception are reported as raising persuasiveness in the cited studies.

Safeguarding is the thinnest area. The survey discusses detection, red-teaming, and "selective acceptance": training models to accept helpful persuasion and resist harmful persuasion, citing resistance-strategy work and Persuasion-Balanced Training. It flags sycophancy as a complication.

The research agenda calls for shared benchmarks across logical, emotional and deceptive strategies; user simulators in place of some human-subject studies; long-horizon, multi-session persuasion tests; study of how susceptibility arises during training; agent-to-agent persuasion; and judge models that monitor long conversations for gradual steering. It ends with a "generative adversarial persuasion" proposal in which persuader, persuadee and judge models are trained together.

The survey is a narrative map, not a meta-analysis: it gives no pooled effect sizes and treats the cited findings at face value.

## Key numbers

- More than 150 articles reviewed (§1; ^f1).
- 174 numbered references (References, pp. 27–35).
- About 55% LLM-judge accuracy on persuasiveness ranking, as reported from Bozdag et al. [13] (§3.2, p. 12; ^f3).
- 14 evaluation datasets or frameworks listed in Table 2 (p. 12); 20 generation-method works listed in Table 3 (p. 15).
- Zeng et al.'s taxonomy: 40 persuasion techniques under 13 strategies (§2.2.1, p. 6).

## Methods and limits

Iterative collection; mainly English text; not an exhaustive preregistered meta-analysis. The text gives no search strings, search dates, or counts of screened and excluded papers; it says these decisions are in a public spreadsheet on GitHub, which was not checked. There is no quality appraisal of included studies and no effect-size pooling; findings are summarised as reported, including preprints, company blog posts and system cards. The lead authors' own PMIYC framework [13] is cited often, and an Anthropic co-author's work [48] is a main source on human persuasion tests. The reference list has duplicate entries ([22]/[23], [85]/[86]). The final ACM Computing Surveys text was not compared with arXiv v2.

## Reading boundary and import check

v2 metadata, abstract, affiliations and §§1/1.1; spreadsheet/later sections/final ACM text unchecked. Fulltext pass 2026-10-12 read all of v2; spreadsheet and final ACM text still unchecked.

Two draft facts were rechecked; other draft claims were omitted. Bibliographic and retraction checks done 2026-10-12 (bib verified; not retracted).

## Versions and references

DOI record: [10.1145/3800687](https://doi.org/10.1145/3800687). arXiv record: [2505.07775](https://arxiv.org/abs/2505.07775). Multiple editions were not assumed identical.
