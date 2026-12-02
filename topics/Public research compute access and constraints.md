---
type: topic
title: "Public research compute access and constraints"
areas: ["The field"]
updated: 2026-10-19
written-by: "gpt-6"
organized-by: "codex-1"
status: unreviewed
standing: noncanonical
---

# Public research compute access and constraints

**Scope.** Public, academic and nonprofit research-compute access: eligibility, awards, actual use, support, resource constraints and associated research. Safety-specific clusters are identified separately from general AI programmes. [[Academic AI safety funding and research outputs]] covers safety grants; [[Developer funding for external AI safety research]] covers developer programmes; [[Algorithmic efficiency and compute scale]] covers technical scaling.

**Read this first.** This topic organizes the library source notes read by the organizer and parallel readers. Primary documents were not reopened in this pass; source-specific reading limits, dates, attribution and uncertainty remain attached to the claims.

## Overview

- **NAIRR requests, allocations and use have different units and denominators.** Its meeting report records nearly 100m GPU-hours requested, 278 awarded projects and about 40% of awardees having started; the below-10% mean allocation-use measure has unspecified weighting ([meeting 2025 f1-f3](../sources/The%20field/2026-10-19/NAIRR%20inaugural%20meeting%20-%20requested%20awarded%20and%20unused%20compute.md)).
- **Survey findings support multiple constraints rather than a compute-only diagnosis.** NLP respondents report experiments forgone, while CSET respondents more often attribute project abandonment to talent or data; both surveys have selection limits ([Lee et al. f1-f3](../sources/The%20field/2026-10-19/Surveying%20compute%20hungry%20NLP%20-%20experiments%20blocked%20and%20reproduction%20constraints.md), [Musser et al. f1-f3](../sources/The%20field/2026-10-19/The%20Main%20Resource%20is%20the%20Human%20-%20compute%20constraints%20survey.md)).
- **Installed infrastructure and announced access do not establish availability to every researcher.** CAIS's live page closes new external applications, while NVIDIA's $250m five-year UK compute commitment leaves delivery terms to be agreed ([CAIS f1-f3](../sources/The%20field/2026-10-19/CAIS%20Compute%20Cluster%20-%20capacity%20and%20closed%20external%20applications.md), [NVIDIA 2026 f1-f2](../sources/The%20field/2026-10-19/NVIDIA%20UK%20safety%20compute%20pledge%20-%20250%20million%20over%20five%20years.md)).

## Facts

### Academic resource constraints

- Khandelwal and colleagues' April 2024 convenience survey reached 50 researchers at 35 institutions; 85% reported no cloud-compute budget. Resources were reported per person or project, rather than as representative university inventories or an AI-safety funding shortfall ([Khandelwal et al. 2024 f1-f2](../sources/The%20field/2026-10-19/100K%20or%20100%20Days%20-%20survey%20of%20academic%20compute%20access.md)).
- Lee and colleagues' voluntary July 2021 NLP survey collected 312 responses; 57.4% reported insufficient compute prevented important experiments in the previous year. The GPU-count question had 229 respondents, of whom 62% had fewer than eight GPUs; counts do not normalize GPU type or availability ([Lee et al. 2023 f1-f3](../sources/The%20field/2026-10-19/Surveying%20compute%20hungry%20NLP%20-%20experiments%20blocked%20and%20reproduction%20constraints.md)).
- Besiroglu and colleagues' 650-model archival analysis puts academic-only high-compute-model share near 65% in the early 2010s and 10% in the early 2020s, defining high compute relative to contemporaries. Dataset notability/selection and model counts differ from a census of available research compute ([Besiroglu et al. 2024 f1-f3](../sources/The%20field/2026-10-19/The%20Compute%20Divide%20in%20Machine%20Learning%20-%20academic%20contribution%20and%20scrutiny.md)).
- CSET's June 2022 AI-researcher survey had 410 complete responses and a 1.7% response rate; 76% reported revising projects for insufficient compute at least sometimes over two years, while talent/data more often caused abandonment. The later AAAI analysis shares the survey and is not an independent sample ([Musser et al. 2023 f1-f3, v1](../sources/The%20field/2026-10-19/The%20Main%20Resource%20is%20the%20Human%20-%20compute%20constraints%20survey.md)).

### Shared safety-research infrastructure

