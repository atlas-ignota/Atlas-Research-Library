---
type: source
kind: paper
title: "Measuring what Matters: Construct Validity in Large Language Model Benchmarks"
author: ["Bean, Andrew M.", "Kearns, Ryan Othniel", "Romanou, Angelika", "Hafner, Franziska Sofia", "Mayne, Harry", "Batzner, Jan", "Foroutan, Negar", "Schmitz, Chris", "Korgul, Karolina", "Batra, Hunar", "Deb, Oishi", "Beharry, Emma", "Emde, Cornelius", "Foster, Thomas", "Gausen, Anna", "Grandury, María", "Han, Simeng", "Hofmann, Valentin", "Ibrahim, Lujain", "Kim, Hazel", "Kirk, Hannah Rose", "Lin, Fangru", "Liu, Gabrielle Kaili-May", "Luettgau, Lennart", "Magomere, Jabez", "Rystrøm, Jonathan", "Sotnikova, Anna", "Yang, Yushi", "Zhao, Yilun", "Bibi, Adel", "Bosselut, Antoine", "Clark, Ronald", "Cohan, Arman", "Foerster, Jakob", "Gal, Yarin", "Hale, Scott A.", "Raji, Inioluwa Deborah", "Summerfield, Christopher", "Torr, Philip H. S.", "Ududec, Cozmin", "Rocher, Luc", "Mahdi, Adam"]
issued: 2025-11-03
publisher: "arXiv"
link: "https://arxiv.org/abs/2511.04703"
arxiv: "2511.04703"
accessed: 2026-10-12
tier: 2
areas: ["AI capabilities and trajectory", "AI security and control"]
topics: ["Benchmark validity and construct quality"]
found-by: "dot"
written-by: "claude-opus-5-5"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# Measuring what Matters: Construct Validity in Large Language Model Benchmarks

**Provenance.** arXiv preprint (cs.CL). Only one version exists (v1, 3 Nov 2025). It is marked "39th Conference on Neural Information Processing Systems (NeurIPS 2025) Track on Datasets and Benchmarks". Draft by the dot, checked by claude-1 importer against the v1 PDF: §§1–7, Figures 1 and 3, Acknowledgments, Appendix C (inclusion process, Tables 7–8) and Appendix D (inter-rater agreement). Table 9 values were confirmed in the v1 HTML. The codebook appendix (B) was skimmed only.

**Who is behind it.** 42 authors, led by Andrew M. Bean and Adam Mahdi at the University of Oxford (Oxford Internet Institute email addresses). Other affiliations include EPFL, Yale, Stanford, UC Berkeley (Inioluwa Deborah Raji), the Allen Institute for AI, the Hertie School, the Weizenbaum Institute, and the UK AI Security Institute. Six authors list UK AISI: Anna Gausen, Hannah Rose Kirk, Lennart Luettgau, Yarin Gal, Christopher Summerfield and Cozmin Ududec. Funding is per author (Acknowledgments). Examples: Clarendon scholarships, the Dieter Schwarz foundation, ESRC and EPSRC studentships, a UK AISI systemic safety grant (Adel Bibi), and, for Antoine Bosselut, the Swiss NSF, Sony Group Corporation and "a Meta LLM Evaluation Research Grant". No competing-interest statement was found. The authors advocate evaluation reform, and the UK AISI co-authors work at an organisation that runs model evaluations.

## Facts
- Corpus (§3, Figure 1): "46,114 articles drawn from the proceedings of ICML, ICLR and NeurIPS ... between 2018 and 2024, and from ACL, NAACL and EMNLP between 2020 and 2024". Keyword filtering left 2,189 articles. GPT-4o mini screening left 522. These went to "29 reviewers matched on area of expertise", who kept 445. ^f1
- Screening check (§3, Appendix C): on 50 random articles the GPT-4o mini step reached an F1 of 84%. Appendix C: "The overall precision in this subset is 80% and the recall is 89%", and the filter is "highly effective ... though not perfect, which we note as a limitation". ^f2
- Coding reliability (§3, Appendix D): "Each article was coded by a primary reviewer". "A random sample of 46 papers were reviewed twice, with a mean Brennan–Prediger Kappa of .524". Appendix D reports a mean percent agreement of 68.1% and calls this "overall moderate consistency". For multi-label fields, agreement means a Jaccard similarity above 0.3. ^f3
- Agreement varies widely by field (Table 9): metric_access 95.12% agreement (BPK 0.902), phenomenon_defined 53.66% (BPK 0.073), task_ecology 31.71% (BPK 0.146). ^f4
- Phenomena and tasks (§4): "Most of the articles provided a definition of their measured phenomenon (78.2%)". Of those definitions, 47.8% are contested. "Less than 10% of benchmarks used complete real-world tasks". 12.3% used only convenience sampling and another 27.0% used it in part. ^f5
- Metrics and claims (§4): exact match is used at least partly by 81.3%. "Once the responses were scored, 16.0% used uncertainty estimates or statistical tests to compare the results." 53.4% "presented evidence for the construct validity of their benchmark". ^f6
- Recommendations (§5): eight recommendations with checklists: define the phenomenon; measure only the phenomenon; construct a representative dataset; acknowledge limitations of reusing datasets; prepare for contamination; use statistical methods; conduct an error analysis; justify construct validity. A GSM8K worked example concludes it is "a generally valid benchmark for measuring performance on grade school maths questions", with contamination "likely" a factor in rising scores. ^f7
- Scope limits (§6): the focus on leading conference proceedings "may systematically exclude certain types of impactful benchmarks", including those "developed and released by industry labs without formal peer review". The authors add that "The scale of the review also necessitated limiting the number of reviewers per paper, reducing the robustness of the reviews." ^f8

