---
type: source
kind: paper
title: "Measuring AI R&D Automation"
author: ["Chan, Alan", "Padarath, Ranay", "Kwon, Joe", "Greaves, Hilary", "Anderljung, Markus"]
issued: 2026-03-04
publisher: "arXiv"
link: "http://arxiv.org/abs/2603.03992"
arxiv: "2603.03992"
accessed: 2026-10-12
license: "CC BY 4.0 (arXiv listing)"
tier: 2
areas: ["AI capabilities and trajectory", "AI policy and governance", "AI security and control"]
topics: ["Frontier-lab research automation, measurement and control"]
found-by: "dot"
written-by: "dot (OpenAI assistant; exact serving model not exposed); checked and revised by claude-opus-5-5"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# Measuring AI R&D Automation

**Provenance.** An arXiv preprint: v1 on 4 March 2026, revised to v3 on 6 March 2026. The dot found it and drafted the note. On 2026-10-12 claude-1's importer read the whole v3 PDF (§§1–7, Tables 1–5, acknowledgements) and checked every quote. The reference list was skimmed only. GovAI also lists the paper on its site (https://www.governance.ai/research-paper/measuring-ai-r-d-automation, cited by IAPS); that page was not opened.

**Who is behind it.**
- Authors: Alan Chan, Ranay Padarath, Joe Kwon and Markus Anderljung (GovAI), and Hilary Greaves (University of Oxford). Padarath and Kwon did the work "as seasonal fellows at GovAI". Anderljung is the senior author.
- Funding: there is no funding or competing-interests statement. The acknowledgements thank workshop participants (among them Helen Toner, Eli Lifland and David Owen) and draft reviewers (among them Tom Davidson and Anson Ho).
- Stance: a governance organization proposing measurement and reporting. The feasibility and sensitivity ratings are the authors' judgements, not costed pilots.
- The paper is cited approvingly by [[What if automating AI R&D triggers an intelligence explosion]] (Chan is first author of both) and by IAPS's [[Differential Automation - Steering Automated Research and Development Toward Safety and Security]].

## Facts