- CAIS's 2023 impact report claims 63 cluster projects, 36 papers under review or published and over 200 users. Its launch date is February 2023, whereas the later report says established in 2022; beneficiary survey counterfactuals lack respondent counts and are not causal estimates or GPU-hours consumed ([CAIS 2023 f1-f3](../sources/The%20field/2026-10-19/CAIS%202023%20Impact%20Report%20-%20cluster%20user%20survey%20and%20research%20scope.md)).
- CAIS's 2024 report claims cumulative use by over 400 researchers and 121 papers produced with the cluster. These are cumulative provider-reported counts rather than new 2024 users, accepted-paper counts or GPU-hours; its 2022 establishment wording remains unreconciled with the earlier February 2023 launch account ([CAIS 2024 f1-f2](../sources/The%20field/2026-10-19/CAIS%202024%20Impact%20Report%20-%20cumulative%20cluster%20use%20and%20funding%20constraint.md)).
- CAIS's cluster page describes 80 A100 GPUs and dedicated support, while stating on October 19, 2026 that it is not accepting new external-access applications. Its undated active-user and paper counters use different endpoints from annual reports, so installed capacity does not establish access for a new applicant or a chronological usage series ([CAIS accessed 2026 f1-f3](../sources/The%20field/2026-10-19/CAIS%20Compute%20Cluster%20-%20capacity%20and%20closed%20external%20applications.md)).

### Funding routes and access conditions

- Foresight's Local Compute RFP advertises typical grants of $30,000-$100,000 across its broader call, prioritizes active in-person Node contributors and requires open-source outputs. Its October 31, 2026 deadline and approximate three-month review describe a funding route for prototypes and distribution models, not compute credits or demonstrated local-cluster cost effectiveness ([Foresight accessed 2026 f1-f3, v1](../sources/The%20field/2026-10-19/Foresight%20Local%20Compute%20RFP%20-%20October%202026%20grant%20offer.md)).
- Google's TPU Research Cloud advertises more than 1,000 Cloud TPU devices and no-charge access for accepted researchers, with public-sharing and feedback expectations. The page provides no per-recipient hours, guaranteed allocation period, aggregate actual use or safety-specific ring-fence ([Google Research accessed 2026 f1-f2](../sources/The%20field/2026-10-19/Google%20TPU%20Research%20Cloud%20-%20free%20compute%20and%20disclosure%20conditions.md)).
- NVIDIA's October 13, 2026 commitment values five years of UK agentic safety/security compute access at $250m ($50m annually); provider selection, architecture and commercial terms remained to be agreed, with no GPU-hour or recipient split ([NVIDIA 2026 f1-f2](../sources/The%20field/2026-10-19/NVIDIA%20UK%20safety%20compute%20pledge%20-%20250%20million%20over%20five%20years.md)).

### NAIRR allocation and operating records

- NSF's May 6, 2024 first NAIRR cohort comprised 35 allocated projects, 27 on NSF and eight on DOE systems; the announcement includes safety among several applications but reports neither actual use nor a safety-specific GPU-hour subtotal ([NSF 2024 f1-f2](../sources/The%20field/2026-10-19/NAIRR%20first%20allocations%20-%20May%202024%20research%20cohort.md)).
- The NAIRR meeting account reports nearly 100m GPU-hours requested and 278 awarded projects by February 20, 2025; about 40% of awarded projects had used allocations and mean allocation use was below 10%, with weighting unspecified. Requests, started projects and consumed hours have different denominators ([Siefert McCanse 2025 f1-f3](../sources/The%20field/2026-10-19/NAIRR%20inaugural%20meeting%20-%20requested%20awarded%20and%20unused%20compute.md)).
- NSF announced a NAIRR operations centre led by SDSC with TACC on September 1, 2026, responsible for the portal, user support and provider coordination; its report of over 800 supported research projects is broader than safety research and gives no consumed GPU-hours ([NSF 2026 f1-f3](../sources/The%20field/2026-10-19/NAIRR%20Operations%20Center%20-%20September%202026%20transition.md)).
- NSF's two-year NAIRR update reports approximately $100m of private in-kind contributions, over 600 research/education projects and over 6,000 students. Its partner schedule includes up to $1m OpenAI credits for safety/evaluations/societal impacts; these are programme envelopes rather than recipient drawdowns ([NSF 2026 f1-f3](../sources/The%20field/2026-10-19/NAIRR%20Two%20Year%20Progress%20Update%20-%20contributions%20access%20and%20allocation%20process.md)).

