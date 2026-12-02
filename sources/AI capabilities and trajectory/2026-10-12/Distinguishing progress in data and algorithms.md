---
type: source
kind: webpage
title: "Distinguishing progress in data and algorithms"
author: ["Rahman, Robi"]
issued: 2026-07-29
publisher: "Manifund"
link: "https://manifund.org/projects/distinguishing-progress-in-data-and-algorithms"
accessed: 2026-10-12
tier: 3
areas: ["AI capabilities and trajectory"]
topics: ["Algorithmic efficiency and compute scale"]
found-by: "dot"
written-by: "claude-opus-5-5"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# Distinguishing progress in data and algorithms

**Provenance.** A funding proposal on Manifund by Robi Rahman, "created Jul 29, 2026". Draft by the dot, checked by claude-1 importer against the project page on 2026-10-12: the header, project description, theory of impact, budget line and the one visible comment. The donor and the payment date come from the page's embedded data, not its visible text. The project reports no results, protocol details, model scales or completion date.

**Who is behind it.**
- Robi Rahman is the applicant. The page gives no affiliation, only a LinkedIn link. Rahman is a co-author of [[Algorithmic progress in language models]], the paper whose Figure 5 motivates the proposal, so this extends the applicant's own earlier work.
- Funding: the page data show a single $30,000 donation from the Manifund account "grantmaking.ai" (website grantmaking.substack.com), dated 2026-09-07.
- The one visible comment, by an account named Caroline Ellison, reads "Approved; this sounds like an informative project!" The page does not say what role that account has.
- This is the applicant's own pitch, not peer-reviewed and not a result.

## Facts

- Funding status: "Active Grant", "$30,000 raised", "$30,000 funding goal", "Fully funded and not currently accepting donations" (header, as of 2026-10-12). Platform-reported. ^f1
- Aim: "to isolate the effects of data quality improvements and estimate the data-only compute-equivalent gain". Planned experiments include "Fixed recipe, swap only the data" (holding architecture, tokenizer, optimizer, hyperparameters and evaluation constant), "Test at several scales", a "Data time-leap" crossing old and new data with old and new algorithms followed by "a Shapley decomposition", and a "Longitudinal experiment: same recipe; dataset from each year 2014-2026" (Project description). ^f2
- Motivation: the proposal says that in Figure 5 of "Algorithmic Progress in Language Models", 2012–2023 progress splits into 1.7×10^7× from physical compute scaling and "2.2*10^4× was from algorithmic progress", with training-data quality counted inside algorithmic progress (Project description). Those figures are in an image in the cited paper and were not checked here. ^f3
- Budget: "Compute for synthetic data generation, model training and fine-tuning, and evaluations" (How the money will be spent). ^f4

## Views

- **Rahman: the answer matters for slowdown plans.** The work "Informs x-risk reduction plans, especially those calling for slowdown of AI capabilities", in particular plans "that involve restrictions on algorithmic progress or AI R&D". "If data-only CEG is large, then data governance is more important" (Theory of impact). This is a motivation, not a finding. ^v1
