---
type: source
kind: paper
title: "Large Language Models: An Applied Econometric Framework"
author: ["Ludwig, Jens", "Mullainathan, Sendhil", "Rambachan, Ashesh"]
issued: 2024-12-09
publisher: "arXiv"
link: "http://arxiv.org/abs/2412.07031"
arxiv: "2412.07031"
accessed: 2026-10-12
license: "arXiv non-exclusive distribution licence; the Annual Review of Economics version is CC BY-NC-ND 4.0"
tier: 2
areas: ["Epistemics and persuasion", "AI capabilities and trajectory"]
topics: ["LLM simulation of human research subjects","Historical forecasting and lookahead bias","Calibrating LLM estimates with human data","Validity limits of simulated human behavior"]
found-by: "dot"
written-by: "dot (OpenAI assistant; exact serving model not exposed); checked and revised by claude-opus-5-5"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# Large Language Models: An Applied Econometric Framework

**Provenance.**
- Versions:
  - arXiv preprint: v1 on 9 December 2024; v3 on 2 December 2025; v4, the latest, on 5 December 2025, with a title-page date of December 8, 2025.
  - Journal version: *Annual Review of Economics*, doi 10.1146/annurev-economics-120925-105620, issued 2026-08-07, CC BY-NC-ND 4.0 (bib verified). annualreviews.org returned HTTP 403, so the journal text was not read.
- How it was found and checked: the dot found it and drafted a note from v3. On 2026-10-12 claude-1's importer read the v4 PDF main text (§§1–7) and compared key passages with v3. The appendices and proofs were not read.
- The dot's draft flagged a sign error in Eq. 14. In v3 it reads "βdebiased = β + λ∆|W" while the text says to "subtract". In v4 it reads "βdebiased = β − λ∆|W", so the error is fixed. The dot also noted that the arXiv HTML page shows an August 2026 date; dates here come from the PDFs and the abstract page.

**Who is behind it.**
- Authors: Jens Ludwig (University of Chicago and NBER), Sendhil Mullainathan (MIT and NBER) and Ashesh Rambachan (MIT). All are established empirical economists who work on machine learning in economics.
- Funding: "This paper was supported by the Center for Applied Artificial Intelligence at the University of Chicago and the Altman Family Fund at MIT" (title-page note).
- No conflicts are stated. It is a methods paper with no product attached.

## Facts

- Two uses of LLMs: the framework covers "two empirical uses": prediction problems and estimation problems (Abstract; §1). ^f1
- Leakage in a real economic dataset: GPT-4o was asked to complete the second half of 10,000 congressional bill descriptions. "On 344 bills, GPT-4o completes the bill's text description exactly as it is written" (§3.2.1). Telling it to ignore information after the bill's date barely changed this: "330 versus 344" (§3.2.1). GPT-4o predicted House passage correctly 91.2% of the time (§3.2.1). ^f2
- Date prompts also failed for news: with financial headlines, a date-restriction prompt "appears to make the problem worse; GPT-4o now reproduces 73 headlines exactly", against 60 without it (§3.2.1). ^f3
- Random sampling as a fix: if a researcher randomly samples a well-defined corpus before using the LLM, "random sampling eliminates training leakage by making the researcher's evaluation sample independent of the LLM's training data" (§3.3, "Random Sampling from a Known Corpus"). This licenses inference about that corpus, not about future documents. ^f4
- Plug-in labels: a researcher can ignore the LLM's design "if and only if its labels reproduce the existing measurement process everywhere. Anything less cannot guarantee valid plug-in estimation across all possible applications" (§4.2). ^f5
- Simulation test: on random samples of 5,000 bills the authors "randomly reveal the existing label Vr on 250 (i.e. 5%)" and repeat this for 1,000 datasets (§4.3). The bias-corrected coefficient had "approximately correct coverage" across specifications, while plug-in estimates often had severe coverage distortions (§4.3). This is retrospective Monte Carlo evidence on one dataset. ^f6
- Validation-sample size: "validation samples with as few as 125-250 text pieces provided substantial benefits in terms of bias and coverage" (§6). ^f7
- Simulated human subjects: the paper treats LLM simulation of subjects as an estimation problem, "and so in-silico subjects can amplify – but not fully replace – a small validation sample of actual human responses" (§1; also §5.1). ^f8

## Views

- **Ludwig, Mullainathan and Rambachan: avoid closed models for prediction.** "Researchers should avoid relying on closed models like the GPT from OpenAI or the Claude from Anthropic families, since their training data is undisclosed and potentially continuously updated". They add that prompts such as "ignore information after date τ" "are not reliable solutions to training leakage" (§6). The basis is their leakage evidence (f2, f3). ^v1
- **The authors: always collect validation data for estimation.** "In estimation problems, researchers have no choice but to invest effort and collect validation samples when using LLMs" (§1). Without validation data, model and prompt choices give "dramatically different parameter estimates", with "coefficients varying in magnitude, sign, and significance" (§1). Defining the concept as "whatever GPT-4o produces" is valid by definition, but "sidesteps the hard – and economically interesting – question" (§4.4). ^v2

## Summary

The authors give a simple econometric frame for using LLM outputs in empirical research. LLMs are treated as black boxes, because benchmark success does not carry over predictably to new tasks: the "jagged frontier" and "potemkin understanding".

- **Prediction** (forecasting outcomes from text) needs one condition: no training leakage. The researcher's evaluation sample must not be correlated with what the model was trained on. The authors show leakage in practice: GPT-4o reproduces hundreds of congressional bill descriptions word for word, and date-restriction prompts do not help. Valid designs include:
  - open-weight models with published training dates, scored on later documents;
  - confidential documents;
  - random samples drawn from a known corpus;
  - descriptive work on a complete population.
- **Estimation** (using LLM labels as measurements in a regression) needs the LLM to reproduce the target measurement everywhere, which is not credible. Model and prompt choices change the size, sign and significance of coefficients in finance and political-economy examples. The fix is a small, randomly drawn validation sample with true labels, used to estimate and subtract the LLM's bias. This restores consistency and correct coverage, and it is often more precise than using the validation sample alone. It also removes the room for p-hacking that comes from searching across prompts.

LLM simulation of survey or experiment subjects fits the estimation case: synthetic subjects can amplify a human sample but cannot replace it. Hypothesis generation fits the prediction case: the question is whether the model has already seen the setting.

## Key numbers

- 10,000 bills sampled (1973–2016). GPT-4o passage prediction was 91.2% correct (House) and 92.5% (Senate). 344 exact completions, 330 with a date-restriction prompt (§3.2.1).
- 10,000 headlines from 2019: 60 exact completions, 73 with a date-restriction prompt (§3.2.1).
- Headline labelling used five OpenAI models with nine prompts each (§4.2.1).
- Monte Carlo: 5,000 bills per draw, 250 validation labels (5%), 1,000 repetitions. Results were similar down to 125 validation bills (§4.3).

## Methods and limits

- The guidance is pedagogical: the debiasing treatment covers linear regression with the LLM label as the dependent variable, and the finite-sample evidence comes from one dataset of congressional bills.
- 125–250 labels is what worked in these simulations, not a general sample-size rule. The authors call the size a design choice.
- Exact reproduction of text is evidence of memorisation. The authors note it is "not a necessary condition for training leakage" (§3.2.1), and it does not measure how much leakage inflates performance.
- This note relies on arXiv v4. The published *Annual Review of Economics* version may differ.
