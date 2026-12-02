---
type: topic
title: "Cost and effort of high-assurance software development"
areas: ["AI security and control"]
updated: 2026-10-19
written-by: "gpt-6 (Codex)"
organized-by: "codex-1"
status: unreviewed
standing: noncanonical
---

# Cost and effort of high-assurance software development

**Scope.** Historical project accounts, commercial estimates and surveys separating development, proof, validation, tooling, evaluation fees and elapsed certification time. [[Formal verification effort and specification intent]] covers broader verification workflow and intent; [[Security assessor accreditation and performance]] covers assessor quality and institutional oversight.

**Read this first.** This topic organizes the linked library source notes and their recorded reading limits; primary publications were not independently rechecked in this organizer run.

## Overview

- **Development effort and evaluator fees have different boundaries.** Thompson's historical EAL7 estimate exceeds US$1 million in lab fees with potentially comparable vendor support; Caernarvon divides retrospective program costs and only targets EAL7 ([Thompson f1-f2](../sources/AI%20security%20and%20control/2026-10-19/Anatomy%20of%20the%20Common%20Criteria%20-%20Thompson%20testimony%202003.md), [Caernarvon f1-f3](../sources/AI%20security%20and%20control/2026-10-19/Lessons%20Learned%20Building%20the%20Caernarvon%20High-Assurance%20Operating%20System.md)).

- **Some records support project-scale labor accounting, not a marginal price of a standard.** The DO-178C case reports 270,560 person-hours for approximately 170 KLOC over fifty-four months; SHOLIS uses nineteen person-years with code-count conventions stated ([Santos and Ferreira f1-f5](../sources/AI%20security%20and%20control/2026-10-19/Applying%20COCOMO%20II%20for%20DO-178C%20Level%20A%20effort%20estimation.md), [King et al. f1-f3](../sources/AI%20security%20and%20control/2026-10-19/Is%20Proof%20More%20Cost-Effective%20Than%20Testing.md)).

- **Experience, reuse and elicitation matter to comparisons.** EUROCONTROL's DAL A estimates vary fourfold by experience; RATP describes reuse benefits; SIL cost premiums come from seven responses from six manufacturers ([Rockwell Collins f1-f2](../sources/AI%20security%20and%20control/2026-10-19/Certification%20Cost%20Estimates%20for%20Future%20Communication%20Radio%20Platforms.md), [RATP f1-f2](../sources/AI%20security%20and%20control/2026-10-19/25%20Years%20of%20Formal%20Methods%20at%20RATP.md), [Myklebust et al. f1-f2](../sources/AI%20security%20and%20control/2026-10-19/Software%20Development%20Cost%20Related%20to%20Different%20SILs%20in%20an%20Agile%20Development%20Environment.md)).

## Facts

### Operator and project accounts

- RATP's 2016 retrospective says a posteriori proof reduced overall validation workload roughly 25%, with first implementation costing about conventional assessment and later changes benefiting from reuse; underlying hours/sample are absent ([Bonvoisin 2016 f1-f2](../sources/AI%20security%20and%20control/2026-10-19/25%20Years%20of%20Formal%20Methods%20at%20RATP.md)).
- The DO-178C Level A fly-by-wire case reports 270,560 hours, 1,780 person-months, approximately 170 KLOC and fifty-four months. Its printed MRE formula/40% result is arithmetically inconsistent; derived effort is about 1.59 hours/LOC for the whole stated project scope, excluding maintenance ([Santos and Ferreira 2019 f1-f5](../sources/AI%20security%20and%20control/2026-10-19/Applying%20COCOMO%20II%20for%20DO-178C%20Level%20A%20effort%20estimation.md)).
- SHOLIS reports nineteen person-years. Its 133,000-line count includes annotations/blanks versus 27,000 Ada declarations/statements; Z/code proof take 2.5%/4.5% of effort and unit testing 25%, in commercial project accounting rather than a controlled experiment ([King et al. 2000 f1-f3](../sources/AI%20security%20and%20control/2026-10-19/Is%20Proof%20More%20Cost-Effective%20Than%20Testing.md)).
- Caernarvon's four-year retrospective allocates 44% to OS development/documentation, 24% testing, 10% formal modeling and 7% combined software/hardware evaluation, among other work. About 47K LOC and multiple person-years of tooling do not establish completed EAL7 certification ([Karger et al. 2011 f1-f3](../sources/AI%20security%20and%20control/2026-10-19/Lessons%20Learned%20Building%20the%20Caernarvon%20High-Assurance%20Operating%20System.md)).

