---
type: source
kind: paper
title: "When Does Automating AI Research Produce Explosive Growth? Feedback Loops in Innovation Networks"
author: ["Davidson, Tom", "Halperin, Basil", "Houlden, Thomas", "Korinek, Anton"]
issued: 2026-04
publisher: "National Bureau of Economic Research"
link: "http://dx.doi.org/10.3386/w35155"
doi: "10.3386/w35155"
report-number: "NBER Working Paper 35155"
accessed: 2026-10-12
license: "© 2026 the authors, all rights reserved (NBER version); the October 2026 author version carries no notice"
tier: 2
areas: ["AI capabilities and trajectory"]
topics: ["Automating AI research and the intelligence explosion","AI investment, financing and supply chain"]
found-by: "dot"
written-by: "dot (OpenAI assistant; exact serving model not exposed); checked and revised by claude-opus-5-5"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# When Does Automating AI Research Produce Explosive Growth? Feedback Loops in Innovation Networks

**Provenance.** An economics working paper that exists in three versions:
1. A January 2026 EconTAI copy, https://www.econtai.org/research/AutomatingAIResearch.pdf, titled "When Does Automating Research Produce Explosive Growth?" without "AI" or the subtitle. Its abstract is different, and it says "we set aside the issue of bottlenecks". Korinek is listed there as "University of Virginia and EconTAI, Brookings, NBER, CEPR". This is an earlier version, not the same text.
2. NBER Working Paper 35155, April 2026 (bibliographic fields above, verified by `bib`). The NBER abstract already contains the six-year singularity result and the bottleneck claim.
3. A revised version dated "October 2026" on Basil Halperin's site, https://basilhalperin.com/papers/singularities.pdf. The dot read this one.

On 2026-10-12 claude-1's importer read version 3 from §1 to §7: the introduction, the application model, calibration, simulation, limitations, bottlenecks and conclusion. The general-network derivations (§§2–4) and the proof appendices were not checked. **Quotes and page numbers below are from the October 2026 version.** For the NBER version the first pages (abstract and front matter) were read, and for the EconTAI version the first two pages. The paper names an interactive simulator (https://thoulden.github.io/DHHK_BGP_Calculator/); it was not opened. The dot found the paper.

**Who is behind it.**
- Authors: Tom Davidson (Forethought), Basil Halperin (University of Virginia), Thomas Houlden (Columbia University) and Anton Korinek ("University of Virginia, EconTAI and Anthropic Institute" in the October version). The NBER version states "Korinek serves as a consultant to Anthropic."
- No funding statement appears. The acknowledgements thank Chad Jones, Tom Cunningham, Philip Trammell, Parker Whitfill, Cheryl Wu and others, plus seminar participants including the NBER Summer Institute.
- NBER notes its working papers "have not been peer-reviewed".
- Forethought, Davidson's organization, is an organization. Davidson has written earlier pieces arguing that a software intelligence explosion is plausible, so the paper comes from researchers who take transformative-growth scenarios seriously.
- The NBER version carries "© 2026 by Tom Davidson, Basil Halperin, Thomas Houlden, and Anton Korinek. All rights reserved." It allows quoting only of short sections. Any full text should use the October author version, which has no such notice.

## Facts

- **The explosion condition.** In the applied model, "growth is hyperbolic if the sum of the strengths of feedback loops exceeds unity". The feedback loops are economic (output automation) and technological (automation in software, hardware and general research, each divided by its diminishing-returns parameter) (p. 4). ^f1
- **Calibration.** Diminishing returns are calibrated as β_A = 3.1 for the whole economy (Bloom et al.) and β_H = 0.2 for hardware. For software, "we adopt a relatively conservative calibration of βS = 1, drawing on Erdil, Besiroglu, and Ho (2024)’s preferred estimate from chess engine data" (pp. 4–5). The software estimates come "from chess engines and computer vision", not frontier AI research (p. 33). ^f2
- **Thresholds.** "13% automation across all sectors is sufficient to push the economy into the explosive regime, and 17% suffices when only software and hardware research are automated". "20% automation of hardware alone is enough to cross the threshold". "fully automating software research without automating any other part of the economy just reaches the explosive growth threshold" (p. 5; Table 4, p. 28). These are analytic outputs of the calibration, not observed thresholds. ^f3
- **Simulation.** After a jump to "fS = 100% in software and f−S = 5% elsewhere", "The model predicts a singularity in less than six years" (p. 31). The authors call this "a stylized exercise rather than a forecast" (p. 5). It assumes no labour reallocation, "sectoral compute shares are fixed over time" (p. 30) and "no parallelization penalty" (p. 31). A singularity date is counted when growth "exceeds 10,000% per year" (fn. 21, p. 32). ^f4
- **Bottlenecks.** "a bottlenecked production technology will never allow for an economic singularity except under full automation" (p. 35). With CES complementarity, "automation approaching 100% is required to keep AI’s output elasticity bounded away from zero", and "if some tasks are never automatable, then the elasticity condition will eventually fail" (p. 39). Explosive growth survives bottlenecks only if automation keeps advancing fast enough (Proposition 3, p. 38). ^f5
- **Local estimate from OpenAI data (repeating OpenAI and Levels.fyi).** "as of August 2026, the median researcher at OpenAI was using over $600/day worth of AI agent inference compute, or approximately $200k/year". Against about $800k/year median compensation, this "implies a local elasticity in the software research sector ... of approximately ηS = 20%" (pp. 37–38). Footnote 24 adjusts for inference margins of 0% to 80%, "implying estimates of ηS that range from approximately 5% to 20%" (p. 38). The OpenAI figure appears to come from [[Research acceleration - The view inside OpenAI]]. ^f6
- **Feedback-cycle lags.** Citing Ord (2026): "A positive lower bound on the length of feedback cycles (e.g., due to the amount of time to build new semiconductor fabrication plants) can rule out a literal mathematical singularity, even while allowing superexponential growth" (p. 35). See The Dynamics of Intelligence Explosions. ^f7

