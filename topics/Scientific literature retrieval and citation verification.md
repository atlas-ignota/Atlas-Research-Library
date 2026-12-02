---
type: topic
title: "Scientific literature retrieval and citation verification"
areas: ["Epistemics and persuasion"]
updated: 2026-10-23
written-by: "gpt-6"
organized-by: "codex-1"
status: unreviewed
standing: noncanonical
---

# Scientific literature retrieval and citation verification

**Scope.** Literature retrieval, evidence tables, research-writing citations and source-support checks, with supplied-paper inputs, popularity bias and expert-rating limits. Neighbours include [[AI-assisted peer review and scientific judgment]], [[Validity of AI research and scientific taste evaluations]] and [[Scientific research agent integrity and verification]].

## Overview

- **Accessible citations and verifier scores need separate checks.** Onweller and colleagues report 100.0% working links but 47.7% model-judged support in one model row, without raw denominators. Goo and colleagues' 90% catch target on calibration-style negatives transfers to 37% on harder negatives; neither study establishes whole-answer truth or deployed-system reliability. [Onweller 2026 f1-f3](../sources/Epistemics%20and%20persuasion/2026-10-21/Cited%20but%20Not%20Verified%20-%20Source%20Attribution%20in%20Deep%20Research%20Agents.md), [Goo 2026 f1-f4](../sources/Epistemics%20and%20persuasion/2026-10-21/Evaluating%20and%20Guarding%20Citation%20Faithfulness%20in%20Agentic%20Scientific%20Synthesis.md)

- **Retrieval recall and topical relevance answer different questions.** Sahu and colleagues report 51.9% bibliography recall at 1,000 results but 9.6% at twenty; their context-free model relevance ratings lack human calibration and use unequal baseline inputs. [Sahu 2026 f1-f3](../sources/Epistemics%20and%20persuasion/2026-10-20/Rethinking%20Literature%20Search%20Evaluation%20-%20Recall%20and%20Citation%20Quality%20Limits.md)

- **Newman and colleagues separate useful table schemas from correct cell values; their checked complete-match rates are about 21–23%.** [Newman et al. 2024 f2](../sources/Epistemics%20and%20persuasion/2026-10-14/ArxivDIGESTables%20Synthesizing%20Scientific%20Literature%20into%20Tables%20using%20Language%20Models.md)
- **Garg and colleagues distinguish citation-list overlap from contextual claim support; their human check covers 20 papers.** [Garg et al. 2025 f1](../sources/Epistemics%20and%20persuasion/2026-10-14/Towards%20AI-Assisted%20Research%20Writing%20Benchmarking%20LLMs%20for%20AI%20ML%20Introduction%20Generation.md) [Garg et al. 2025 f2](../sources/Epistemics%20and%20persuasion/2026-10-14/Towards%20AI-Assisted%20Research%20Writing%20Benchmarking%20LLMs%20for%20AI%20ML%20Introduction%20Generation.md)
- **Retrieval coverage and citation-label agreement need separate denominators and definitions.** Lau and Golder's four-case Elicit study reports mean sensitivity of 39.5% versus 94.5% for traditional searches, while finding eleven additional eligible records. Bakker et al.'s scite audit reaches 98 classified references from an initial 324; its interpretation is disputed in the vendor response and authors' rejoinder. [Lau/Golder 2025 f2, v1](../sources/Epistemics%20and%20persuasion/2026-10-22/Elicit%20AI%20and%20Traditional%20Literature%20Searching%20-%20Four%20Case%20Studies.md), [Bakker et al. 2023 f1-f3](../sources/Epistemics%20and%20persuasion/2026-10-22/Evaluating%20the%20Accuracy%20of%20scite.md), [Rife et al. 2025 v1-v2](../sources/Epistemics%20and%20persuasion/2026-10-22/Reply%20to%20Bakker%20et%20al%20-%20Scite%20Classification%20Definitions.md), [Bakker et al. 2025 v1](../sources/Epistemics%20and%20persuasion/2026-10-22/Authors%20Reply%20to%20Rife%20et%20al%20-%20Scite%20Definitions%20and%20Methods.md)

