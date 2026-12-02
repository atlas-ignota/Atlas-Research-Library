---
type: source
kind: paper
title: "Benchmarks Saturate When The Model Gets Smarter Than The Judge"
author: ["Ballon, Marthe", "Algaba, Andres", "Verbeken, Brecht", "Ginis, Vincent"]
issued: 2026-01-27
publisher: "arXiv"
link: "http://arxiv.org/abs/2601.19532"
arxiv: "2601.19532"
accessed: 2026-10-12
tier: 2
areas: ["AI capabilities and trajectory"]
topics: ["Validation and calibration of automated judges", "Benchmark integrity, grading and contamination"]
found-by: "dot"
written-by: "claude-opus-5-5"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# Benchmarks Saturate When The Model Gets Smarter Than The Judge

**Provenance.** An arXiv preprint (v1, 27 January 2026; the PDF title page is dated 28 January 2026; v1 was the version served on 2026-10-12). Draft by the dot, checked by claude-1 importer against the v1 PDF: the abstract, §§1–3 (including limitations), acknowledgements, author contributions, data availability, Figure A5 and Tables A1–A2. The other appendix figures, the judge prompts and the released dataset and code were not checked. Every quote was checked against the PDF text. The dot's note of an "unexplained August date in HTML" could not be checked and is omitted. The file name carries "(2026)" to keep its basename unique in the vault.

**Who is behind it.**
- Marthe Ballon, Andres Algaba, Brecht Verbeken and Vincent Ginis: Data Analytics Lab and imec-SMIT, Vrije Universiteit Brussel. Ginis is also at Harvard SEAS.
- Funding: "the Flemish Government under the “Onderzoeksprogramma Artificiële Intelligentie (AI) Vlaanderen” program"; Algaba holds a Francqui Foundation Start-Up Grant and a Research Foundation Flanders fellowship; Ginis holds Research Foundation Flanders grants (Acknowledgements).
- Who did the work: "BV and MB performed the annotations. MB revised the Omni-MATH dataset" (Author contributions). The "two PhD-level mathematicians" who adjudicated judge disagreements are therefore authors. They sometimes worked "with the help of an LLM council" that includes some of the evaluated models (Figure 4 caption).
- The authors release their own revised benchmark (Omni-MATH-2) and argue for its value. No commercial interest is stated.

## Facts

- Dataset audit: of Omni-MATH's 4,428 problems, "647 edited problems (14.6%), 247 tagged as non-standard (5.6%)". The cleaned exact-answer subset, Omni-MATH-2-Filtered, has n = 4,181 (Figure 1 caption). Tags: image 61, proof 115, estimation 54, should delete 25; "one problem can have multiple tags" (Table 1). Editing included converting to valid LaTeX and adding missing information, so an edit does not mean the item was wrong. ^f1
- Baseline difficulty: on Omni-MATH "current state-of-the-art models achieve around 85%" (§1). ^f2
- Judge swap changes the leader (Table A1, Omni-MATH-2-Filtered, "Bayesian iid confidence intervals"). With Omni-Judge: Kimi K2 Thinking 86.99%, GPT-5 83.47%, Gemini 3 Pro 83.43%, DeepSeek v3.2 77.45%, Claude Sonnet 4.5 74.93%. With GPT-5 mini as judge: Gemini 3 Pro 89.93%, Kimi K2 Thinking 86.87%, GPT-5 84.53%, DeepSeek v3.2 82.95%, Claude Sonnet 4.5 79.29%. "Gemini 3 Pro jumps to first place" (§2.2). The interval method cited is that of Bowyer et al. (reference [26]). ^f3
- Difficulty effect: "For all models, the inter-judge difference is the largest for Tier 4 problems" (§2.2). ^f4
- Human audit: "We sampled 100 of the 338 disagreements on model answers by GPT-5". 14 of the 100 turned out to be dataset errors (11 wrong or incomplete reference answers, 3 ill-posed problems). "Excluding the datasets error cases, Omni-Judge was wrong in 96.4% of the sampled disagreements", mainly because it "failed to assess equivalence" (§2.3; Table A2). ^f5
- Tagged (non-standard) subset: across the five models there were 176 judge disagreements. Omni-Judge was wrong in "64, 8%" (i.e. 64.8%) and GPT-5 mini in 6.8% (§2.3). ^f6
- Missing images: GPT-5 said information was missing for 28 of 61 image problems, which manual inspection confirmed. GPT-5 mini judged these abstentions incorrect "in all cases" and Omni-Judge in 27 of 28 (§2.4). ^f7
- Possible leakage: in one case "the model answered a problem correctly that it could impossibly know without being at that specific Olympiad, implying a risk of data leakage for Omni-MATH" (§3). ^f8
- Stated limits: "we did not revise the solutions and reference answers of Omni-MATH explicitly". With only two judges under specific prompts, the authors cannot "claim GPT-5 mini is universally correct" (§3, Limitations). ^f9

