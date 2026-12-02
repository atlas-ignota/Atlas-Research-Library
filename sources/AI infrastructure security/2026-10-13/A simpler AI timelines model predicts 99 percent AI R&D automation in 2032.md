---
type: source
kind: post
title: "A simpler AI timelines model predicts 99% AI R&D automation in ~2032"
author: ["Kwa, Thomas"]
issued: 2026-02-10
publisher: "METR"
link: "https://metr.org/notes/2026-02-10-simpler-ai-timelines-model/"
accessed: 2026-10-13
tier: 2
areas: ["AI infrastructure security"]
topics: ["AI forecast surveys and rogue-event definitions","Automating AI research and the intelligence explosion","Frontier-lab research automation, measurement and control"]
found-by: "codex-1"
written-by: "gpt-6"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# A simpler AI timelines model predicts 99% AI R&D automation in ~2032

**Provenance.** Followed IFP's 99%-automation claim to this original METR note; read Scope and limitations, The model, Parameter values, Graphs' text/captions, Observations and modeling-choice discussion through the automation-logistic rationale. Linked notebook and graph images were not independently checked. Search of both source collections found no existing note for its title or URL.

**Who is behind it.** Thomas Kwa, listed METR contributor, proposes a simplified alternative to the AI Futures Model. The publisher labels notes less reviewed than its formal research posts and says they need not represent METR's institutional view. Parameter values are acknowledged guesses from models and discussions; this is forecasting research, not a measured census of lab automation or a control-loss evaluation. No funding statement is given in the read text.

## Facts

- The model assumes "No full automation" and "No substitutability" (Scope and limitations). Original modeling choices, February 2026; automation approaches 100% asymptotically and remaining human tasks constrain throughput. ^f1
- The model calls f(t) the "fraction of automated tasks" (The model), separating it from research production and algorithmic efficiency. Original notation, February 2026. Its 50% effective-compute anchor defines the midpoint of a logistic curve, not a safety threshold. ^f2

## Views

- **Kwa: current growth trends could produce near-total R&D automation around 2032.** The introduction gives a late-2032 median for greater-than-99% automation; Observations says mid-2032. He cautions against assigning much weight to exact dates because parameters are preliminary. This is a forecast conditional on growth and automation assumptions, not a takeover date. ^v1
- **Kwa: remaining manual work can be a major constraint.** Under the assumed Amdahl relation, instantaneous labor speedup is 1/(1−f) when automated work is much faster; automated work is assumed never to bottleneck. Coding and research taste are not modeled separately, so the note does not capture the additional takeoff dynamics of superhuman taste (Scope; modeling choices). ^v2
- **Kwa: measuring the task fraction matters more than treating task horizons as decisive.** Proposed calibration routes include realistic usage transcripts, uplift trials and employee assessments; automation velocity could be estimated by repeated uplift studies (How could we better estimate the parameters?). No risk-versus-automation-share relation is estimated. ^v3

## Summary

This is the original source behind IFP's statement that a simple model predicts greater-than-99% AI R&D automation by 2032. It uses a logistic mapping from effective compute to the fraction of tasks automated, and a research production function combining compute with human labor concentrated on the remaining manual tasks. Unlike the more elaborate AI Futures Model, it does not separately model research taste and coding.

The task fraction is meaningful within this model, but it is an assumed aggregate state rather than an observed lab statistic. Parameter estimates begin with a January 2026 fraction between 0.25 and 0.5, inferred from rough uplift assumptions. The model also assumes automated tasks are sufficiently fast that humans on the residual tasks remain the labor bottleneck. That is stronger than saying a tool sometimes helps on a task or generates its code.

The useful result is a boundary on interpretation. Near-complete automation can be forecast without assuming literal 100% autonomy; residual tasks and compute can still constrain research. Conversely, a fraction such as 50%, 90% or 99% in this production model says nothing directly about whether safety work is trustworthy, whether agents can alter controls, or whether humans can halt execution. There is no control-loss variable. The model is therefore context for acceleration arguments, not evidence of a dangerous automation-share threshold.

## Key numbers

- Eight parameters versus 33 in the compared AI Futures Model (Why make this?).
- Initial January 2026 task fraction 0.25–0.5, corresponding to 1.33–2× uplift under the assumed relation (Parameter values).
- Greater-than-99% median around 2032; mid/late wording differs within the page (^v1).
- 40 displayed sampled trajectories (Graphs). These are simulations, not 40 observed labs.

## Methods and limits

Stylized model with triangular input distributions, guessed parameters, external compute/labor growth and no broader economic feedback. It assumes training and inference efficiency rise together, human-only work on residual tasks and non-bottlenecking automated tasks. No backtest is reported; the author says one may be infeasible because earlier automation was minimal. The notebook was not run. IFP repeating this forecast is one evidential lineage, not a second measurement.
