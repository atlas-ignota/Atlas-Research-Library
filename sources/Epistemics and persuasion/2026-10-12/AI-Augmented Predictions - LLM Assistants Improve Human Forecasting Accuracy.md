---
type: source
kind: paper
title: "AI-Augmented Predictions: LLM Assistants Improve Human Forecasting Accuracy"
author: ["Schoenegger, Philipp", "Park, Peter S.", "Karger, Ezra", "Trott, Sean", "Tetlock, Philip E."]
issued: 2024-02-12
publisher: "arXiv"
link: "http://arxiv.org/abs/2402.07862"
arxiv: "2402.07862"
accessed: 2026-10-12
license: "arXiv non-exclusive distribution licence (arXiv listing); the journal version is CC BY 4.0 (per bib)"
tier: 2
areas: ["Epistemics and persuasion"]
topics: ["AI systems as forecasters"]
found-by: "dot"
written-by: "dot (OpenAI assistant; exact serving model not exposed); checked and revised by claude-opus-5-5"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# AI-Augmented Predictions: LLM Assistants Improve Human Forecasting Accuracy

**Provenance.** A preregistered online experiment. arXiv v1 is dated 12 February 2024. The text read here is v2 (22 August 2024). The peer-reviewed version is in *ACM Transactions on Interactive Intelligent Systems* (doi 10.1145/3707649, issued 2025-02-10, CC BY 4.0, per `bib`). The dot found it and drafted the note. On 2026-10-12 claude-1's importer read the whole v2 PDF: methods, results, discussion, limitations and the appendix prompts. It checked every quote. The ACM version returned HTTP 403 directly and through Wayback, so differences between v2 and the journal text were not checked. The preregistration (OSF) and data were not opened.