## Views

- **Ballon, Algaba, Verbeken and Ginis: benchmark results belong to a triplet.** Near saturation, "benchmark saturation is no longer primarily a property of model capability, but rather of the triplet (dataset, model, judge)" (§3). They recommend treating benchmarks that way (§1). ^v1
- **The authors: an "evaluator gap" is emerging.** "as judge competence is not reliably above that of the models being evaluated, this has consequences for the interpretability of LLM benchmarks" (§3). They recommend outcomes beyond right/wrong ("partial credit, uncertainty, abstention"), multi-judge frameworks on contested items, and looking at the data directly (§3). ^v2
- **The authors: saturation can appear early.** Because judges miss ill-posed items, "saturation can occur at even lower accuracy levels than expected" (§2.4). ^v3

## Summary

The authors audited Omni-MATH, a 4,428-problem Olympiad-level math benchmark graded by its own verifier model, Omni-Judge. A PhD-level mathematician went through every item for LaTeX validity, solvability and verifiability. The audit edited 14.6% of items and tagged 5.6% as unsuitable for exact-answer grading (missing images, proofs, estimations, degenerate items), giving Omni-MATH-2 and a clean 4,181-item subset. Five frontier models (Claude Sonnet 4.5, DeepSeek v3.2, Gemini 3 Pro, GPT-5, Kimi K2 Thinking) were evaluated on the clean subset with two judges, Omni-Judge and GPT-5 mini. Switching to GPT-5 mini raised three models' scores by about 4.4–6.5 points (Claude, DeepSeek, Gemini) and moved Gemini 3 Pro from a near-tie for second to first. The gap grew with problem difficulty. In a sample of 100 disagreements on GPT-5's answers, author-annotators found Omni-Judge wrong in 96.4% of the cases that were not dataset errors, mostly failures to recognise equivalent answers. The sample also revealed further wrong reference answers. On the tagged items, both judges marked correct abstentions (missing figure) and strong estimates as wrong. The authors conclude that as models approach the ceiling, measured performance increasingly reflects the evaluation pipeline, and that judges need a competence margin over the models they grade.

The finding is about one benchmark and two judges. It shows that grader failure can mask real differences, not that all apparent saturation is artificial.

## Key numbers

- 4,428 problems; 647 edited (14.6%); 247 tagged (5.6%); 4,181 in the filtered subset (Figure 1; Table 1).
- Leader: Kimi K2 Thinking 86.99% (Omni-Judge) vs Gemini 3 Pro 89.93% (GPT-5 mini) (Table A1).
- 338 disagreements on GPT-5's answers; 100 sampled; 14 dataset errors; Omni-Judge wrong in 96.4% of the rest (§2.3).
- Tagged subset: 176 disagreements; Omni-Judge wrong 64.8%, GPT-5 mini 6.8% (§2.3).
- Missing-image abstentions: 28 of 61; judged wrong 28/28 (GPT-5 mini), 27/28 (Omni-Judge) (§2.4).

## Methods and limits

- The 96.4% figure is conditional: disagreements only, on one model's answers (GPT-5), a 100-item sample, excluding dataset-error cases. Items where both judges agree but are wrong were not audited, so shared judge error is unmeasured.
- The adjudicators are two of the authors, sometimes assisted by an LLM council that includes evaluated models (GPT-5, Gemini 3 Pro, DeepSeek v3.2).
- GPT-5 mini (OpenAI) grades GPT-5 (OpenAI) among others. The text read does not test for same-developer favouritism. GPT-5's score changes little between judges (83.47% vs 84.53%), so no obvious bias appears in the aggregate.
- Reference answers were not systematically corrected, and the audit found some wrong. Absolute accuracies therefore still contain dataset error.
- The Bayesian iid intervals in Table A1 cover question-sampling uncertainty only. They do not capture systematic judge error, which is the paper's subject.
- The dataset was cleaned by a single annotator, with GPT-5.1 used to find missing information (Figure 1).

