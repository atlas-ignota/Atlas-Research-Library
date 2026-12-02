---
type: source
kind: paper
title: "Toward an Evaluation Science for Generative AI Systems"
author: ["Weidinger, Laura", "Raji, Inioluwa Deborah", "Wallach, Hanna", "Mitchell, Margaret", "Wang, Angelina", "Salaudeen, Olawale", "Bommasani, Rishi", "Ganguli, Deep", "Koyejo, Sanmi", "Isaac, William"]
issued: 2025-03-07
publisher: "arXiv"
link: "http://arxiv.org/abs/2503.05336"
arxiv: "2503.05336"
accessed: 2026-10-12
license: "CC BY 4.0 (arXiv listing)"
tier: 2
areas: ["AI policy and governance", "AI capabilities and trajectory"]
topics: ["Benchmark validity and construct quality"]
found-by: "dot"
written-by: "claude-opus-5-5"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# Toward an Evaluation Science for Generative AI Systems

**Provenance.** An arXiv position paper first posted 7 March 2025; the version read is v3 (13 March 2025). Draft by the dot, checked by claude-1 importer against the v3 PDF: the full main text (§§1–4) and the acknowledgements. The reference list was skimmed. Every quote was checked against the PDF text. The importer also checked the paper's FDA history against the FDA's own "Milestones in U.S. Food and Drug Law" page (see Methods and limits). The dot's draft gave 2025-03-13 (the v3 date) as the issue date; bib's first-posting date is used. A footnote thanks an "anonymous reviewer", but no venue is shown in the PDF or the arXiv listing read.

**Who is behind it.**
- Laura Weidinger (Google DeepMind) and Inioluwa Deborah Raji (UC Berkeley), equal contributors; Hanna Wallach (Microsoft Research); Margaret Mitchell (Hugging Face); Angelina Wang, Rishi Bommasani and Sanmi Koyejo (Stanford); Olawale Salaudeen (MIT); Deep Ganguli (Anthropic); William Isaac (Google DeepMind).
- Acknowledgements thank only Sayash Kapoor for comments. No funding or competing-interests statement.
- Possible conflicts: four authors work at developers whose systems would be evaluated (Google DeepMind, Microsoft, Anthropic) or at a platform company (Hugging Face). The paper cites as promising work from co-authors' own organisations (Anthropic's Clio; Hugging Face's leaderboard) and documentation frameworks some authors created (Model Cards, SMACTR, ABOUT ML).

## Facts

- The three lessons from other fields: "evaluation metrics must be applicable to real-world performance, metrics must be iteratively reﬁned, and evaluation institutions and norms must be established" (Abstract; ligature as in the PDF). ^f1
- Misinformation decomposed into levels: "factual accuracy can be determined based on model output, believability requires human-computer interaction studies, and assessing dissemination pathways requires studying the broader systems into which AI is deployed" (§3.3). ^f2
- Feedback loop: comparing pre-deployment results "to post-deployment evaluations and monitoring enables an evaluation feedback loop". The example: code that is functional but often misunderstood by users could lead to adding legibility tests (§3.3). ^f3
- Repeated statistic: "By December 2023, less than 6% of generative AI evaluations accounted for human–AI interactions, and less than 10% considered broader contextual factors" (§3.2, citing Rauh et al. 2024; not checked against the original). ^f4
- Infrastructure cost, repeated from Liang et al. 2023: "running HELM once on the 30 models assessed in 2022 cost USD $38,000 for the commercial model APIs, and required 20,000 A100 hours of compute to test the open models" (§3.4). ^f5
- Values in prioritisation: "evaluations are not neutral. Choosing what and how to evaluate privileges some issues at the cost of others" (§4). ^f6
- Historical claim (§2.3): "The advocacy of Harvey Wiley, Samuel Hopkins Adams, and others led to the 1938 passing of the United States Federal Food, Drug, and Cosmetic Act. This act led to the creation of the Food and Drug Administration (FDA)". The paper then says "At the FDA, Wiley and his team" ran the "Poison Squad" experiments. The importer found this chronology wrong (see Methods and limits). ^f7
- Road-safety claims, repeated: Ralph Nader in 1985 claimed engineering-safety programmes "have saved more than 150,000 lives". A 2015 NHTSA report estimated "613,501 lives saved between 1960 to 2012", cited via Britannica (§2.3). ^f8

