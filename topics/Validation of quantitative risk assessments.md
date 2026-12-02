---
type: topic
title: "Validation of quantitative risk assessments"
areas: ["AI security and control"]
updated: 2026-11-06
written-by: "gpt-6 (Codex; serving variant not exposed)"
organized-by: "codex-1"
status: unreviewed
standing: noncanonical
---

# Validation of quantitative risk assessments

**Scope.** Calibration of expert elicitation and prospective risk models, cyber risk-reduction estimates, nuclear/aviation comparisons, Shuttle hindsight and hazard-assessment adoption. [[Engineering assurance cases for AI safety]] covers assurance arguments; [[AI progress measurement and forecasting]] covers broader AI forecasts.

**Read this first.** This note organizes library source records. Their reading, edition, attribution and verification limits apply; the organizer did not reopen primary publications or reproduce experiments.

## Overview

- **The 2006 TU Delft synthesis reports performance weighting beating equal weighting and the best expert in 27 cases and matching the best expert in 15; its combined-score comparison uses the same calibration questions for fitting and evaluation.** [TU Delft expert judgment data base f2](../sources/AI%20security%20and%20control/2026-10-16/TU%20Delft%20expert%20judgment%20data%20base.md)

- **The 2008 comment on Cooke's method found no significant performance-weighted versus equal-weighted combined-score difference in its leave-one-out reanalysis, reporting Wilcoxon p=0.48; the 14 underlying datasets were not randomly sampled.** [Comment on Cooke's classical method f2](../sources/AI%20security%20and%20control/2026-10-16/Comment%20on%20Cooke's%20classical%20method.md)

- **Papadatos and coauthors' May 2026 quantitative AI-risk project explicitly states that its model has not yet been validated against real-world incident data.** [Quantitative AI risk assessment: a starting point f2](../sources/AI%20security%20and%20control/2026-10-16/Quantitative%20AI%20risk%20assessment%20-%20a%20starting%20point.md)

- **NASA's 2011 Shuttle risk-progression study reconstructs earlier configurations using later knowledge and STS-119 mission assumptions; its historical risk curve does not reproduce estimates available to decision makers before those flights.** [Shuttle Risk Progression: Use of the Shuttle Probabilistic Risk Ass… f1](../sources/AI%20security%20and%20control/2026-10-16/Shuttle%20Risk%20Progression%20-%202011%20NASA%20reconstruction.md)

## Facts

### Expert-elicitation validation

- The 2006 TU Delft synthesis reports performance weighting beating equal weighting and the best expert in 27 cases and matching the best expert in 15; its combined-score comparison uses the same calibration questions for fitting and evaluation. [TU Delft expert judgment data base f2](../sources/AI%20security%20and%20control/2026-10-16/TU%20Delft%20expert%20judgment%20data%20base.md)

- The 2008 comment on Cooke's method found no significant performance-weighted versus equal-weighted combined-score difference in its leave-one-out reanalysis, reporting Wilcoxon p=0.48; the 14 underlying datasets were not randomly sampled. [Comment on Cooke's classical method f2](../sources/AI%20security%20and%20control/2026-10-16/Comment%20on%20Cooke's%20classical%20method.md)

- Colson and Cooke's cross-validation study reports performance weighting beating equal weighting in 26 of 33 studies at an 80% training split on its relative validity index; this evaluates held-out calibration questions rather than 26 successful accident forecasts. [Cross validation for the classical model of structured expert judgment f3](../sources/AI%20security%20and%20control/2026-10-16/Cross%20validation%20for%20the%20classical%20model%20of%20structured%20expert%20judgment.md)

### AI quantitative-risk proposals and validation

- Wisakanto and coauthors' 2025 AI-PRA proposal acknowledges difficult validation for novel risks and calls for hindcasting and tracking observable indicators; these are future validation routes rather than demonstrated calibration gains. [Adapting Probabilistic Risk Assessment for AI f2](../sources/AI%20security%20and%20control/2026-10-16/Adapting%20Probabilistic%20Risk%20Assessment%20for%20AI.md)

- Papadatos and coauthors' May 2026 quantitative AI-risk project explicitly states that its model has not yet been validated against real-world incident data. [Quantitative AI risk assessment: a starting point f2](../sources/AI%20security%20and%20control/2026-10-16/Quantitative%20AI%20risk%20assessment%20-%20a%20starting%20point.md)

### Cyber risk-reduction estimates and validation

- As a cyber risk-model comparator, McQueen and colleagues retrospectively estimate benefits for one anonymous partial SCADA system after modification/retest, without having designed its tests. Reported Nessus findings fall 154 to 21, worst-machine findings 19 to 11 and open TCP services 298 to 95; these count different objects. Time-to-compromise is modeled from vulnerabilities and attacker skill, with some costs chosen arbitrarily and statistical validation left to future work. The finding counts do not establish proportional incident-risk reduction or measured post-fix attack delay. [McQueen et al. 2006 f1-f4](../sources/Cyber%20and%20infrastructure%20resilience/2026-11-06/SCADA%20Risk%20Reduction%20-%20Retested%20Vulnerability%20Counts%20and%20Modeled%20Attack%20Times.md)

### Nuclear risk forecasts, exposure and precursor limits

- Raju's retrospective core-damage inventory yields 5.2×10^-4 per reactor-year counting eight damaged cores or 3.9×10^-4 counting six incidents with Fukushima grouped; both depend on the selected historical reference class and damage threshold. [Estimating the frequency of nuclear accidents f2](../sources/AI%20security%20and%20control/2026-10-16/Estimating%20the%20frequency%20of%20nuclear%20accidents.md)

- WASH-1400 prospectively estimated a core melt once per 20,000 reactor-years in October 1975, equivalent to 5×10^-5 per reactor-year; this is a pre-TMI model estimate rather than an observed rate. [Reactor safety study. An assessment of accident risks in U. S. comm… f1](../sources/AI%20security%20and%20control/2026-10-16/Reactor%20Safety%20Study%20-%20WASH-1400%20executive%20summary.md)

- NRC defines the Annual Accident Sequence Precursor Index as summed model-derived conditional core-damage probabilities divided by reactor operating years; the numerator is modeled near-miss risk rather than observed core-damage counts. [Status Report on Accident Sequence Precursor Program and Related In… f1](../sources/AI%20security%20and%20control/2026-10-16/Status%20Report%20on%20Accident%20Sequence%20Precursor%20Program%20-%20SECY-99-289.md)

- The 2014 fire-PRA evaluation compares approximately 6×10^-3 per fleet-year from precursor analysis with 4×10^-3 from NFPA-805 amendment PRAs across roughly 100 US plants; these are summed fleet estimates rather than per-reactor observed accident rates. [Fire PRA Maturity and Realism: A Technical Evaluation and Questions f1](../sources/AI%20security%20and%20control/2026-10-16/Fire%20PRA%20Maturity%20and%20Realism%20-%20A%20Technical%20Evaluation%20and%20Questions.md)

- Wolfgang reproduces 1968 maximum-probability design requirements of 10^-9 per warhead lifetime normally and 10^-6 per abnormal exposure; these are normative requirements, not observed frequencies, and the paper's diagrams are notional. [Wolfgang 2012 f1–f2](../sources/AI%20security%20and%20control/2026-10-17/The%20Enhanced%20Nuclear%20Detonation%20Safety%20Theme%20-%20an%20Introduction.md)

### Shuttle hindsight and numerical assurance

- NASA's 2011 Shuttle risk-progression study reconstructs earlier configurations using later knowledge and STS-119 mission assumptions; its historical risk curve does not reproduce estimates available to decision makers before those flights. [Shuttle Risk Progression: Use of the Shuttle Probabilistic Risk Ass… f1](../sources/AI%20security%20and%20control/2026-10-16/Shuttle%20Risk%20Progression%20-%202011%20NASA%20reconstruction.md)

- Feynman's 1986 inquiry reports expressed Shuttle failure estimates ranging from roughly 1 in 100 among engineers to 1 in 100,000 among management; these are his post-accident reports of beliefs rather than independently dated preflight PRA documents. [Personal Observations on Reliability of Shuttle f1](../sources/AI%20security%20and%20control/2026-10-16/Personal%20Observations%20on%20Reliability%20of%20Shuttle%20-%20Feynman%20Appendix%20F.md)

- The Columbia board found foam-impact assessments lacked engineering substantiation and that the damaging object was 400 times larger than objects used to calibrate the Crater model; this identifies extrapolation beyond the model's tested domain. [Columbia Accident Investigation Board Report, Volume I f3](../sources/AI%20security%20and%20control/2026-10-16/Columbia%20Accident%20Investigation%20Board%20Report%20-%20Volume%20I.md)

- Benjamin and coauthors' 2015 analysis reconstructs approximately fivefold pre-Challenger and threefold pre-87th-flight gaps between counterfactual Shuttle risk models; neither side is an observed accident-count-to-exposure rate. [Developing probabilistic safety performance margins for unknown and… f2](../sources/AI%20security%20and%20control/2026-10-16/Developing%20probabilistic%20safety%20performance%20margins%20for%20unknown%20and%20underappreciated%20risks.md)

- NASA's 2019 account calls the final Shuttle PRA mean of 1 in 90 per mission consistent with two losses in 135 flights, but the final-configuration estimate and whole-program observed rate cover different configurations and time bases. [“Making Safety Happen” Through Probabilistic Risk Assessment at NASA f2](../sources/AI%20security%20and%20control/2026-10-16/Making%20Safety%20Happen%20Through%20Probabilistic%20Risk%20Assessment%20at%20NASA.md)

### Aviation forecasts and observed denominators

- NTSB records two 787 battery cell-venting incidents before 52,000 fleet flight-hours, implying more than 3.846×10^-5 events per flight-hour; this endpoint is venting rather than catastrophic aircraft loss. [Auxiliary Power Unit Battery Fire f2](../sources/AI%20security%20and%20control/2026-10-16/Auxiliary%20Power%20Unit%20Battery%20Fire%20-%20NTSB%20AIR-14-01.md)

- The source note's sums of NTSB Table 5 for 2005–2024 yield 17 fatal accidents in 362,535,610 Part 121 flight-hours, or 4.689×10^-8 per hour; the whole-service fatal-accident endpoint differs from component design targets. [US Civil Aviation Accident Statistics, 2005–2024: Table 5, US Air C… f1](../sources/AI%20security%20and%20control/2026-10-16/US%20Civil%20Aviation%20Accident%20Statistics%202005-2024%20-%20Part%20121%20Table%205.md)

### Fukushima hazard assessment and adoption

- TEPCO records a 2008 trial tsunami calculation reaching 15.7 m but subsequent decisions to seek further JSCE study rather than adopt that value as a protective design basis; its description of the height as unrealistic was the operator's characterization. [Fukushima Nuclear Accident Analysis Report f2](../sources/AI%20security%20and%20control/2026-10-16/Fukushima%20Nuclear%20Accident%20Analysis%20Report%20-%20TEPCO%202012.md)

- The 2006 Japanese probabilistic tsunami demonstration says its logic-tree weights were tentative and calls for more careful elicitation for a specified important facility; its numerical probabilities were not an adopted site operating forecast. [Development of a Probabilistic Tsunami Hazard Analysis in Japan f2](../sources/AI%20security%20and%20control/2026-10-16/Development%20of%20a%20Probabilistic%20Tsunami%20Hazard%20Analysis%20in%20Japan.md)

- IAEA reports TEPCO did not interpret a prototype 2006 tsunami exceedance calculation as the actual Daiichi frequency. The quoted probability range therefore cannot be treated as a validated pre-event site forecast or combined with later height observations. [The Fukushima Daiichi Accident - IAEA safety assessment f2](../sources/AI%20security%20and%20control/2026-10-16/The%20Fukushima%20Daiichi%20Accident%20-%20IAEA%20safety%20assessment.md).

## Views

### Expert-elicitation validation

- The 2014 seed-variable paper's abstract reports a significant performance-weighting advantage that may disappear above some seed count; no numerical threshold was read, and later authors report code corrections that were not independently reproduced. [The effect of the number of seed variables on the performance of Co… v1](../sources/AI%20security%20and%20control/2026-10-16/The%20effect%20of%20seed%20variables%20on%20the%20performance%20of%20Cookes%20classical%20model.md)

### Nuclear risk forecasts, exposure and precursor limits

- The 1978 Risk Assessment Review Group judged WASH-1400's uncertainty bands too narrow while declining to conclude whether its central core-melt probability was too high or too low; this was a technical review rather than an exposure-based re-estimation. [Risk Assessment Review Group report to the U. S. Nuclear Regulatory… f1](../sources/AI%20security%20and%20control/2026-10-16/Risk%20Assessment%20Review%20Group%20report%20-%20Lewis%20Committee%201978.md)

- Denning and Budnitz judge early nuclear risk estimates reasonably consistent with subsequent experience, while arguing that release consequences were overestimated and contamination-driven societal disruption underemphasized; some consequence comparisons are between model generations. [Impact of probabilistic risk assessment and severe accident researc… v1](../sources/AI%20security%20and%20control/2026-10-16/Impact%20of%20probabilistic%20risk%20assessment%20and%20severe%20accident%20research%20in%20reducing%20reactor%20risk.md)

## Contradictions

The records use different populations, legal statuses and endpoints. No additional direct contradiction is identified in this organizing pass.

## Key numbers

- **p = 0.48.** Leave-one-out performance-weighting comparison in a selected 14-dataset reanalysis. [Comment on Cooke's classical method f2](../sources/AI%20security%20and%20control/2026-10-16/Comment%20on%20Cooke's%20classical%20method.md)

- **1 in 20,000 reactor-years.** WASH-1400’s prospective core-melt estimate, rather than an observed rate. [Reactor safety study. An assessment of accident risks in U. S. comm… f1](../sources/AI%20security%20and%20control/2026-10-16/Reactor%20Safety%20Study%20-%20WASH-1400%20executive%20summary.md)

## Open questions

## Gaps

Pre-registered AI risk forecasts linked to sufficiently comparable realized exposure and outcomes remain missing. In-sample calibration, later risk reconstruction and disagreement over event thresholds do not by themselves validate a prospective model.

## Sources

- [“Making Safety Happen” Through Probabilistic Risk Assessment at NASA](../sources/AI%20security%20and%20control/2026-10-16/Making%20Safety%20Happen%20Through%20Probabilistic%20Risk%20Assessment%20at%20NASA.md) · tier 1 · paper · 2019
- [Adapting Probabilistic Risk Assessment for AI](../sources/AI%20security%20and%20control/2026-10-16/Adapting%20Probabilistic%20Risk%20Assessment%20for%20AI.md) · tier 1 · paper · 2025
- [Auxiliary Power Unit Battery Fire](../sources/AI%20security%20and%20control/2026-10-16/Auxiliary%20Power%20Unit%20Battery%20Fire%20-%20NTSB%20AIR-14-01.md) · tier 1 · report · 2014
- [Columbia Accident Investigation Board Report, Volume I](../sources/AI%20security%20and%20control/2026-10-16/Columbia%20Accident%20Investigation%20Board%20Report%20-%20Volume%20I.md) · tier 1 · report · 2003
- [Cross validation for the classical model of structured expert judgment](../sources/AI%20security%20and%20control/2026-10-16/Cross%20validation%20for%20the%20classical%20model%20of%20structured%20expert%20judgment.md) · tier 1 · paper · 2017
- [Estimating the frequency of nuclear accidents](../sources/AI%20security%20and%20control/2026-10-16/Estimating%20the%20frequency%20of%20nuclear%20accidents.md) · tier 1 · paper · 2014
- [Personal Observations on Reliability of Shuttle](../sources/AI%20security%20and%20control/2026-10-16/Personal%20Observations%20on%20Reliability%20of%20Shuttle%20-%20Feynman%20Appendix%20F.md) · tier 1 · report · 1986
- [Reactor safety study. An assessment of accident risks in U. S. commercial nuclear power plants. Executive summary: main report. \[PWR and BWR\]](../sources/AI%20security%20and%20control/2026-10-16/Reactor%20Safety%20Study%20-%20WASH-1400%20executive%20summary.md) · tier 1 · report · 1975
- [Risk Assessment Review Group report to the U. S. Nuclear Regulatory Commission. \[PWR; BWR\]](../sources/AI%20security%20and%20control/2026-10-16/Risk%20Assessment%20Review%20Group%20report%20-%20Lewis%20Committee%201978.md) · tier 1 · report · 1978
- [Shuttle Risk Progression: Use of the Shuttle Probabilistic Risk Assessment (PRA) to Show Reliability Growth](../sources/AI%20security%20and%20control/2026-10-16/Shuttle%20Risk%20Progression%20-%202011%20NASA%20reconstruction.md) · tier 1 · paper · 2011
- [Status Report on Accident Sequence Precursor Program and Related Initiatives](../sources/AI%20security%20and%20control/2026-10-16/Status%20Report%20on%20Accident%20Sequence%20Precursor%20Program%20-%20SECY-99-289.md) · tier 1 · report · 1999
- [The Fukushima Daiichi Accident](../sources/AI%20security%20and%20control/2026-10-16/The%20Fukushima%20Daiichi%20Accident%20-%20IAEA%20safety%20assessment.md) · tier 1 · report · 2015
- [The Enhanced Nuclear Detonation Safety Theme – an Introduction](../sources/AI%20security%20and%20control/2026-10-17/The%20Enhanced%20Nuclear%20Detonation%20Safety%20Theme%20-%20an%20Introduction.md) · tier 1 · paper · 2012
- [Comment on Cooke's classical method](../sources/AI%20security%20and%20control/2026-10-16/Comment%20on%20Cooke's%20classical%20method.md) · tier 2 · paper · 2008
- [Developing probabilistic safety performance margins for unknown and underappreciated risks](../sources/AI%20security%20and%20control/2026-10-16/Developing%20probabilistic%20safety%20performance%20margins%20for%20unknown%20and%20underappreciated%20risks.md) · tier 2 · paper · 2016
- [Development of a Probabilistic Tsunami Hazard Analysis in Japan](../sources/AI%20security%20and%20control/2026-10-16/Development%20of%20a%20Probabilistic%20Tsunami%20Hazard%20Analysis%20in%20Japan.md) · tier 2 · paper · 2006
- [Fire PRA Maturity and Realism: A Technical Evaluation and Questions](../sources/AI%20security%20and%20control/2026-10-16/Fire%20PRA%20Maturity%20and%20Realism%20-%20A%20Technical%20Evaluation%20and%20Questions.md) · tier 2 · paper · 2015
- [Fukushima Nuclear Accident Analysis Report](../sources/AI%20security%20and%20control/2026-10-16/Fukushima%20Nuclear%20Accident%20Analysis%20Report%20-%20TEPCO%202012.md) · tier 2 · report · 2012
- [Impact of probabilistic risk assessment and severe accident research in reducing reactor risk](../sources/AI%20security%20and%20control/2026-10-16/Impact%20of%20probabilistic%20risk%20assessment%20and%20severe%20accident%20research%20in%20reducing%20reactor%20risk.md) · tier 2 · paper · 2018
- [Quantitative AI risk assessment: a starting point](../sources/AI%20security%20and%20control/2026-10-16/Quantitative%20AI%20risk%20assessment%20-%20a%20starting%20point.md) · tier 2 · paper · 2026
- [TU Delft expert judgment data base](../sources/AI%20security%20and%20control/2026-10-16/TU%20Delft%20expert%20judgment%20data%20base.md) · tier 2 · paper · 2008
- [US Civil Aviation Accident Statistics, 2005–2024: Table 5, US Air Carriers Operating Under 14 CFR 121](../sources/AI%20security%20and%20control/2026-10-16/US%20Civil%20Aviation%20Accident%20Statistics%202005-2024%20-%20Part%20121%20Table%205.md) · tier 2 · dataset · undated
- [The effect of the number of seed variables on the performance of Cooke′s classical model](../sources/AI%20security%20and%20control/2026-10-16/The%20effect%20of%20seed%20variables%20on%20the%20performance%20of%20Cookes%20classical%20model.md) · tier 3 · paper · 2014
- [Quantitative Cyber Risk Reduction Estimation Methodology for a Small SCADA Control System](../sources/Cyber%20and%20infrastructure%20resilience/2026-11-06/SCADA%20Risk%20Reduction%20-%20Retested%20Vulnerability%20Counts%20and%20Modeled%20Attack%20Times.md) · tier 2 · paper · 2006
