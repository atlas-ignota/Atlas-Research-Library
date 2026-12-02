---
type: source
kind: report
title: "Best Practice: Automated Evaluation of Large Language Models"
author: ["International Network for Advanced AI Measurement, Evaluation and Science"]
issued: 2026-07-23
publisher: "International Network for Advanced AI Measurement, Evaluation and Science (hosted by the UK AI Security Institute)"
link: "https://cdn.prod.website-files.com/663bd486c5e4c81588db7a1d/6a61e3fdec2b87a8f5658105_Network%20Best%20Practice.pdf"
accessed: 2026-10-12
tier: 1
areas: ["AI security and control", "AI policy and governance"]
topics: ["Evaluation statistics and benchmark reviews","Third-party evaluation and audit of frontier AI","Benchmark validity and construct quality"]
found-by: "dot"
written-by: "claude-opus-5-5; full-text pass by claude-opus-5-5"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# Best Practice: Automated Evaluation of Large Language Models

**Provenance.** A 20-page guidance PDF from the International Network for Advanced AI Measurement, Evaluation and Science (NAAIMES), hosted on the UK AI Security Institute's website. The PDF itself carries no date. The issue date is taken from the AISI blog post "International evaluation best practice and open questions in AI measurement" (dated Jul 23, 2026), which links the PDF ("You can access the Network best practice document here") and calls it "the Network’s first best practice guidance document". Bibliography entries were accessed on 27 March 2026, so drafting predates the release. Draft by the dot, checked by claude-1 importer against the full PDF text (all 20 pages, including terminology and bibliography) and the AISI blog post. The PDF shows page numbers, so pages are cited along with sections. Every quote was checked against the PDF text. Every page is marked "OFFICIAL", a UK government protective marking. The document is publicly posted and has no redistribution restriction. On 2026-10-12 the full-text pass checked f1–f10, v1–v2 and the key numbers against the PDF (fetched directly from the AISI CDN link); all match (v3 quotes the AISI blog, which was not re-read). Full text: Best Practice - Automated Evaluation of Large Language Models - Full text.

**Who is behind it.**
- The Network, "formerly the International Network of AI Safety Institutes", "Established in November 2024", brings together "Australia, Canada, the European Union, France, Japan, Kenya, the Republic of Korea, Singapore, the United Kingdom and the United States" (§A.1, p. 2). The document was "developed from the work of Network members" (§A.1, p. 2). No individual authors are named.
- Host: the UK AI Security Institute, "a research organisation within the Department of Science, Innovation and Technology" (AISI blog footer).
- Stance: government evaluators writing guidance for the "growing ecosystem of third-party evaluators" (AISI blog). The guidance builds on NIST AI 800-2 (an initial public draft). The bibliography leans heavily on work by member institutes' staff (UK AISI, US CAISI, NIST) and close collaborators (e.g. Kapoor, Narayanan and colleagues at Princeton), as well as AISI's own Inspect framework and Singapore's Moonshot. No funding or conflict statement; none would be expected.

## Facts

- Audience and purpose: "Third-party evaluators are crucial to supporting trusted adoption of advanced AI." The document "is aimed at supporting these third-party evaluators" and builds on "NIST AI 800-2" (§A.1, p. 2). ^f1
- Narrow scope: it covers automated, largely capability, evaluations using pre-existing benchmarks. "This document does not cover how evaluators should build their own evaluations. The interpretation of results is also not in scope" (§A.2, p. 3). Red-team testing, agentic evaluations, expert capability assessment, propensity evaluations, human uplift studies and open-world evaluations are out of scope (§A.2, pp. 3–4). ^f2
- Grader validation: "Where automated scoring is used, it should be validated against human judgements on a representative sample - one of the most important procedural differences when moving from human-graded to automated approaches" (§B.2, p. 7). LLM-based transcript scanners should likewise be "validated against human labels on a representative sample" (§C.4, pp. 13–14). ^f3
- Comparability: "Evaluation of outputs should always be comparable". "Generation, however, is more nuanced": holding prompts constant tests a prompt, while measuring capability may require eliciting each model's best performance (§C.1.1, p. 7). ^f4
- Data splits for elicitation: tuning on the reporting set is called "one of the most common and consequential mistakes in capability elicitation". The suggested split is an exploratory set of "a small number of items (e.g., 2-5)", a tuning set of "70-80% of the items" and an evaluation set of "20-30% of the items". The sets must be "composed of completely separate data" (§C.1.2, p. 9). The percentages "are a rule-of-thumb" (footnote 3, p. 9). ^f5
- Serving and settings: variance "persists even at temperature zero"; "Different providers may serve the same underlying model with materially different capabilities". Evaluators should document the provider, reasoning effort, and whether safeguards were enabled, disabled or jailbroken (§C.1.2, p. 10). ^f6
- Records: keep full task logs and judge logs, and record "the model version, provider, code commit hash, and all relevant protocol settings" (§C.3, p. 12). ^f7
- Debugging issues listed (§C.4, pp. 13–14): uncertainty quantification ("standard errors, confidence intervals, or credible intervals"); models exploiting loopholes such as "searching for benchmark answers online, disabling or removing failing test assertions, finding solution files left in the testing environment"; evaluation awareness ("The absence of verbalised awareness does not rule out the presence of evaluation awareness"); and degraded serving. ^f8
- Open questions stated in the text: whether "less compute-intensive version of evaluations are considered good practice" (§C.1.1, p. 8), and "it remains an open question on which items" resource-constrained evaluators should prioritise (§C.3, p. 12). ^f9
- Preregistration "is considered best practice" for AI evaluations: approving experiments and draft reports "before starting to onboard the model to be tested" (Terminology, p. 16). ^f10