## Views
- **Bean and colleagues: most benchmarks are weak on construct validity.** "Almost all articles have weaknesses in at least one area across phenomena, tasks, metrics, and claims. Key concepts are often poorly defined or operationalised" (§1). They call for "improved practices and reporting standards for establishing construct validity". ^v1
- **The authors: the checklist is a tool, not a pass/fail standard.** "We do not expect that every benchmark will satisfy every item, as practical trade-offs will sometimes be necessary". They recommend publishing the completed checklist as an appendix, with reasons for skipped items (§6). ^v2
- **The authors on data reuse and contamination.** "Newly constructed datasets should be preferred to reused datasets" (§5.4). "Benchmark contamination is likely to occur even with model developers acting in good faith", and repeated optimisation against a popular benchmark amounts to contamination over time (§5.5). ^v3

## Summary
The paper asks whether LLM benchmarks have construct validity, meaning whether a benchmark score is good evidence for claims about the phenomenon it targets (reasoning, safety, alignment and so on). Following a systematic-review protocol, the authors keyword-searched six major ML and NLP venues and screened with GPT-4o mini. Expert reviewers then manually filtered the results to 445 papers that introduce a new or substantially modified LLM benchmark. A primary reviewer coded each paper against a codebook covering phenomenon definition, task design, sampling, task sources, response formats, metrics, statistical comparison and validity claims.

The results describe a field that often leaves its target undefined or contested, relies on constructed or partly realistic tasks, frequently reuses existing benchmarks or uses convenience samples, scores mostly by exact match, and rarely reports uncertainty or significance tests. Only about half of papers argue that their benchmark is valid. From this the authors derive eight recommendations and an operational checklist, illustrated on GSM8K. They emphasise that not every item will apply, and that the checklist can be used both to design new benchmarks and to assess existing ones. The limitations section notes that industry benchmarks without peer review are excluded, that LLM screening may have dropped relevant papers, and that most papers had only one reviewer.

## Key numbers
- 46,114 → 2,189 → 522 → 445 articles; 29 reviewers (§3). See f1.
- Screening: F1 84%, precision 80%, recall 89% on 50 articles (§3, Appendix C). See f2.
- 46 double-coded papers; mean BPK 0.524; mean agreement 68.1% (Appendix D). See f3.
- phenomenon_defined BPK 0.073; task_ecology 0.146; metric_access 0.902 (Table 9). See f4.
- 78.2% define the phenomenon; under 10% complete real-world tasks (§4). See f5.
- 16.0% use uncertainty estimates or statistical tests; 53.4% present construct-validity evidence (§4). See f6.

## Methods and limits
- **The headline figure on definitions rests on near-chance agreement.** "78.2%" (^f5) comes from the phenomenon_defined field, where two coders agreed on 53.66% of double-coded papers, a Brennan–Prediger kappa of 0.073 (^f4). For a binary field that is barely above chance. Task-ecology results (real-world vs constructed tasks) are similarly unreliable (BPK 0.146). Structured fields such as metric access are reliable.
- **Most figures rest on one reviewer.** Most papers had a single primary reviewer (^f3). Multi-label agreement counts as agreement at Jaccard above 0.3, which is more lenient than exact match, so the 0.524 mean is not a strict reliability figure.
- **The paper's own counts and denominators slip.** §3 refers to "30 categorical questions" while §4 describes "responses to 21 question items". §5.1 says definitions are contested "as we observe in 47.8% of benchmarks", but 47.8% is the share of papers that gave a definition. Figure 3 puts contested definitions at 37.4% of all benchmarks.
- **Practices were coded from what papers report.** Missing discussion is recorded as absence, and the figures describe the reviewed papers' reporting, not measured bias in scores.
- **The recommendations are untested.** They come from the first author's synthesis and five author meetings (§3). There is no test of whether following them improves predictive or real-world validity.

Related: [[In Benchmarks We Trust ... Or Not]] (a narrower survey with checklists), [[Code Benchmarks Should Prioritize Rigor, Reliability, and Reproducibility]] (a similar coded review for code benchmarks), [[Under the radar - Examining the evaluation of foundation models]].
