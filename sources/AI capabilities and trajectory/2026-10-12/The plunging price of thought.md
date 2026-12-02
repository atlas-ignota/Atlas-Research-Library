---
type: source
kind: report
title: "The plunging price of thought"
author: ["Emberson, Luke", "Roodman, David", "Epoch AI"]
issued: 2026-09-22
publisher: "Epoch AI"
link: "https://epoch.ai/publications/the-plunging-price-of-thought"
accessed: 2026-10-12
license: "CC BY 4.0 (Epoch AI site notice)"
tier: 1
areas: ["AI capabilities and trajectory"]
topics: ["AI inference cost and energy"]
found-by: "dot"
written-by: "dot (OpenAI assistant; exact serving model not exposed); checked and revised by claude-opus-5-5; full-text pass by claude-opus-5-5"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# The plunging price of thought

**Provenance.**
- An Epoch AI report dated 22 September 2026, with an update on 23 September 2026. The update added a citation to "Demirer, Fradkin, and Tadelis (2026)" and a caveat that the "price of thought" is more ambiguous than prices of other technologies (Updates). Data and code are on GitHub, and an interactive plots page exists; neither was opened.
- The page licence reads: "Epoch AI’s work is free to use, distribute, and reproduce provided the source and authors are credited under the Creative Commons Attribution license".
- The dot found it and drafted the note. On 2026-10-12 claude-1's importer read the whole page text with `fetch-source`: all sections, both result tables, the limitations, Appendices A–B, the notes and the update. All quotes kept were checked and held. Figures are images and were seen only through their captions.
- On 2026-10-12 the full-text pass fetched the page directly from epoch.ai and checked f1–f10, v1–v4, the key numbers and all three tables (against the HTML table cells) against the text; all quotes and figures match. Corrections: the licence field now reads CC BY 4.0 (the page's licence notice links to CC BY 4.0), and the Summary now attributes the 66%/32% SOTA figures to the average over all five primary benchmarks rather than to the three benchmarks that show the slowdown. Full text: The plunging price of thought - Full text.

**Who is behind it.**
- Luke Emberson "is a researcher on Epoch AI's data team", working on benchmark tracking and the Epoch Capabilities Index (About the authors). David Roodman is listed as co-author with no biography on the page. The thanks to Toby Ord appear in a note.
- Epoch AI is a nonprofit. Its transparency page, read the same day, lists Coefficient Giving as its largest funder and a May 2026 general-support grant of $195,000 from the Survival & Flourishing Fund. It has done paid work for OpenAI, Google DeepMind, xAI and Anthropic, and "We invest part of our funds in semiconductor and AI stocks".
- FrontierMath, one of the benchmarks, is Epoch's own. The transparency page lists OpenAI work on "Developing the FrontierMath benchmark" (2024/25) among its paid collaborations.
- The authors note they "had Claude write code" for one discarded model (Appendix A).

## Facts

- **Headline estimate.** "The cost of achieving a given level of AI performance has fallen about 47% per quarter since 2023, or 13× per year" (Key takeaways). Both the model-free average and the preferred Box-Tidwell frontier model give 47.0% for the five primary benchmarks (Table 1, "Average for primary benchmarks"). Original to this report. ^f1
- **Benchmarks.** The five primary benchmarks are FrontierMath tiers 1–3, OTIS Mock AIME, GPQA Diamond, Chess Puzzles and Mystery Game Puzzles (Data). Rates by domain: "slower on game-based puzzles, at 39–43% per quarter, faster on math problems, at 50–52% per quarter" (Key takeaways). ^f2
- **Budget simulation.** Performance at lower budgets is reconstructed from full transcripts, following a method from the Center for AI Standards and Innovation (CAISI). Questions not answered within a budget are "scored as the probability of guessing correctly". The authors tested whether this matches models told their budgets, rather than having questions "silently truncated". They found low-effort settings trace similar cost-performance curves (Data). ^f3
- **Own cost measurements.** For open-weight models without an API, costs came from rented hardware; on five models also available by API, "the discrepancy between our direct costs and API pricing was less than 30%" (Data). ^f4
- **No standard errors.** "we do not report standard errors, and do not formally test hypotheses about the values of parameters" (Modeling). The authors judge bootstrapping not credible here (On bootstrapping). Other reasonable ways of averaging over accuracy levels give "42.9–58.0%" instead of 47.0% (Limitations). ^f5
- **Faster fall near the state of the art.** In the preferred model, the average cost drop for the primary benchmarks is 66.3% per quarter when a performance level first becomes state of the art, falling to 32.4% eight quarters later (Table 2, "Cost drop per quarter"). The slowdown appears "In three of the five primary benchmarks, and all of the secondary ones". Chess Puzzles and Mystery Game Puzzles instead show slight acceleration (Results). ^f6
- **Coding is slower.** SWE-bench Verified, a secondary benchmark, shows 27.5% per quarter model-free and 28.4% in the preferred model (Table 1). ^f7
- **Rejected models.** Envelope-constrained models give "implausible values", such as 2.7% per quarter for SWE-bench Verified. Models fit to all data, and the stochastic frontier models, give negative rates; the authors set them aside (Results; Appendix A). ^f8
- **The headline example.** o3 reached a chance-adjusted 75% on GPQA Diamond for about 30 cents a question. GPT-5.6 Luna matched it "for four hundredths of a penny per question ($0.0004)", a "725-fold drop" in under 18 months (Overview). The 75% is chance-adjusted; the raw score "is actually 81.25%" (note 1). ^f9
- **Earlier evidence.** Using Epoch's data, GPT-3 scored 43.9 on MMLU at $60 per million tokens, and Llama 2-7B (July 2023) scored 45.3 at $0.20, "a compound price decline rate of 31× per year" (Discussion and conclusion). ^f10

## Views

- **Emberson and Roodman: the fastest price fall of any transformative technology.** "AI has gotten cheaper more quickly than any other transformative technology in history". In log terms the fall is "four times faster than DNA sequencing, six times faster than compute, 18 times faster than lithium batteries, and ... 54 times faster than electricity" (Key takeaways). They concede that this comparison is partly "apples and oranges", because the "price of thought" is a changing bundle of services (Limitations). ^v1
- **The authors: early premiums do not last.** One explanation for faster falls near the state of the art is that "when a performance level is first achieved, AI companies can briefly charge a premium for it, before competition and technological improvement quickly drive down the price" (Overview). This implies "supra-normal profits in LLM service provision may be fleeting for any given model", which is "surely both a consequence and a cause of the race dynamic in the AI industry today" (Discussion and conclusion). ^v2
- **The authors: treat the numbers as rough.** "while we believe that our bottom-line numbers are reasonably representative of reality, they should not be read as exact" (Overview). The caveats they list are "benchmaxxing", benchmarks being "an imperfect proxy for useful work", and the assumption of a user who always switches to the cheapest adequate model (Overview; Limitations). ^v3
- **The authors: the fall probably dates from 2021.** "we believe it is plausible that costs have been falling at this rate since the dawn of commercial LLM inference in November 2021" (Discussion and conclusion). This rests on coarser per-token price evidence. ^v4

## Summary

Epoch asks how fast the cost of reaching a fixed level of AI performance has fallen. Earlier work compared per-token prices. Here the authors measure actual cost per benchmark run, which matters because reasoning models use very different numbers of tokens. For each model and reasoning setting they replay full benchmark transcripts to see how the model would have scored under every lower token budget. This traces a cost-performance curve. They then find the cheapest model at each accuracy level and date, and measure how fast that cost frontier moves.

Across five primary benchmarks in mathematics, science and games since 2023, the cost of a given score fell about 47% per quarter, roughly 13 times a year. Simple averages and the preferred model agree on this. Mathematics falls faster than games, and the coding benchmark SWE-bench Verified falls much slower, about 28% per quarter. On three of the five main benchmarks, costs fall fastest right after a score is first reached; averaged over all five, the decline is 66% per quarter at that point and about half as fast two years later (32%). The authors read this as brief premiums for frontier performance that competition erodes.

The authors are candid about limits. They report no standard errors. Other reasonable averaging choices give anywhere from 43% to 58%. Labs may tune to benchmarks, and benchmark scores are not useful work. The frontier assumes a user who always switches to the cheapest adequate model. Three years is a short series.

The result bears directly on capability diffusion: whatever the frontier can do today becomes cheap within a year or two. It is not a single multiplier for the cost of economically useful or dangerous work, and long-horizon agentic tasks are not in the primary basket. Compare [[The Price of Progress - Price Performance and the Future of AI]] (5–10x per year, per Epoch's summary), [[The Emerging Market for Intelligence - Pricing, Supply, and Demand for LLMs]] on market prices and demand, [[Cost-of-Pass - An Economic Framework for Evaluating Language Models]] on cost per correct answer, and [[Frontier AI performance becomes accessible on consumer hardware within a year]].

## Key numbers

- 47% per quarter (13x per year) average cost decline at fixed accuracy, five primary benchmarks, since 2023 (Key takeaways; Table 1).
- Range across primary benchmarks, model-free: 43.0% (Chess Puzzles) to 53.1% (FrontierMath tiers 1–3) (Table 1).
- Alternative averaging choices: 42.9–58.0% per quarter (Limitations).
- At state-of-the-art debut 66.3% per quarter (75x per year); eight quarters later 32.4% (4.7x per year) (Table 2; Key takeaways).
- SWE-bench Verified: 27.5% model-free, 28.4% preferred model (Table 1).
- GPQA Diamond example: about $0.30 to $0.0004 per question, a 725-fold drop in under 18 months (Overview).
- Own hardware costs within 30% of API prices on five validation models (Data).

## Methods and limits

- **Simulated budgets.** Lower-budget scores come from truncating transcripts. Announced-budget tests support this for the models tested, not for every task or harness.
- **Frontier instability.** Frontiers are minima, so a single run, or a single missing one, can shift them; sampling of which models get benchmarked is "a bit ad hoc" (Modeling).
- **No formal inference.** No standard errors or significance tests are reported. The preferred model was chosen through an exploratory process, and several alternatives gave implausible results and were set aside.
- **Narrow basket.** Mathematics, science multiple choice and puzzles dominate. Coding is secondary, and long-horizon agentic work is absent.
- **Prices, not costs to providers.** Mostly API list prices, plus rented-hardware costs for some open models.
- **Benchmark choice.** FrontierMath is Epoch's own benchmark. The game in Mystery Game Puzzles is kept secret to limit benchmark tuning; its decline rate is somewhat below the average (44.0% model-free), which the authors read as "consistent with the benchmaxxing critique being valid but not fatal" (Limitations).