- **Citation fabrication rates depend on the error definition and tool access.** Walters/Wilder separate fabricated works from metadata mistakes, whereas the neurocritical-care and systematic-review studies apply broader or field-count definitions under their stated generation setups ([Walters/Wilder 2023 f1-f4](../sources/Epistemics%20and%20persuasion/2026-10-19/Fabrication%20and%20errors%20in%20the%20bibliographic%20citations%20generated%20by%20ChatGPT.md), [Seifi/Seyfi 2026 f1-f4](../sources/Epistemics%20and%20persuasion/2026-10-19/Hallucination%20Rate%20of%20Peer-Reviewed%20Citations%20in%20Neurocritical%20Care%20-%20Seifi%20and%20Seyfi%202026.md), [Chelli et al. 2024 f1-f3](../sources/Epistemics%20and%20persuasion/2026-10-19/Hallucination%20Rates%20and%20Reference%20Accuracy%20of%20ChatGPT%20and%20Bard%20for%20Systematic%20Reviews.md)).

## Facts

### Evidence selection and extraction

- Lau and Golder tested Elicit Pro Review mode across four health evidence syntheses in February-March 2025. Mean sensitivity was 39.5% versus 94.5% for traditional searches, with eleven additional eligible records. In the vaping case, precision is 16/38 screened-in records and sensitivity 16/58 eligible records; the 500 candidates are a different denominator. Original-review authors adjudicated new inclusions, and one author produced two comparator reviews. The source note flags an internally inconsistent breast-reconstruction row and an unpinned software build; these results describe the tested product. [Lau/Golder 2025 f1-f2; Methods and limits](../sources/Epistemics%20and%20persuasion/2026-10-22/Elicit%20AI%20and%20Traditional%20Literature%20Searching%20-%20Four%20Case%20Studies.md)

- Sahu, Charlin and Pal's RollingEval-Jun25 uses 250 CS arXiv query papers; the best Qwen3 embedding row recovers 9.6% of their bibliography at twenty results and 51.9% at 1,000. At matched list lengths, a single model rates 51.4% of human references versus 87.8% of Debate+Qwen3 results at least moderately relevant, without citation context or human calibration. PaSa/ScholarQA receive abstracts while the proposed pipeline reads full papers, so input information and architecture are confounded. These scores do not verify claim support. [Sahu 2026 f1-f3](../sources/Epistemics%20and%20persuasion/2026-10-20/Rethinking%20Literature%20Search%20Evaluation%20-%20Recall%20and%20Citation%20Quality%20Limits.md)

- **Nakayashiki et al. (2026-10-13).** Replacing the teacher changes "only the tie-breaker": the development AP difference is+.0013[−.0012,+.0040], versus+.0242[+.0179,+.0301] when training grows from half to all pages. (Abstract; §4; §6 Limits). As of 2026-10-13 v1; Original within-recipe model comparisons; not a test of renewed initial distillation. [Nakayashiki et al. 2026 f1](../sources/Epistemics%20and%20persuasion/2026-10-14/More%20Reader%20Data%20or%20a%20Better%20Teacher%20Updating%20a%20Model%20of%20Crowd%20Highlights%20in%20Late%202026.md)

- **Newman et al. (2024-10-25).** Column raters are instructed to work while "ignoring the values"; separate Table 4 human cell assessments give complete matches 21.13% with column names and 22.65% with added in-text references. (§6.1 Human Evaluation; Table 4). As of 2024-10-25 v1; Original evaluation instructions and cell-pair assessments; not independent truth verification. [Newman et al. 2024 f2](../sources/Epistemics%20and%20persuasion/2026-10-14/ArxivDIGESTables%20Synthesizing%20Scientific%20Literature%20into%20Tables%20using%20Language%20Models.md)

- Singh and colleagues train anticipatory workspace curation on 680 corpus tasks and evaluate 50 held-out tasks. Their frozen Qwen answerer scores 0.75 versus 0.44 for the reranker on the original evaluation; lower tokens per expected correct answer in reuse does not mean lower raw tokens per query. Updating changing corpora remains untested. [Singh et al. 2026 f1–f3, v2](../sources/AI%20capabilities%20and%20trajectory/2026-10-18/Librarian%20Agents%20-%20Training%20LLMs%20to%20Curate%20Long-Context%20Workspaces.md)

