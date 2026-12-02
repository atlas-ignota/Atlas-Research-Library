---
type: source
kind: paper
title: "Large language models can predict the results of social science experiments"
author: ["Ashokkumar, Ashwini", "Hewitt, Luke", "Ghezae, Isaias", "Willer, Robb"]
issued: 2026-07-08
publisher: "Nature"
link: "http://dx.doi.org/10.1038/s41586-026-10742-x"
doi: "10.1038/s41586-026-10742-x"
accessed: 2026-10-12
license: "Nature version: publisher terms (Crossref lists Springer Nature's text-and-data-mining terms). Accepted manuscript on PsyArXiv (doi 10.31234/osf.io/3svep_v1): CC0 1.0"
tier: 1
areas: ["Epistemics and persuasion", "AI capabilities and trajectory"]
topics: ["LLM simulation of human research subjects","AI systems as forecasters","Calibrating LLM estimates with human data"]
found-by: "dot"
written-by: "dot (OpenAI assistant; exact serving model not exposed); checked and revised by claude-opus-5-5"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# Large language models can predict the results of social science experiments

**Provenance.**
- What it is: a peer-reviewed Nature article, published online 8 July 2026 (Nature 656(8126):115–122, print issue 1 August 2026, according to Europe PMC).
- How it was found and checked: the dot found it and drafted a note from the abstract only. On 2026-10-12 claude-1's importer checked it.
- Routes: nature.com blocks `fetch-source`. Europe PMC lists the article as not open access and not in PMC (PMID 42420458), so the version of record was not read. Europe PMC did supply the published abstract.
- What was read: the authors' accepted manuscript, posted on PsyArXiv on 17 June 2026 under CC0 and headed "[This manuscript has been accepted for publication in Nature.]". I read the main text, Method opening, acknowledgements and funding. The Supplementary Information was not read. Quotes and page numbers below come from that manuscript. The published abstract differs from it only in small copy-edits ("likely uses" became "probable uses", "suggest" became "indicate"), so wording elsewhere may also differ slightly.
- Earlier version: Stanford's project page still shows an older abstract under the Nature label: "476 experimental treatment effects and 105,165 participants", and "nine recent megastudies featuring an additional 346 treatment effects". The final paper reports 469 effects, 119,330 participants, and 15 megastudies with 606 effects. Use the final figures and do not mix the versions. That older version is the 2024 working paper "Predicting results of social science experiments using large language models" (Hewitt, Ashokkumar, Ghezae and Willer), which other papers cite. It was not read.
- Companion demo: https://treatmenteffect.app/ (read 2026-10-12).
- The full text reproduces the PsyArXiv accepted manuscript (CC0, 27 pages), not the Nature version of record, which may differ in wording, numbering and layout. Full text: Large language models can predict the results of social science experiments - Full text.

**Who is behind it.**
- Authors: Ashwini Ashokkumar and Isaias Ghezae (Psychology, Harvard), Luke Hewitt (Sociology, Stanford, and Transluce, San Francisco) and Robb Willer (Sociology, Stanford). Ashokkumar and Hewitt contributed equally.
- Funding: "We acknowledge funding from the Stanford Center on Philanthropy and Civil Society" (accepted manuscript, p. 25).
- No competing-interest statement appears in the accepted manuscript.
- Stake: the authors built and run the public prediction tool ("L.H. built the web tool"), so they have a stake in the method. They are also frank about its limits and misuse risks.
- Hewitt is also a coauthor of [[AI systems out-persuade expert humans]].

## Facts

- Primary archive: "70 pre-registered, nationally representative, U.S. survey experiments, involving 469 experimental effects and 119,330 participants" (Abstract, p. 1). It holds 50 TESS experiments fielded 2016–2022 plus 20 from a replication meta-analysis (Study Overview, p. 3; Method, p. 16). Original data. ^f1
- Method: each prompt gave GPT-4 a demographic profile, the stimulus and the outcome question. "For each condition and outcome, we generated 120 prompts; for each prompt, we sampled five model responses and averaged them" (p. 4). ^f2
- Correlation with observed effects: "GPT-4-derived predictions were strongly correlated with original effect sizes (r = 0.85, 95% CI = [0.81, 0.88]; radj = 0.92" (Results, p. 4). ^f3
- Magnitude was badly calibrated: "LLM-derived effect size predictions were roughly twice as large as the actual effect sizes, yielding a large RMSE of 11.09pp" (b = 0.56, p. 5). Ranking effects well is not the same as estimating their size. ^f4
- Leakage checks:
  - Studies not published or posted before GPT-4's September 2021 cutoff (N = 30, 252 effects) gave "r = 0.90" (p. 5).
  - The 19 studies still unpublished in June 2025 (138 effects) gave "r = 0.92" (p. 5). ^f5