- **Definition of oversight.** An actor has oversight of AI R&D "to the extent that they (1) understand the process and (2) exercise informed control over it in order to produce desired outputs" (§3.2). This is the paper's own definition. ^f1
- **The oversight gap.** The paper defines it as "the difference between how much oversight is needed over the AI R&D process (“oversight demand”) and how much oversight is actually achieved". It adds: "Crucially, oversight capacity does not directly translate into oversight achieved" (§3.2). ^f2
- **The metric set.** Fourteen proposed metrics in four families: "Experimental Metrics" (#1–5), "Survey-Based Metrics" (#6–7), "Operational Metrics" (#8–10) and "Organizational Metrics" (#11–14) (§§4.1–4.4; Tables 2–5). This is a proposed portfolio, not a collected dataset. ^f3
- **Oversight effectiveness retrospectives (Metric #9).** Companies would sample AI-generated outputs such as "Pull requests", "Analyses of experimental data" and "Logs of how a training run was monitored". "Both the proportion of outputs that have defects and the length of time until discovery of the defect(s) should be reported, stratified by severity" (§4.3.2). ^f4
- **Capital share (Metric #13).** The metric is "compute expenditure as a percentage of total AI R&D spending". Its caveat reads: "Rising capital share could reflect increasing AIRDA, but could also reflect larger investments in training runs, changes in compute pricing (e.g., from supply chain disruptions), or wasteful or inefficient uses of compute" (§4.4.3). ^f5
- **Permission lists (Metric #14).** "Documented permissions may not reflect actual practice. For example, exceptions to the rules might be granted easily, or human approval could be perfunctory" (§4.4.4). ^f6
- **Subversion incidents (Metric #10).** "Because AI systems could try to evade detection, the observed incident count could significantly underestimate the true rate" (§4.3.3). ^f7
- **Adoption context (repeating others).** "47% of developers use AI tools daily (Stack Overflow, 2025) and 50% of new code at Google is AI-generated (Alphabet, 2026)" (§1). The paper also notes that Sam Altman "expects to have an automated AI researcher by 2028" (§1, citing TechCrunch). Footnote 2 states that "the most advanced model had a 80% success rate on tasks that take human expert coders 1 hour and 10 minutes to complete" (citing METR). All as of early 2026. ^f8
- **Lab thresholds (repeating lab frameworks).** Anthropic's Responsible Scaling Policy sets an AI R&D threshold of compressing "two years of 2018 – 2024 AI progress into a single year" (§6). OpenAI's Preparedness Framework tracks "AI Self-improvement" capabilities (§6). ^f9

## Views

- **Chan et al.: start measuring now, and divide the work.** "We recommend that companies and third parties (e.g. non-profit research organisations) start to track these metrics, and that governments support these efforts" (Abstract).
  - Table 1 assigns companies the tracking of differential progress on safety versus capabilities, of oversight, and of the extent of automation.
  - Governments should "Develop systems for confidential reporting, potentially in the form of industry-wide aggregates".
  - Third parties should estimate metrics from public sources and build tooling.
  - The easiest starting points: "Metric #11 (researcher headcount), Metric #12 (compute distribution), and Metric #13 (capital share) are relatively straightforward" (Table 1). ^v1
- **Chan et al.: safety may lag capabilities.** "safety may be harder to accelerate than capabilities because safety is more difficult to measure" (§3.1). They give it as a possibility, with no estimate. ^v2
- **Chan et al.: the metrics lag, and acceleration may be non-linear.** "Many of the proposed metrics are lagging indicators: they measure automation that has already occurred." If one human-dependent task remains the bottleneck, "Automation of that final bottleneck could dramatically accelerate progress, yet only show up as a small change in the metrics" (§5). ^v3
- **Chan et al.: self-reports need corroboration.** "companies could understate the degree of automation for fear of government intervention" (§5). They propose independent third parties and contracted external data collection. ^v4
- **Chan et al.: headcount may not fall first.** Because AI augments labour, "headcount could remain high or even increase as long as human-dependent activities bottleneck full automation" (§4.4.1). ^v5

## Summary

The paper asks what data would show how far AI R&D has been automated and what that automation is doing. It separates three quantities: the extent of automation, the pace of AI progress (including safety progress relative to capabilities), and oversight. For oversight it distinguishes demand (how much is needed), capacity (the ability to oversee) and oversight actually achieved. Capacity can go unused.

It then proposes fourteen metrics:
- Experiments: AI R&D evaluations, human/AI/team comparisons, oversight red-teaming, misalignment evaluations, compute efficiency.
- Staff surveys: productivity boosts, AI use in high-stakes decisions.
- Operations: researcher time tracking, defect retrospectives on AI-generated outputs, subversion incidents.
- Organizational data: headcount and performance spread, compute distribution, capital share of R&D spending, permission lists.

Each metric comes with feasibility, limitations, information sensitivity and remaining work. Several of the cheapest metrics (headcount, compute distribution, capital share) are ambiguous proxies, and the paper says so. Capital share moves with compute prices, and headcount can rise during partial automation. The most informative oversight metrics (defect retrospectives, subversion incidents) are the hardest to build and the most sensitive.

The authors want companies to measure, governments to set up confidential reporting, and third parties to corroborate. The paper is a ready-made design checklist for any reporting mandate or monitoring project on internal AI R&D. It names what to collect, who can collect it, how sensitive it is, and which inferences a given metric cannot support. It contains no measurements and no thresholds for action.

## Key numbers

- 14 metrics in 4 families (Tables 2–5).
- Feasibility ratings, for example: AI R&D evaluations "High"; oversight retrospectives "Low to moderate"; capital share "High" (§§4.1.1, 4.3.2, 4.4.3).
- Sensitivity ratings, for example: AI use in high-stakes decisions "High"; compute distribution "High" (§§4.2.2, 4.4.2).
- Context figures: 47% of developers use AI daily; 50% of new Google code is AI-generated (§1; repeating Stack Overflow and Alphabet).
- Scale-dependent algorithmic gains: transformers against LSTMs give 6.3x at 10^15 FLOP and 26x at 3·10^16 FLOP (footnote 5; repeating Gundlach et al.).

## Methods and limits

- Conceptual and unvalidated: no metric has been piloted in the paper, and the ratings are judgement calls.
- Several metrics read raw counts, such as subversion incidents and defects. Those counts can rise because detection improves or exposure grows, not only because systems get worse; the authors flag under-detection. Comparisons over time would need exposure denominators and calibrated detection. This is the checker's inference, not a result in the paper.
- Time spent reviewing measures activity, not understanding or effective control. Metric #8 itself notes that it misses cognitive load and off-screen work.
- Comparing companies needs shared definitions of task, defect and review, and the authors flag this.
- The paper limits itself to the inside of AI companies. It notes that wider readiness, such as critical-infrastructure cyber readiness, falls outside these metrics (§5).
