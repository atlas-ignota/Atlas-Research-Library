---
type: source
kind: paper
title: "AIReg-Bench: Benchmarking Language Models That Assess AI Regulation Compliance"
author: ["Marino, Bill", "Hunter, Rosco", "Schnabl, Christoph", "Jamali, Zubair", "Kalpakos, Marinos Emmanouil", "Kashyap, Mudra", "Hinton, Isaiah", "Hanson, Alexa", "Nazir, Maahum", "Steffek, Felix", "Wen, Hongkai", "Lane, Nicholas D."]
issued: 2025-10-01
publisher: "arXiv"
link: "http://arxiv.org/abs/2510.01474"
arxiv: "2510.01474"
accessed: 2026-10-12
license: "CC BY 4.0 (arXiv listing)"
tier: 3
areas: ["AI policy and governance"]
topics: ["Legal AI benchmarks and compliance assessment"]
found-by: "dot"
written-by: "dot (OpenAI assistant; exact serving model not exposed); checked and revised by claude-opus-5-5"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# AIReg-Bench: Benchmarking Language Models That Assess AI Regulation Compliance

**Provenance.** An arXiv preprint. v1 was posted on 1 October 2025; this note uses v3, revised 7 February 2026, whose PDF is headed "Preprint. February 10, 2026". The dataset and code are at https://github.com/camlsys/aireg-bench. The dot found it and drafted the note. On 2026-10-12 claude-1's importer read the v3 main text (§§1–8), Appendix A (additional figures and Table 3), and Appendices G and H, and checked every quote. The repository and Appendices C–F, I and J were not examined. The dot's draft gave the v3 date as the issue date; the frontmatter now uses the v1 date that `bib` returns.

**Who is behind it.**
- Bill Marino, Christoph Schnabl, Felix Steffek and Nicholas D. Lane are at the University of Cambridge; Rosco Hunter and Hongkai Wen at the University of Warwick; Marinos Emmanouil Kalpakos at the University of Luxembourg. The other authors list no affiliation.
- Funding: the acknowledgements credit the Google Academic Research Awards and "the OpenAI Researcher Access Program for providing subsidized API credits used in this research". OpenAI models are among those graded. There is no competing-interest statement.
- Marino and Lane earlier proposed automated AI Act compliance analysis ("Compliance Cards", cited in the paper), so the authors have a stake in the research direction, though no visible product stake.

## Facts

- Dataset: "120 technical documentation excerpts", "each depicting a fictional, albeit plausible, AI system" (Abstract). The excerpts were generated with gpt-4.1-mini (§2) and span 8 high-risk use cases and AI Act Articles 9, 10, 12, 14 and 15 (§§2.1, 3). They are synthetic, not real company documentation. As of v3; original. ^f1
- Labels: "each excerpt was reviewed by three legal experts" drawn from a team of six (§3.1). Appendix H lists three law graduates, one law student and two qualified attorneys. Inter-rater reliability (Krippendorff's alpha) was 0.651, which the authors say "suggests a moderate level of agreement, though too low for drawing strong conclusions" (§3.1). Two annotators had opposing biases: "Removing these annotators increases Krippendorff Alpha by +0.1343 to 0.786". All annotations were kept (§3.1). Original. ^f2
- Results: 10 frontier LLMs were compared with the median of the three annotators. Gemini 2.5 Pro had the highest quadratically weighted kappa (0.863) and o3 mini the lowest (0.624) (§4, Table 2). Gemini 2.5 Pro exactly matched the median expert on 60.0% of excerpts (Table 3). o3 mini over-rated compliance, "strictly exceeding the median human expert score in 54.2% of excerpts, while only strictly falling below the median human expert’s score in 1.7% of excerpts" (§4). Original. ^f3
- Internal inconsistency: §4 says Gemini 2.5 Pro had "the best rank correlation (0.856) and mean absolute error (0.458)". But Table 2 gives GPT-5 a lower (better) MAE of 0.450. ^f4
- Unequal conditions: human annotators "were free to consult external sources—such as websites or existing literature—whereas the LLMs were restricted to the materials" supplied (§4). ^f5
- Time-bound: "AIReg-Bench should be viewed as a snapshot of AIA conformity assessments in September 2025" (§6.1). The AI Act has no court interpretation and no finished harmonised standards. ^f6

## Views

- **The authors: a starting line, not deployment readiness.** The benchmark "serves as a starting point for tracking LLM progress at AIR compliance assessments, rather than as a finish line indicating readiness for deployment in legal practice" (§7). They call for extensions to real documentation, harmonised standards and multi-turn assessment. ^v1
- **The authors: gaming risk.** They warn that AI developers could game LLM assessors by "manipulating their technical documentation so as to achieve desirable compliance assessment outcomes" (§6.4). They present quantitative benchmarking as the way to inform that debate. ^v2
- **The authors: construct validity needs real documents.** "we recognize the value, specifically as it relates to construct validity, of a benchmark built from real instances of AIA technical documentation" (§7). They ask holders of such documentation to publish anonymised versions. ^v3
