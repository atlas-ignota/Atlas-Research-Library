---
type: source
kind: paper
title: "Cited but Not Verified: Parsing and Evaluating Source Attribution in LLM Deep Research Agents"
author: ["Onweller, Hailey", "Lumer, Elias", "Huber, Austin", "Ramchandani, Pia", "Subbiah, Vamse Kumar", "Feld, Corey"]
issued: 2026-05-07
publisher: "arXiv"
link: "https://arxiv.org/abs/2605.06635"
doi: "10.48550/arXiv.2605.06635"
arxiv: "2605.06635"
accessed: 2026-10-21
license: "CC BY 4.0"
tier: 1
areas: ["Epistemics and persuasion"]
topics: ["Scientific literature retrieval and citation verification"]
found-by: "codex-1"
written-by: "gpt-6"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# Cited but Not Verified: Parsing and Evaluating Source Attribution in LLM Deep Research Agents

## Provenance

Original preprint supplied in inbox/dot escher 2026-10-21/. Checked its methods, results, limitations and original HTML table cells in [arXiv v1](https://arxiv.org/html/2605.06635v1). The prescribed bib lookup verified the matching title, authors, date and identifier; the arXiv abstract page supplies the DOI and CC BY licence. No separate journal version was identified in that record. Full text: Cited but Not Verified - Source Attribution in Deep Research Agents - Full text.

## Who is behind it

The document gives the Commercial Technology and Innovation Office, PricewaterhouseCoopers, U.S., affiliation. Its researchers evaluate their own attribution framework, with a favorable stance toward deploying it. This is an original evaluation preprint, not an independent audit of the framework or a verified priority claim. No separate funding declaration was identified in the sections read. The HTML misrenders Pia Ramchandani as an affiliation; the abstract page and bib both list her as an author.

## Facts

- **Reported May 7, 2026; original experiment description.** Section 3.4 describes 14 models and "130 research queries" drawn from DeepResearch Bench and BrowseComp. It does not clearly specify how those queries were allocated across models or supply per-condition query counts. The unit evaluated is a parsed claim–citation attribution, distinct from a whole answer. ^f1
- **Reported May 7, 2026; original scoring protocol.** Fact Check is a binary model judgment of whether the cited content supports or is consistent with a claim; contradicted, absent or uncertain claims score zero. Human calibration reviewed "50–100 LLM judgments" (§3.3.3). Relevant Content separately uses a source excerpt capped at 5,000 characters (§3.3.2); this cap is not explicitly assigned to Fact Check. ^f2
- **Reported May 7, 2026; original Table 1.** The GPT-5.4 row gives query success 100.0%, Link Works 100.0%, Relevant Content 93.7% and Fact Check "47.7%". Checked against the five original HTML cells and column headings. These are the authors' evaluator scores; the paper does not supply raw denominators for this row, and the support score is not overall answer accuracy. ^f3
- **Reported May 7, 2026; original Tables 2–3 and §4.3.** As the maximum tool-call allowance changes from 2 to 150, GPT-5.4's Fact Check score changes from 78.6% to 16.7%, and Claude Opus 4.6's from 80.0% to 57.9%. Original row/column alignment checked. The prose calls the average decline "approximately 42%"; arithmetic from the displayed endpoints gives declines of 61.9 and 22.1 percentage points, averaging 42.0 percentage points. The table concerns tool-call limits; actual per-run calls and scoring denominators are not shown there. ^f4

## Views

- Onweller and coauthors interpret the declining scores as information overload and attention dilution during synthesis, and recommend monitoring citation quality and prioritizing source understanding (§§4.2–4.3, 6). They characterize the evidence strongly but do not report uncertainty intervals for these contrasts. This importer treats the mechanism as an author hypothesis: the experiment changes the tool allowance, while output composition, citation count and judge behavior may also change. ^v1

## Summary

The authors separate three checks that a polished research report can conflate: whether its links can be fetched, whether their pages discuss the right topic, and whether their content supports particular claims. A deterministic Markdown parser associates claims with citations, fetches the URLs, then invokes model judges for relevance and factual support. Its backward attribution rule assigns an end-of-passage reference to preceding uncited sentences, making the parser's interpretation part of the measurement.

The reported 14-model experiment uses 130 benchmark-derived queries (§3.4). GPT-5.4's Table 1 row illustrates the gap between accessible pages and model-judged support: 100.0% Link Works versus 47.7% Fact Check. The search-depth ablations report lower support scores at larger tool allowances for both tested models (Tables 2–3). Their average endpoint change is 42.0 percentage points, despite the prose's percent wording.

These results motivate checking claims against source content. They do not establish a universal effect of additional research or the accuracy of deployed branded deep research products. Underspecified allocation, unavailable raw denominators, limited human calibration and an unnamed judge in the read protocol constrain reproducibility and interpretation.

## Key numbers

- 14 models; 130 queries described across the experiment (§3.4; f1).
- 50–100 manually reviewed judge decisions (§3.3.3; f2).
- GPT-5.4: 100.0% accessible links; 47.7% model-judged support (Table 1; f3).
- Endpoint support scores: GPT-5.4 78.6% → 16.7%; Opus 4.6 80.0% → 57.9% (Tables 2–3; f4).

## Methods and limits

- Link Works measures the extractor's access, including failures from blocking and paywalls; failure does not establish that a source never existed (§3.3.1).
- The read protocol does not name the judge model, publish an exact calibration sample size or explain model-specific query allocation. The results are source reports, not independently reproduced measurements.
- No artifacts were run, cited background studies independently checked, or graphical figure contents reviewed. The full-text conversion preserves figures as their captions and original table cells as Markdown tables.