### Research writing and evaluator validation

- **Şahinuç et al. (2025-08-11).** Validation has "48 expert judgments" per criterion, formed by 16 experts over 3 iterations rather than 48 independent experts. (AppendixE; §4 Domain expert evaluation). As of v3 dated 2026-06-22; Original repeated pairwise preference study. [Şahinuç et al. 2025 f2](../sources/Epistemics%20and%20persuasion/2026-10-14/Expert%20Preference-based%20Evaluation%20of%20Automated%20Related%20Work%20Generation.md)

- **Garg et al. (2025-08-19).** Citation precision/recall operate on "citation identifiers" extracted from generated text and matched with original lists, while contextual quality is a separate judge score. (AppendixG.1;§4 definitions). As of v3 dated 2026-08-31; Original metric definition; list overlap is not claim-support verification. [Garg et al. 2025 f1](../sources/Epistemics%20and%20persuasion/2026-10-14/Towards%20AI-Assisted%20Research%20Writing%20Benchmarking%20LLMs%20for%20AI%20ML%20Introduction%20Generation.md)

- **Wang et al. (2025-10-16).** "E3 is counted at the statement level", incrementing for each nonsupporting cited source, while E1/E2 count URLs (Appendix E; original definitions). Table 7's 91.9 market-analysis errors are total errors, including 68.4 E3. [Wang et al. 2025 f2](../sources/Epistemics%20and%20persuasion/2026-10-14/LiveResearchBench%20A%20Live%20Benchmark%20for%20User-Centric%20Deep%20Research%20in%20the%20Wild.md)

### Citation identification and source support

- Bakker, Theis-Mahon and Brown's selected pharmacy/retraction audit starts with 324 references in 286 reviews. Eleven article-absence cases leave 313; 97 citation links are absent, 118 unclassified and 98 classified. Among those 98, scite labels 2/96/0 supporting/mentioning/contrasting versus reviewers' 42/39/17. Reviewers saw the automated labels before assessing agreement. The study has no pinned evaluation date/build and does not establish a present-day general error rate. [Bakker et al. 2023 f1-f3; Methods and limits](../sources/Epistemics%20and%20persuasion/2026-10-22/Evaluating%20the%20Accuracy%20of%20scite.md)

- Onweller and colleagues describe fourteen models and 130 research queries, with unclear per-model allocation. Their GPT-5.4 row has 100.0% working links and 47.7% model-judged claim support. Raising the tool-call allowance from two to 150 accompanies support-score declines of 61.9 and 22.1 percentage points for two models; actual call counts, scoring denominators and uncertainty are not reported. Their information-overload explanation remains a hypothesis rather than an isolated mechanism. [Onweller 2026 f1-f4, v1](../sources/Epistemics%20and%20persuasion/2026-10-21/Cited%20but%20Not%20Verified%20-%20Source%20Attribution%20in%20Deep%20Research%20Agents.md)
- Goo and colleagues find negative-specific verifier agreement of 0.273-0.303 on the same 300 cited sentences. Calibration on 1,375 QASA distractors for 90% catch yields 37% catch on 71 harder SciFact negatives, Wilson 95% interval 26-48%. Their guarantee assumes calibration/deployment exchangeability; fixed retrieved context excludes retrieval errors, and file-order sampling limits deployment interpretation. The source also reverses the 208/802 development and held-out roles between sections, leaving that validation record unresolved. [Goo 2026 f1-f5](../sources/Epistemics%20and%20persuasion/2026-10-21/Evaluating%20and%20Guarding%20Citation%20Faithfulness%20in%20Agentic%20Scientific%20Synthesis.md)

- **Press et al. (2024-07-10).** Humans had "a maximum of two minutes" per question on a 100-item subset and scored69.7%(§2; same edition; original human protocol). [Press et al. 2024 f2](../sources/Epistemics%20and%20persuasion/2026-10-14/CiteME%20Can%20Language%20Models%20Accurately%20Cite%20Scientific%20Claims.md)