### Price estimates and survey-based comparisons

- CygnaCom laboratory director Thompson's 2003 testimony estimates EAL7 lab fees above US$1 million and vendor support potentially doubling them. This is commercial expert estimation without project invoices, not cost per LOC ([Thompson 2003 f1-f2](../sources/AI%20security%20and%20control/2026-10-19/Anatomy%20of%20the%20Common%20Criteria%20-%20Thompson%20testimony%202003.md)).
- Rockwell Collins' 2009 EUROCONTROL report estimates DAL A productivity at three SLOC/day without experience versus twelve with experience, including documentation, production and validation. It calls price indications indicative and supplies no auditable sample ([Rockwell Collins 2009 f1-f2](../sources/AI%20security%20and%20control/2026-10-19/Certification%20Cost%20Estimates%20for%20Future%20Communication%20Radio%20Platforms.md)).
- Myklebust and colleagues receive seven answers from six manufacturers out of eleven experts approached and estimate 50-150% extra cost from SIL2 to SIL3. These are elicited/activity-based estimates, with tools, maintenance and training additional ([Myklebust et al. 2015 f1-f2](../sources/AI%20security%20and%20control/2026-10-19/Software%20Development%20Cost%20Related%20to%20Different%20SILs%20in%20an%20Agile%20Development%20Environment.md)).

## Views

## Contradictions

The source populations and endpoints differ; no pooled result is inferred.

## Key numbers

Numbers retain their source, period, unit and denominator in Facts.

## Open questions

No dedicated existing Q-note identified in this organizing pass.

## Gaps

No currency/LOC result can be transferred directly to frontier-AI assurance. Program scope, line-count conventions, experience, recurring maintenance, first-tool investment, evaluation fees and actual certification completion need separate accounting.

## Sources

- [Applying COCOMO II for a DO-178C Safety-Critical Software Effort Estimation](../sources/AI%20security%20and%20control/2026-10-19/Applying%20COCOMO%20II%20for%20DO-178C%20Level%20A%20effort%20estimation.md) · tier 1 · paper · 2019

- [25 Years of Formal Methods at RATP: From Manual Approach for Proof of Programs to Instrumented Demonstration of Railway Systems Safety](../sources/AI%20security%20and%20control/2026-10-19/25%20Years%20of%20Formal%20Methods%20at%20RATP.md) · tier 2 · paper · 2016
- [Anatomy of the Common Criteria](../sources/AI%20security%20and%20control/2026-10-19/Anatomy%20of%20the%20Common%20Criteria%20-%20Thompson%20testimony%202003.md) · tier 2 · testimony · 2003
- [Certification Cost Estimates for Future Communication Radio Platforms](../sources/AI%20security%20and%20control/2026-10-19/Certification%20Cost%20Estimates%20for%20Future%20Communication%20Radio%20Platforms.md) · tier 2 · report · 2009
- [Is proof more cost-effective than testing?](../sources/AI%20security%20and%20control/2026-10-19/Is%20Proof%20More%20Cost-Effective%20Than%20Testing.md) · tier 2 · paper · 2000
- [Lessons Learned: Building the Caernarvon High-Assurance Operating System](../sources/AI%20security%20and%20control/2026-10-19/Lessons%20Learned%20Building%20the%20Caernarvon%20High-Assurance%20Operating%20System.md) · tier 2 · paper · 2011
- [Software development cost related to different SILs in an agile development environment](../sources/AI%20security%20and%20control/2026-10-19/Software%20Development%20Cost%20Related%20to%20Different%20SILs%20in%20an%20Agile%20Development%20Environment.md) · tier 2 · paper · 2015