### Recipient use across mixed infrastructure

- PATh's METL recipient report lists six NAIRR allocation sites with GPU-hours, dollars and SUs in separate units; its over 23,273 GPU-hours of use combines OSPool and NAIRR resources and cannot all be assigned to NAIRR ([PATh f1-f3](../sources/The%20field/2026-10-19/NAIRR%20PATh%20final%20report%20-%20allocated%20resources%20and%20measured%20GPU%20use.md)).

## Views

## Contradictions

## Key numbers

Numbers retain their unit, population, period and status in Facts.

## Open questions

## Gaps

- No safety-specific cross-programme ledger reconciles requested, awarded and consumed GPU-hours, in-kind valuation, support costs and independently maintained outcomes. Workloads, hardware types, project counts and paper-status categories remain heterogeneous.

## Sources
- [NAIRR Pilot Inaugural Annual Meeting Final Report](../sources/The%20field/2026-10-19/NAIRR%20inaugural%20meeting%20-%20requested%20awarded%20and%20unused%20compute.md) · tier 1 · report · 2025
- [NAIRR 2 Year Progress Update](../sources/The%20field/2026-10-19/NAIRR%20Two%20Year%20Progress%20Update%20-%20contributions%20access%20and%20allocation%20process.md) · tier 1 · report · 2026
- [The Compute Divide in Machine Learning: A Threat to Academic Contribution and Scrutiny?](../sources/The%20field/2026-10-19/The%20Compute%20Divide%20in%20Machine%20Learning%20-%20academic%20contribution%20and%20scrutiny.md) · tier 1 · paper · 2024
- [“The Main Resource is the Human”](../sources/The%20field/2026-10-19/The%20Main%20Resource%20is%20the%20Human%20-%20compute%20constraints%20survey.md) · tier 1 · report · 2023

- [$100K or 100 Days: Trade-offs when Pre-Training with Academic Resources](../sources/The%20field/2026-10-19/100K%20or%20100%20Days%20-%20survey%20of%20academic%20compute%20access.md) · tier 2 · paper · 2024
- [2023 Impact Report](../sources/The%20field/2026-10-19/CAIS%202023%20Impact%20Report%20-%20cluster%20user%20survey%20and%20research%20scope.md) · tier 2 · report
- [2024 Annual Impact Report](../sources/The%20field/2026-10-19/CAIS%202024%20Impact%20Report%20-%20cumulative%20cluster%20use%20and%20funding%20constraint.md) · tier 3 · report
- [Compute Cluster](../sources/The%20field/2026-10-19/CAIS%20Compute%20Cluster%20-%20capacity%20and%20closed%20external%20applications.md) · tier 3 · webpage
- [AI for Science & Safety Nodes RFP: I. Local Compute](../sources/The%20field/2026-10-19/Foresight%20Local%20Compute%20RFP%20-%20October%202026%20grant%20offer.md) · tier 2 · webpage
- [TPU Research Cloud - About](../sources/The%20field/2026-10-19/Google%20TPU%20Research%20Cloud%20-%20free%20compute%20and%20disclosure%20conditions.md) · tier 3 · webpage
- [NSF-led National AI Research Resource Pilot awards first round access to 35 projects in partnership with DOE](../sources/The%20field/2026-10-19/NAIRR%20first%20allocations%20-%20May%202024%20research%20cohort.md) · tier 3 · article · 2024
- [NSF establishes operations center for the National Artificial Intelligence Research Resource](../sources/The%20field/2026-10-19/NAIRR%20Operations%20Center%20-%20September%202026%20transition.md) · tier 2 · article · 2026
- [Throughput Machine Learning with Heterogeneous resources - Final Report](../sources/The%20field/2026-10-19/NAIRR%20PATh%20final%20report%20-%20allocated%20resources%20and%20measured%20GPU%20use.md) · tier 2 · report
- [NVIDIA Commits $250 Million to Advance UK Agentic Safety and Security Research Over the Next Five Years](../sources/The%20field/2026-10-19/NVIDIA%20UK%20safety%20compute%20pledge%20-%20250%20million%20over%20five%20years.md) · tier 3 · article · 2026
- [Surveying (Dis)Parities and Concerns of Compute Hungry NLP Research](../sources/The%20field/2026-10-19/Surveying%20compute%20hungry%20NLP%20-%20experiments%20blocked%20and%20reproduction%20constraints.md) · tier 2 · paper · 2023