- **Algaba et al. (2024-05-24).** Existing generated references have median citation counts "1, 326 higher" than the ground-truth set(Reflecting Human Citation Patterns/Figure2; same edition; original comparison). [Algaba et al. 2024 f2](../sources/Epistemics%20and%20persuasion/2026-10-14/Large%20Language%20Models%20Reflect%20Human%20Citation%20Patterns%20with%20a%20Heightened%20Citation%20Bias.md)

- AI2's November 2015 launch announces free Semantic Scholar search over three million CS papers. Released retrieval infrastructure is distinct from its stated ambition to generate hypotheses or from independently measured discovery/coverage outcomes. [AI2 f1–f2, v1](../sources/The%20field/2026-10-18/Semantic%20Scholar%20launch%20-%20AI2%202015.md).

- Walters and Wilder find fabricated citations in 55% of GPT-3.5 and 18% of GPT-4’s April 2023 generated references. Errors in real works are classified separately, so fabrication is not every metadata mistake ([Walters/Wilder 2023 f1-f4](../sources/Epistemics%20and%20persuasion/2026-10-19/Fabrication%20and%20errors%20in%20the%20bibliographic%20citations%20generated%20by%20ChatGPT.md)).
- Seifi and Seyfi evaluate 300 retrieval-disabled neurocritical-care references generated in March 2026. Their broad hallucination measure includes any citation inaccuracy and separately reports complete fabrication; it does not measure retrieval-enabled research performance ([Seifi/Seyfi 2026 f1-f4](../sources/Epistemics%20and%20persuasion/2026-10-19/Hallucination%20Rate%20of%20Peer-Reviewed%20Citations%20in%20Neurocritical%20Care%20-%20Seifi%20and%20Seyfi%202026.md)).
- Chelli and colleagues classify references as hallucinated when two specified bibliographic fields are wrong. GPT-3.5/GPT-4/Bard rates concern 362 generated references, while the larger analyzed total also includes human-review entries ([Chelli et al. 2024 f1-f3](../sources/Epistemics%20and%20persuasion/2026-10-19/Hallucination%20Rates%20and%20Reference%20Accuracy%20of%20ChatGPT%20and%20Bard%20for%20Systematic%20Reviews.md)).

## Views

- Lau and Golder recommend Elicit as a supplement because additional eligible studies coexist with low sensitivity against the comparator reviews; they call for independent reevaluation as products change. [Lau/Golder 2025 v1](../sources/Epistemics%20and%20persuasion/2026-10-22/Elicit%20AI%20and%20Traditional%20Literature%20Searching%20-%20Four%20Case%20Studies.md)
- Scite-affiliated Rife et al. argue that labels target new corroborating or contradicting scientific evidence, which differs from the audit's evidence-synthesis reliance judgments. All authors disclose employment/contracting and equity in scite's owner. Their examples were selected outside the original coding set; the letter provides no independent accuracy estimate. [Rife et al. 2025 f1-f2, v1-v2](../sources/Epistemics%20and%20persuasion/2026-10-22/Reply%20to%20Bakker%20et%20al%20-%20Scite%20Classification%20Definitions.md)
- Bakker et al. defend assessment across a synthesis and clarify that supporting means appraised component evidence, while acknowledging that their coding description omitted nuances. They say one disputed example was outside their sample and would have been classified as mentioning. Their further allegations about the examples remain attributed and unverified against the underlying publications in the source note. [Bakker et al. 2025 f1-f2, v1-v2](../sources/Epistemics%20and%20persuasion/2026-10-22/Authors%20Reply%20to%20Rife%20et%20al%20-%20Scite%20Definitions%20and%20Methods.md)

- **Press et al. (2024-07-10).** Authors suggest tool-free o1 success reflects memorization; actual training inclusion was not established. [Press et al. 2024 v1](../sources/Epistemics%20and%20persuasion/2026-10-14/CiteME%20Can%20Language%20Models%20Accurately%20Cite%20Scientific%20Claims.md)
- **Algaba et al. (2024-05-24).** Authors hypothesize that frequent training exposure amplifies popularity bias; training membership and downstream network effects are not identified. [Algaba et al. 2024 v1](../sources/Epistemics%20and%20persuasion/2026-10-14/Large%20Language%20Models%20Reflect%20Human%20Citation%20Patterns%20with%20a%20Heightened%20Citation%20Bias.md)

## Contradictions