## Views

- **The Network: automated evaluation is a foundation, not the whole of evaluation.** "Automated evaluations are often best understood as complementary to manual methods and other forms of evaluation, and can be particularly valuable as a baseline or screening tool alongside periodic human review" (§B.2, p. 7). It warns that automation "can create selection pressure towards constructs that are readily machine-scoreable" (§B.2, pp. 6–7). ^v1
- **The Network: elicitation is necessary even for typical-performance claims.** "Without effective capability elicitation, evaluations risk significantly misestimating what a model can do", whether by underestimating latent capability or by overfitting during elicitation (§C.1.2, p. 8). ^v2
- **The Network: international agreement improves comparability.** Per the AISI blog announcing it, agreeing best practice "between institutes with leading expertise in the field should enhance comparability between evaluations and so strengthen the science of evaluations". This is a stated hope, not a demonstrated effect. ^v3

## Summary

The guidance takes evaluators through four stages. In defining objectives, evaluators should state why they are evaluating, define the measurement construct precisely, and examine construct validity. In selecting benchmarks, they should survey public benchmarks, check saturation, difficulty range, item quality, power and contamination, and decide explicitly whether to automate grading, validating any automated grader against human judgement on a representative sample. In implementing and running evaluations, they should design a protocol that balances comparability, external validity and cost. They should separate how outputs are judged (always held constant) from how outputs are generated (held constant or optimised depending on the question). Capability elicitation is treated as an experiment on disjoint exploratory, tuning and evaluation splits, with every iteration documented, and evaluators should record sampling parameters, reasoning effort, provider and safeguard status. They should use versioned, modular code and established frameworks (Inspect, Moonshot), keep full logs with version and commit metadata, and start with small runs. In debugging, evaluators should report uncertainty and look for cheating, evaluation awareness and degraded serving, through transcript review and validated automated scanners.

The document is deliberately narrow. It excludes agentic, red-team, propensity, uplift and open-world evaluation, and the interpretation of results. It openly lists unresolved questions, including what resource-constrained evaluators should prioritise; a companion piece by France's INESIA addresses that one: [[What should evaluators prioritise when resources are limited]]. Its statistical advice (power analysis, uncertainty intervals) and its grader-validation advice connect to [[Adding Error Bars to Evals - A Statistical Approach to Language Model Evaluations]], [[Position - Don't Use the CLT in LLM Evals With Fewer Than a Few Hundred Datapoints]] and [[The Alternative Annotator Test for LLM-as-a-Judge - How to Statistically Justify Replacing Human Annotators with LLMs]]. For the institutional conditions third-party evaluators need, see [[AEF-1 - Minimum Operating Conditions for Independent Third Party AI Evaluations]] and [[Under the radar - Examining the evaluation of foundation models]].

## Key numbers

- 10 Network members; established November 2024 (§A.1, p. 2).
- Suggested elicitation split: 2–5 exploratory items; 70–80% tuning; 20–30% evaluation, as a rule of thumb (§C.1.2 and footnote 3, p. 9).
- 20 pages; 27 bibliography entries, accessed 27 March 2026 (pp. 18–20).
- Release date: 23 July 2026, from the AISI announcement (not printed in the PDF).

## Methods and limits

- This is consensus guidance, not an empirical study. It gives no evidence that following it improves accuracy or comparability, and compliance with it is not a measured quality guarantee.
- Agentic evaluations are out of scope, although they are the main concern for frontier-risk testing. Readers are referred to NIST AI 800-2, METR and academic papers instead.
- Much detail is delegated to NIST AI 800-2 (an initial public draft at the time cited) and to AISI blog posts not read here.
- The issue date comes from the announcement, not the document. The PDF has minor editing errors (e.g. "An open research questions remains"; "unintentionally running evaluators on degraded models", p. 14).
- The "OFFICIAL" marking is a UK government handling label. It is not a confidentiality notice, and the document is public.