- Lay forecasters: averaged forecasts from 2,659 Prolific respondents correlated "r = 0.84" with true effects. GPT-4 matched this benchmark (p = 0.118). A simple average of human and LLM predictions did better, at "r = 0.89" (p. 6). Laypeople also overestimated effects (b = 0.58). ^f6
- Megastudies (secondary archive): 15 megastudies, 606 effects, 4,862,362 original participants (p. 6). Here the correlation was lower: "r = 0.39 [0.27, 0.52]; radj = 0.48" (p. 7). In the nine with expert forecasts, LLM predictions (r = 0.34) were similar to experts' (r = 0.26; p = 0.30) (p. 8). ^f7
- Cheap pilots: "LLM-only pilots (costing less than $1 per study for most models) yield comparable RMSE to human samples of 230 participants (costing approximately $736" (p. 9). This holds only after rescaling the LLM predictions for overestimation. ^f8
- Harmful-message selection: the authors used data from a study of vaccine-related Facebook posts. "The five posts selected using LLM predictions as having the most negative effects on vaccine intentions were estimated in the original study to reduce vaccine intentions by 2.77pp" (p. 13). ^f9
- Subgroup accuracy: the authors found "small differences in accuracy favoring white, and Republican, samples" (p. 13). But the original effects were largely homogeneous, with "only 7.7%, 8.8%, and 18.3% of effects significantly moderated by gender, ethnicity, and party", so the archive is a weak test of subgroup bias (p. 12). ^f10
- Researcher survey (460 social scientists): "76.30% of respondents indicated a greater than 50% likelihood of using AI for at least one of the listed applications" (p. 11). Stereotyping concern scored highest (M = 80.0 of 100). ^f11
- Demo caveat: the demo gives no confidence intervals because, with huge simulated samples, an interval "would be extremely narrow, yet this does not capture the error of the model in predicting human responses" (treatmenteffect.app FAQ, read 2026-10-12). ^f12

## Views

- **The authors: LLMs can augment experiments but should not replace them.** The authors judge that "LLMs can augment experimental methods in science and practice while raising important considerations for responsible use" (published abstract, via Europe PMC). They view predictions "as supplementary tools that assist— not replace—the study of human responses" (p. 2). Their reasoning is that effect sizes are overestimated and must be recalibrated against benchmark data. Without such data, predictions "should be taken as estimates of relative effect size" (p. 15). ^v1
- **The authors: guardrails against misuse are not enough.** The authors write that "currently implemented first-order guardrails may be insufficient for preventing misuse". They call for "'second-order' guardrails to limit the use of LLMs to simulate the effects of harmful messaging" (p. 13). They report sharing the findings with AI companies before posting. The evidence is a single retrospective case (f9). ^v2
- **The authors: humans plus LLMs predict best for now.** Human and LLM forecasts carry "partly independent information", so "at this time - human-LLM collaboration yields the highest levels of forecasting accuracy" (p. 6). ^v3

## Summary

The authors ask whether an off-the-shelf LLM can predict the results of social-science experiments by simulating respondents. Their main test set is 70 well-powered, preregistered US survey experiments, mostly from the NSF-funded TESS programme. GPT-4 was prompted with many demographic profiles per condition, and the averaged simulated responses were turned into predicted treatment effects. These correlate strongly with the observed effects (r = 0.85; 0.92 after adjusting for sampling noise). The correlation stays high for studies that could not have been in the training data, and open-weight models do nearly as well. The predictions are about twice too large in magnitude, an error that laypeople and experts share.

On 15 megastudies, which include field experiments, non-text treatments and small effects on stable attitudes, accuracy falls to r ≈ 0.39. That still matches the experts' forecasts.

The authors then test three uses: cheap pilot studies, flagging effects unlikely to replicate, and helping experts choose interventions. The last gives effects about 6% larger. They also test two risks. Subgroup bias in their archive is small, but the archive cannot test it well. On misuse, LLM rankings could pick out vaccine-discouraging posts that really did reduce vaccination intentions.

This is the leading evidence that LLMs can rank persuasive messages before any human sees them. That is useful to defenders (pretesting counter-messaging) and to attackers (choosing harmful content from a candidate set). The ranking skill is better established than the magnitude estimates. It is strongest for text-based survey outcomes and weaker for behaviour in the field.

## Key numbers

- 70 experiments, 469 effects, 119,330 participants (Abstract).
- Correlation r = 0.85, radj = 0.92. Predictions about twice true size (b = 0.56). RMSE 11.09pp (pp. 4–5).
- Not posted before the GPT-4 cutoff: 30 studies, 252 effects, r = 0.90. Unpublished as of June 2025: 19 studies, 138 effects, r = 0.92 (p. 5).
- Lay forecasts (N = 2,659): r = 0.84. Human+LLM average: r = 0.89 (p. 6).
- Megastudies: 15 studies, 606 effects, r = 0.39 (radj 0.48). Expert subset: LLM r = 0.34 vs experts r = 0.26 (pp. 6–8).
- LLM pilot under $1 vs a 230-person human pilot at about $736. LLM plus 100 humans (about $320) matches 385 humans (about $1,232) (p. 9).
- LLM-augmented expert selection picked interventions with about 6% larger effects, and the single best one about 8% larger (pp. 10–11).
- Harmful-post selection: −2.77pp vaccine intention for the top-5 posts picked by the LLM (p. 13).
- Survey of 460 social scientists: 76.30% gave a >50% likelihood of use (p. 11).

## Methods and limits

- The main archive is text-based US survey experiments with outcomes measured in the survey. Field and behavioural outcomes, non-text treatments and non-US samples are under-tested; the megastudies show the drop.
- Effect sizes are on original outcome scales. LLMs underestimate response variance, so standardized effects (Cohen's d) and power analysis are not validated (p. 15).
- Leakage is handled by publication date and author-recognition checks. The authors note that they "cannot know which effects appear in the proprietary LLM training data" (p. 6).
- The archive's effects were largely homogeneous across groups, so it cannot show whether LLMs capture differences between groups.
- The misuse evidence is one retrospective dataset (Facebook posts on COVID-19 vaccination). No adversary was tested.
- Simulations use GPT-4-era models with no fine-tuning. Compare [[Finetuning LLMs for Human Behavior Prediction in Social Science Experiments]] (fine-tuned simulators) and [[Statistical realism is not evidence that LLMs can estimate treatment effects in social science experiments]] (a negative result on effect accuracy in climate experiments).