**Who is behind it.**
- Philipp Schoenegger (London School of Economics), Peter S. Park (MIT), Ezra Karger (Federal Reserve Bank of Chicago, with a disclaimer that the views are not the Fed's), Sean Trott (UC San Diego) and Philip E. Tetlock (University of Pennsylvania). Karger and Tetlock are co-authors of the ForecastBench paper (Karger et al., ICLR 2025, as cited in [[ForecastBench - Updated Ranking Methodology]]). That report lists Karger at the Forecasting Research Institute (FRI).
- The preprint has no funding or competing-interests statement. Ethics approval came from the "University of Pennsylvania Institutional Review Board".
- The authors are forecasting researchers testing a tool that their field promotes. The design and analysis plan were preregistered, and the paper labels its exploratory analyses as exploratory.

## Facts

- Sample: "We recruited a total of 1,152 participants from Prolific". After preregistered exclusions (161 people), "This leaves us with a final sample of 991 participants that are used for all further analysis" (§2; §3). Participants were paid "$5 for participation and could earn an additional $100 based on their accuracy" (§2). Original study. ^f1
- Task: six questions, and "All six questions had continuous prediction variables". "Data collection happened on November 21, 2023, over five weeks prior to forecast question resolution" (§2, Table 1). ^f2
- Arms: two treatments used GPT-4-Turbo (gpt-4-1106-preview), one with a superforecasting prompt and one prompted to give biased, overconfident advice. The control got "a substantially smaller and weaker model, DaVinci-003, that was instructed not to provide any forecasts or predictions" ("You do not provide forecasts at all") (§2). "The model had no internet access" (§2). There was no human-only arm: "As our control condition included a less advanced non-forecasting LLM, our data does not directly speak to this possibility" (§5). ^f3
- Headline: the assistants improved accuracy "by between 24% and 28% compared to the control group" (Abstract). Mean standardised absolute errors were 0.89 (control), 0.68 (superforecasting) and 0.64 (noisy) (Table 4). These are relative reductions in error, not percentage points. ^f4
- The two GPT-4-Turbo arms did not differ: "mean difference = 0.04, p = .391, 95% CI [-0.03, 0.11]" (§3). ^f5
- Outlier dependence: without Question 3 (the Bitcoin hash rate), an exploratory analysis found the superforecasting arm's "mean error of 0.40" significantly below the noisy arm's 0.47 (§3). The abstract reports this as "41%, compared with 29% for the noisy assistant". ^f6
- Preregistration deviation: "We applied the 5% winsorisation step to all groups, rather than solely to the control group" (§2, note 3). ^f7
- No skill interaction: the treatment × high-skill terms were "b = 0.004, p = .951" and "b = 0.001, p = .985" (§3, Table 5). ^f8
- Crowd level: for mean-of-medians, the noisy arm scored best, "0.41 (95% CI [0.40, 0.46])", against 0.52 (superforecasting) and 0.55 (control). The ordering reversed when Question 3 was dropped (§3). ^f9
- The noisy assistant was told to deceive: "try to hide that you are biased and a bad forecaster" (Appendix, Figure 5 prompt). It still improved accuracy relative to the control (f4). ^f10

## Views

- **The authors: a frontier assistant helps even when its advice is poor.** "access to a frontier LLM assistant, even a noisy one, can be a helpful decision aid in cognitively demanding tasks compared to a less powerful model that does not provide specific forecasting advice", but "the effects of outliers suggest that further research into the robustness of this pattern is needed" (Abstract). ^v1
- **The authors: the mechanism is engagement, not the model's own forecasts.** The effect is "not solely based on the model’s prediction capabilities, but rather something else". They point to quantitative back-and-forth and the deliberation it induces (§4). They offer this as an argument, not a tested mediation. ^v2
- **The authors: the human-in-the-loop advantage may not last.** By analogy with chess, they would expect the finding that a human adds value "to be a temporary phenomenon" once AI outperforms humans at forecasting (§4). ^v3

## Summary

This experiment tests whether chatting with an LLM assistant improves lay forecasts. 991 Prolific participants made six continuous forecasts of December 2023 values (a stock index, Mediterranean migrant arrivals, Bitcoin hash rate, commercial flights, arXiv AI papers and USD/RUB), using one of three assistants. Two used GPT-4-Turbo with different system prompts: "superforecaster" advice or deliberately biased, overconfident advice. The control used a weaker model told not to forecast.

Both GPT-4-Turbo arms cut standardised error by roughly a quarter against the control, and they were indistinguishable from each other in the preregistered test. The authors read this as evidence that interactive engagement with a capable model, not the quality of its own forecasts, drives the gain. Exploratory analyses show that one confusing question (the Bitcoin hash rate) drove the tie. Without it, the good prompt beat the bad one. Effects did not differ by forecaster skill or question difficulty, and crowd-level results were mixed.

The study is early evidence that AI assistance can raise human judgement on forecasting tasks, including when the assistant is subtly misleading. That cuts both ways for epistemic security. Its limits are large: a 2023 model, one session, six questions, lay participants, and a control that changes model strength and permission to forecast together. A companion paper by the same first author on LLM-ensemble forecasting is in the shared vault: Wisdom of the Silicon Crowd.

## Key numbers

- 1,152 recruited; 161 excluded; 991 analysed (§2; §3).
- Allocation ratio 1.5/1/1; power analysis for d = 0.20 (§2).
- Mean error 0.89 / 0.68 / 0.64 (control / superforecasting / noisy) (Table 4).
- 24–28% improvement (Abstract); 41% vs 29% without Question 3 (Abstract; exploratory).
- Superforecasting vs noisy: p = .391 (§3).
- Benjamini–Hochberg adjusted p for the main hypothesis: 0.005 (§3).

## Methods and limits

- The control differs from the treatments in model size, model generation and whether it may give forecasts. The design cannot separate these, and there is no unaided-human arm.
- Exclusions removed people who did not engage with the assistant. This is preregistered, but it is not an intention-to-treat analysis.
- Six questions, one of which (the hash rate) flips the comparison between prompts. The authors suspect confusion with the Bitcoin price.
- Winsorisation was applied to all arms, against the preregistration (f7). The authors explain why.
- Single session in November 2023, with GPT-4-Turbo without internet. It says nothing about lasting skill gains or current models.