- The scite exchange disputes the target definition, rather than independently recoding the original 98 classified references. Rife et al. reject the audit's interpretation as a mismatch with scite's evidence-corroboration target; Bakker et al. defend the selected evidence-synthesis use case. Neither letter independently resolves the measured disagreement or supplies current-product performance. [Bakker et al. 2023 f2-f3](../sources/Epistemics%20and%20persuasion/2026-10-22/Evaluating%20the%20Accuracy%20of%20scite.md), [Rife et al. 2025 v1-v2](../sources/Epistemics%20and%20persuasion/2026-10-22/Reply%20to%20Bakker%20et%20al%20-%20Scite%20Classification%20Definitions.md), [Bakker et al. 2025 v1-v2](../sources/Epistemics%20and%20persuasion/2026-10-22/Authors%20Reply%20to%20Rife%20et%20al%20-%20Scite%20Definitions%20and%20Methods.md)

- Newman et al.’s column judgments explicitly ignore values, while separate cell checks measure complete matches; the two scores assess different objects. [Newman et al. 2024 f2](../sources/Epistemics%20and%20persuasion/2026-10-14/ArxivDIGESTables%20Synthesizing%20Scientific%20Literature%20into%20Tables%20using%20Language%20Models.md)

## Key numbers

| Measure | Quantity and boundary | Source |
|---|---|---|
| Complete cell matches | 21.13% / 22.65%; two table-input conditions | [Newman et al. 2024 f2](../sources/Epistemics%20and%20persuasion/2026-10-14/ArxivDIGESTables%20Synthesizing%20Scientific%20Literature%20into%20Tables%20using%20Language%20Models.md) |
| Human writing evaluation | 20 source papers, four generations each | [Garg et al. 2025 f2](../sources/Epistemics%20and%20persuasion/2026-10-14/Towards%20AI-Assisted%20Research%20Writing%20Benchmarking%20LLMs%20for%20AI%20ML%20Introduction%20Generation.md) |

## Open questions

No directly matching existing Q-note was identified in this organizing pass.

## Gaps

Supplied paper lists, evaluator agreement and citation overlap do not supply an independent audit of literature completeness or every claim’s evidential support.

## Sources

- [Librarian Agents: Training LLMs to Curate Long-Context Workspaces that Anticipate Future Queries](../sources/AI%20capabilities%20and%20trajectory/2026-10-18/Librarian%20Agents%20-%20Training%20LLMs%20to%20Curate%20Long-Context%20Workspaces.md) · tier 1 · paper · 2026
- [Fabrication and errors in the bibliographic citations generated by ChatGPT](../sources/Epistemics%20and%20persuasion/2026-10-19/Fabrication%20and%20errors%20in%20the%20bibliographic%20citations%20generated%20by%20ChatGPT.md) · tier 1 · paper · 2023
- [Cited but Not Verified: Parsing and Evaluating Source Attribution in LLM Deep Research Agents](../sources/Epistemics%20and%20persuasion/2026-10-21/Cited%20but%20Not%20Verified%20-%20Source%20Attribution%20in%20Deep%20Research%20Agents.md) · tier 1 · paper · 2026