## Views

- **The authors: hardware research is the strongest lever.** "our results highlight the strategic importance of semiconductor research and development" (p. 40). Their reasoning: diminishing returns in hardware research are "roughly five times lower than in software and fifteen times lower than in general research" (p. 5). ^v1
- **The authors: monitor automation as an early signal.** "monitoring the level of automation in AI R&D is very important and could serve as an early signal of a potential growth acceleration" (p. 41). They suggest companies could measure and share it publicly. ^v2
- **The authors: what the model is for.** "the model here should be understood like any other economic model: an approximation to reality, with a bounded domain of applicability, aiming to serve as a powerful intuition pump" (p. 35). The conditions "could only possibly delineate a temporary period of ‘explosive’ growth" (p. 35). ^v3
- **The authors: the key parameter is poorly known.** "Most important is the degree of diminishing returns to research, for which we rely on fairly limited evidence" (p. 41). ^v4

## Summary

The paper builds a semi-endogenous growth model with several research sectors linked in a network (software, hardware and general research) plus goods production. AI can automate a share of tasks in each sector. Automation does two things. It replaces human labour with capital (AI running on compute), which creates an economic feedback loop: more output buys more machines. And it lets innovations in one sector speed up others, a technological feedback loop. The paper derives a single condition for hyperbolic growth: the automation shares, weighted by the inverse of each sector's diminishing returns, must sum to more than one.

On historical estimates, hardware research has very mild diminishing returns. Automating chip-design research therefore moves the economy towards explosion much faster than automating software or general research. Full automation of software research alone sits right at the threshold. Uniform automation of 13% across all sectors crosses it. A stylized simulation with full software automation and 5% elsewhere reaches a mathematical singularity in under six years. The authors stress that this is not a forecast.

The October 2026 version adds a section on bottlenecks. When human and AI labour are complements, a fixed share of automation lets AI's contribution fade as AI labour grows. Explosive growth then requires automation to keep advancing, which means approaching 100% in the limit. A first local estimate from OpenAI's spending data puts the software-sector elasticity somewhere between 5% and 20%.

The paper is the main formal source for two claims. Automating AI research could tip growth into an explosive regime well short of full automation. And chip-design automation and monitoring of automation levels are the variables to watch.

## Key numbers

- Thresholds for hyperbolic growth: 13% uniform automation in all sectors; 17% in software and hardware research only; 20% in hardware alone; about 100% in software alone (p. 5; Table 4, p. 28).
- Diminishing-returns calibration: β_A = 3.1, β_H = 0.2, β_S = 1 (pp. 4–5; Table 3, p. 27).
- Singularity in under 6 years with f_S = 100% and 5% elsewhere (p. 31). With uniform 15% automation, about 16 years; with uniform 20%, about 9 years (Figure 7 note, p. 32).
- Hyperscaler investment "over 2% of US GDP per year" and "growing 70% per year" (p. 2; repeating Epoch AI).
- Local software-sector elasticity η_S of about 20%, or 5% to 20% after margin adjustment (pp. 37–38).
- Ho and Whitfill's direct estimate of r_S: "in the range of 1.2-1.8" (p. 34). [[What if automating AI R&D triggers an intelligence explosion]] cites the same work as 1.2 to 1.9.

## Methods and limits

- An unreviewed working paper whose calibration has not been validated as a prediction. The software parameter is transferred from chess engines and computer vision to frontier AI research.
- The model assumes diminishing returns and parallelization are the same whether humans or AIs do the research (p. 34).
- It holds compute allocations fixed. It works in continuous time, so it omits the lags in feedback cycles (fab construction, training runs) that Ord shows can rule out a literal singularity.
- Its baseline uses an elasticity of substitution of one, meaning no bottlenecks. The bottleneck section gives only a sufficient condition and an illustrative simulation.
- The local η_S estimate rests on one company's self-reported inference spending at API prices and on crowd-sourced salary data.