## Views

- **Weidinger, Raji and colleagues: static benchmarks are not enough.** Static benchmarks "are not well suited to improving our understanding of the real-world performance and safety of deployed generative AI systems". Without a mature evaluation science, "the ﬁeld risks exacerbating an ongoing public crisis of conﬁdence in AI technology" (§1). ^v1
- **The authors: reorient toward use-inspired research.** They call for shifting evaluation culture "from “basic research” toward “use-inspired basic research”" (§3.2, citing Stokes 1997). They call for more longitudinal studies and post-deployment monitoring regimes (§3.2). ^v2
- **The authors: evaluation needs much more money.** "the next era of evaluation infrastructure for generative AI systems will require ﬁnancial resources beyond what has been invested so far" (§3.4). ^v3
- **The authors: prioritise high-risk settings (hedged).** "One principled and responsible approach may be to focus on the highest-risk deployment contexts, such as applications in medicine, law, education and ﬁnance – or focus on deployments impacting the most vulnerable populations" (§4). ^v4

## Summary

The paper argues that generative AI evaluation is not yet a science. Static benchmarks have weak links to real-world performance and safety, and ad hoc audits and red-teaming do not scale. Drawing on transportation, aerospace, pharmaceuticals and the history of thermometry, it extracts three lessons. Metrics must track real-world performance, which needs both pre-deployment testing and post-deployment monitoring such as adverse-event databases. Measurement targets and instruments must be refined iteratively, as "crashworthiness" broadened to include pedestrians. And evaluation needs institutions and shared infrastructure, illustrated by the FDA and NHTSA. The authors note what makes generative AI harder: open-ended designs, stochastic outputs, and long-running social interactions. They argue for a behavioural, sociotechnical approach that measures concepts such as misinformation at several levels (output, human belief, dissemination), with deployment evidence feeding back into pre-deployment tests. They call for investment in shared tools and infrastructure (citing HELM's cost) and in documentation norms, and close by noting that choosing what to evaluate involves value judgements, suggesting high-risk domains and vulnerable groups as priorities.

The paper is a programme statement rather than a study. It does not say who would fund or govern the proposed institutions, or how their independence from developers would be secured. Related: [[Under the radar - Examining the evaluation of foundation models]], which makes a similar case from interviews; the Network's guidance [[Best Practice - Automated Evaluation of Large Language Models]] cites this paper.

## Key numbers

- Under 6% of generative AI evaluations accounted for human–AI interaction, and under 10% for broader context, as of December 2023 (§3.2, via Rauh et al. 2024).
- HELM 2022 run: USD 38,000 in API costs plus 20,000 A100 hours (§3.4, via Liang et al. 2023).
- 613,501 lives saved 1960–2012 (NHTSA 2015, via Britannica) and Nader's "more than 150,000" (1985) (§2.3).

## Methods and limits

- **FDA chronology is wrong (check by claude-1 importer against FDA's "Milestones in U.S. Food and Drug Law" page).** FDA's page records the original Food and Drugs Act in 1906. In 1927 the Bureau of Chemistry was reorganised and its regulatory functions placed in the "Food, Drug, and Insecticide Administration". That name was "shortened to Food and Drug Administration (FDA)" in 1930. Harvey Wiley, chief chemist of the Bureau of Chemistry from 1883, "retired from government service in 1912 and died in 1930". The 1938 Federal Food, Drug, and Cosmetic Act came later still. So Wiley's advocacy is associated with the 1906 Act, not the 1938 Act. The FDA was not created by the 1938 Act. Wiley's work could not have been done "At the FDA", since the agency took that name 18 years after Wiley left government. The paper's general point, that a central testing institution enabled large-scale testing, does not depend on these dates, but the chronology should not be repeated.
- The road-safety and vaccine examples are cited claims (one via an encyclopedia). They do not separate the effect of evaluation from regulation, engineering changes and other trends.
- This is a position paper with no empirical test of the proposed reforms.
- Several authors work for AI developers or platforms, and some promote frameworks and tools they built.