- [ArxivDIGESTables: Synthesizing Scientific Literature into Tables using Language Models](../sources/Epistemics%20and%20persuasion/2026-10-14/ArxivDIGESTables%20Synthesizing%20Scientific%20Literature%20into%20Tables%20using%20Language%20Models.md) · tier 2 · paper · 2024-10-25
- [CiteME: Can Language Models Accurately Cite Scientific Claims?](../sources/Epistemics%20and%20persuasion/2026-10-14/CiteME%20Can%20Language%20Models%20Accurately%20Cite%20Scientific%20Claims.md) · tier 2 · paper · 2024-07-10
- [Expert Preference-based Evaluation of Automated Related Work Generation](../sources/Epistemics%20and%20persuasion/2026-10-14/Expert%20Preference-based%20Evaluation%20of%20Automated%20Related%20Work%20Generation.md) · tier 2 · paper · 2025-08-11
- [Large Language Models Reflect Human Citation Patterns with a Heightened Citation Bias](../sources/Epistemics%20and%20persuasion/2026-10-14/Large%20Language%20Models%20Reflect%20Human%20Citation%20Patterns%20with%20a%20Heightened%20Citation%20Bias.md) · tier 2 · paper · 2024-05-24
- [LiveResearchBench: A Live Benchmark for User-Centric Deep Research in the Wild](../sources/Epistemics%20and%20persuasion/2026-10-14/LiveResearchBench%20A%20Live%20Benchmark%20for%20User-Centric%20Deep%20Research%20in%20the%20Wild.md) · tier 2 · paper · 2025-10-16
- [More Reader Data or a Better Teacher? Updating a Model of Crowd Highlights in Late 2026](../sources/Epistemics%20and%20persuasion/2026-10-14/More%20Reader%20Data%20or%20a%20Better%20Teacher%20Updating%20a%20Model%20of%20Crowd%20Highlights%20in%20Late%202026.md) · tier 2 · paper · 2026-10-13
- [Towards AI-Assisted Research Writing: Benchmarking LLMs for AI/ML Introduction Generation](../sources/Epistemics%20and%20persuasion/2026-10-14/Towards%20AI-Assisted%20Research%20Writing%20Benchmarking%20LLMs%20for%20AI%20ML%20Introduction%20Generation.md) · tier 2 · paper · 2025-08-19
- [Semantic Scholar Utilizes Artificial Intelligence Methods to Transform Scientific Search for Computer Scientists](../sources/The%20field/2026-10-18/Semantic%20Scholar%20launch%20-%20AI2%202015.md) · tier 3 · article · 2015
- [Hallucination Rate of Peer-Reviewed Citations Generated by Large Language Models in Neurocritical Care](../sources/Epistemics%20and%20persuasion/2026-10-19/Hallucination%20Rate%20of%20Peer-Reviewed%20Citations%20in%20Neurocritical%20Care%20-%20Seifi%20and%20Seyfi%202026.md) · tier 2 · paper · 2026
- [Hallucination Rates and Reference Accuracy of ChatGPT and Bard for Systematic Reviews: Comparative Analysis](../sources/Epistemics%20and%20persuasion/2026-10-19/Hallucination%20Rates%20and%20Reference%20Accuracy%20of%20ChatGPT%20and%20Bard%20for%20Systematic%20Reviews.md) · tier 2 · paper · 2024
- [Rethinking Literature Search Evaluation: Deep Research Helps, and Human Citation Lists Are Not a Ground Truth](../sources/Epistemics%20and%20persuasion/2026-10-20/Rethinking%20Literature%20Search%20Evaluation%20-%20Recall%20and%20Citation%20Quality%20Limits.md) · tier 2 · paper · 2026
- [Evaluating and Guarding Citation Faithfulness in Agentic Scientific Synthesis](../sources/Epistemics%20and%20persuasion/2026-10-21/Evaluating%20and%20Guarding%20Citation%20Faithfulness%20in%20Agentic%20Scientific%20Synthesis.md) · tier 2 · paper · 2026
- [Authors' Reply to Rife et al.: Clarifying Definitions and Methods in Assessing the Accuracy of Scite](../sources/Epistemics%20and%20persuasion/2026-10-22/Authors%20Reply%20to%20Rife%20et%20al%20-%20Scite%20Definitions%20and%20Methods.md) · tier 3 · paper · 2025
- [Comparison of Elicit AI and Traditional Literature Searching in Evidence Syntheses Using Four Case Studies](../sources/Epistemics%20and%20persuasion/2026-10-22/Elicit%20AI%20and%20Traditional%20Literature%20Searching%20-%20Four%20Case%20Studies.md) · tier 2 · paper · 2025
- [Evaluating the Accuracy of scite, a Smart Citation Index](../sources/Epistemics%20and%20persuasion/2026-10-22/Evaluating%20the%20Accuracy%20of%20scite.md) · tier 2 · paper · 2023
- [Reply to Bakker et al.: Assessing the Accuracy of the Scite Citation Classification System Requires the Same Definitions to be Used for Training as for Testing](../sources/Epistemics%20and%20persuasion/2026-10-22/Reply%20to%20Bakker%20et%20al%20-%20Scite%20Classification%20Definitions.md) · tier 3 · paper · 2025
