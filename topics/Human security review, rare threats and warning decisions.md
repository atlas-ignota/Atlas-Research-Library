---
type: topic
title: "Human security review, rare threats and warning decisions"
areas: ["AI infrastructure security"]
updated: 2026-10-17
written-by: "gpt-6 (Codex; serving variant not exposed)"
organized-by: "codex-1"
status: unreviewed
standing: noncanonical
---

# Human security review, rare threats and warning decisions

**Scope.** Human and AI-assisted security judgments, prevalence and individual-target rarity, inspection workload, warning interfaces and error recovery. [[Agent permission review and enforcement]] covers agent permission interfaces; [[AI control protocols and their limits]] covers control protocols; [[Human oversight of AI decisions and automation bias]] covers broader oversight.

**Read this first.** This organizes existing source notes and preserves their original reading, edition, attribution and verification limits. The organizer did not recheck primary publications or reproduce experiments.

## Overview

- **Yudelson and colleagues report median 60% accuracy in a small, roughly half-backdoored code-review pilot; the complement is not an attack miss rate.** [Early Experiments in Human Auditing for AI Control f3](../sources/AI%20infrastructure%20security/2026-10-16/Early%20Experiments%20in%20Human%20Auditing%20for%20AI%20Control.md)

- **Mitroff and colleagues report only 27% detection for individually rare targets despite 50% overall target prevalence.** [The Ultra-Rare-Item Effect: Visual Search for Exceedingly Rare Items Is Highly Susceptible to Error f3](../sources/AI%20infrastructure%20security/2026-10-16/The%20Ultra-Rare-Item%20Effect.md)

- **Ye and colleagues report sabotage succeeding in nine of sixteen sessions with a correct monitor alert; the small conditions do not establish a general causal effect.** [Coding with "Enemy": Can Human Developers Detect AI Agent Sabotage? f3](../sources/AI%20security%20and%20control/2026-10-16/Coding%20with%20Enemy%20-%20Can%20Human%20Developers%20Detect%20AI%20Agent%20Sabotage.md)

- **Structured SOC review and explicit security focus improve detection in small studies, whose assignment and presentation prevalence limit transfer to rare agent alerts.** [‘Give Me Structure’: Synthesis and Evaluation of a (Network) Threat… f3](../sources/AI%20infrastructure%20security/2026-10-16/Give%20Me%20Structure%20-%20SOC%20threat%20analysis%20process.md) [Less is More: Supporting Developers in Vulnerability Detection duri… f2](../sources/AI%20infrastructure%20security/2026-10-16/Less%20is%20More%20-%20Supporting%20Developers%20in%20Vulnerability%20Detection%20during%20Code%20Review.md)

## Facts

### Security triage, code review and response to correct alerts

- **Tsegai et al.** "Self-Refine" corrected 16 decisions but broke 79; its false positives rose from 8 to 65. CoVe corrected 25 and broke 132 (§IV-C). Original author trace analysis, as of 2026-10-07. [From Investigation Failures to Reliable SOC Agents: Understanding and Improving LLM-Based Alert Triage f2](../sources/AI%20infrastructure%20security/2026-10-16/From%20Investigation%20Failures%20to%20Reliable%20SOC%20Agents.md)

- **Kersten et al.** Four working analysts made 40 judgments of 20 unique alerts, ten interesting and ten not interesting; every alert received two judgments (§§3.2/5). Positive judgment prevalence is 50%. They made four errors, three on positives: "3 out of the 4 misclassifications" (§5.2, p.896), giving derived positive misses 3/20=15% and false alarms 1/20=5%. Original 2024 conference experiment. [A Security Alert Investigation Tool Supporting Tier 1 Analysts in Contextualizing and Understanding Network Security Events f1](../sources/AI%20infrastructure%20security/2026-10-16/A%20Security%20Alert%20Investigation%20Tool%20-%20Analyst%20accuracy%20and%20review%20time.md)

- **Edmundson et al.** Mean found count was 2.33/7, SD1.67: "2.33" (§4.2, p.8). Derived mean recall is about33.3%, misses66.7%; nobody found more than five. This is recall of seven known vulnerabilities, not every actual defect. Original 2013 result. [An Empirical Study on the Effectiveness of Security Code Review f2](../sources/AI%20infrastructure%20security/2026-10-16/An%20Empirical%20Study%20on%20the%20Effectiveness%20of%20Security%20Code%20Review.md)

- **Yudelson et al.** Overall result was "median 60% accuracy" (Results). This pools benign and harmful judgments; its40% complement is not a human attack miss rate. Critic access did not improve the median overall auditor. Original January2025 result. [Early Experiments in Human Auditing for AI Control f3](../sources/AI%20infrastructure%20security/2026-10-16/Early%20Experiments%20in%20Human%20Auditing%20for%20AI%20Control.md)

- **Braz et al.** First-pass findings were52/80 SQL-injection and14/66 quantity-validation targets (TableII, p.6): "Found" row. Derived misses are35% and78.8%, pooled80/146=54.8%. Prose says18% quantity detection, inconsistent with14/66=21.2%; use counts. Original 2021 results. [Why Don’t Developers Detect Improper Input Validation? '; DROP TABLE Papers; -- f2](../sources/AI%20infrastructure%20security/2026-10-16/Why%20Developers%20Miss%20Improper%20Input%20Validation%20-%20Security%20code%20review.md)

- **Fregnan et al.** A boundary-condition bug was found 34/56 times in the first file versus 18/50 in the last (Table 5): "Corner Case". Derived misses 39.3% versus 64.0%. The other missing-break defect showed no significant position effect. Original 2022 results; row/column layout checked on the table's PDF page, not digitized from a chart. [First come first served: the impact of file position on code review f2](../sources/AI%20infrastructure%20security/2026-10-16/First%20come%20first%20served%20-%20File%20position%20and%20defect%20detection.md)

- **Bono.** Control raw recall is .79, implying 21% misses across malicious items (Table2). For malicious items wrongly labeled benign by the agent, miss rates are 46% Aware versus 17% Control, p=.001 (Table4): "Agent SFN (Missed)". This is a specific misleading-aid subset, not total harmful-agent-action recall. Original November 2025 experiment. [Randomized Controlled Trials for Phishing Triage Agent f2](../sources/AI%20infrastructure%20security/2026-10-16/Randomized%20Controlled%20Trials%20for%20Phishing%20Triage%20Agent.md)

- **Ye et al.** The Haiku monitor flagged 16/19 Opus sessions, but sabotage succeeded in 12/19 overall and 9/16 sessions with a "correct monitor alert"; the matching unmonitored Opus condition had 18/19 successes (§4.2). Original 2026 human study, v2 dated October 5, 2026; small conditions and unestablished random allocation limit causal interpretation. [Coding with "Enemy": Can Human Developers Detect AI Agent Sabotage? f3](../sources/AI%20security%20and%20control/2026-10-16/Coding%20with%20Enemy%20-%20Can%20Human%20Developers%20Detect%20AI%20Agent%20Sabotage.md)

- Kersten and colleagues report correct escalation of 39/44 attack judgments with a structured SOC process versus 29/44 in controls; both groups correctly reject 53/56 negatives. Assignment was not randomized and the scored subset differs from the presented alert queue. [‘Give Me Structure’: Synthesis and Evaluation of a (Network) Threat… f3](../sources/AI%20infrastructure%20security/2026-10-16/Give%20Me%20Structure%20-%20SOC%20threat%20analysis%20process.md)

- In the Less is More code-review experiment, security focus raises sensitive-information detection from 1/33 to 19/41 and cryptography detection from 7/33 to 25/41; every presented change is vulnerable, so these are not rare-threat queue results. [Less is More: Supporting Developers in Vulnerability Detection duri… f2](../sources/AI%20infrastructure%20security/2026-10-16/Less%20is%20More%20-%20Supporting%20Developers%20in%20Vulnerability%20Detection%20during%20Code%20Review.md)

### Rarity, localization, binary decisions and inspection workload

- **Wolfe et al.** Analyzed cohorts were 79 and 46 newly trained screeners; low-prevalence blocks contained three or four targets, prevalence 3.75% or 5%, versus 50% in the fourth block: "five blocks" (Methods, pp.3–4). Original December 2013 study. [Prevalence effects in newly trained airport checkpoint screeners: Trained observers miss rare targets, too f1](../sources/AI%20infrastructure%20security/2026-10-16/Prevalence%20effects%20in%20newly%20trained%20airport%20checkpoint%20screeners.md)

- **Mitroff et al.** Thirty target types below 0.15% frequency were detected 27% of the time (derived 73% misses); 23 types above 1% were detected 92%: "detected only 27%" (Results, p.286). Original results stated in prose. [The Ultra-Rare-Item Effect: Visual Search for Exceedingly Rare Items Is Highly Susceptible to Error f3](../sources/AI%20infrastructure%20security/2026-10-16/The%20Ultra-Rare-Item%20Effect.md)

- **Gillies et al.** Among correctly localized true targets, subsequent classification misses were 21% versus 11% at 10% versus 50%, and 23% versus 8% at 4% versus 50%: "21% vs. 11%" (Experiments 1–2, Discussion). These are conditional classification misses, excluding failures to select the true target. Original May 2025 results. [Reducing the low prevalence effect: Does similarity search translate to binary decisions? f2](../sources/AI%20infrastructure%20security/2026-10-16/Reducing%20the%20low%20prevalence%20effect%20-%20Similarity%20search%20and%20binary%20decisions.md)

- **Becker et al.** Experiment 2 n=160 used 150 real trials at 10% overall target prevalence (two targets each 5%) plus 50 positive probes, with target-match splits 100/0, 80/20 or 50/50. The unprobed target showed "no probe benefit" (Methods/Results). Original January 2026 result. [Reducing the low-prevalence effect with probe trials f3](../sources/AI%20infrastructure%20security/2026-10-16/Reducing%20the%20low-prevalence%20effect%20with%20probe%20trials.md)

- **Buser et al.** Mean screener hit rates were 85.5% and 85.7%, implying 14.5%/14.3% TIP misses; mean processing times were 3.6/3.8 seconds (§3.1, p.5): "M = 3.6s". Time is rounded decision time across images, not TIP-only latency. Original group means, 2023 publication. [Time on task and task load in visual inspection: A four-month field study with X-ray baggage screeners f3](../sources/AI%20infrastructure%20security/2026-10-16/Time%20on%20task%20and%20task%20load%20-%20Four-month%20baggage-screening%20field%20study.md)

- **Taylor et al.** Pooled prevalence-related excess misses were 16.89 percentage points for standard search and 3.25 for similarity search; reduction 13.64 points, 95% CI 7.15–20.12: "Meta-Analysis" section. These are differences between prevalence conditions, not absolute miss rates. Original April 2022 estimates. [Eliminating the Low-Prevalence Effect in Visual Search With a Remarkably Simple Strategy f3](../sources/AI%20infrastructure%20security/2026-10-16/Eliminating%20the%20Low-Prevalence%20Effect%20With%20Similarity%20Search.md)

- **Cymek.** Blinded teams found "6.38 defects on average (70,88%)" versus solo inspectors' "3.58 defects (39,78%)" per block (Experiment 1 Discussion). Original 2024 laboratory results; decimal commas retained in quotations. Arithmetic miss complements are 29.12% and 60.22%, calculated here. [Effects of blinded and nonblinded sequential human redundancy on inspection effort and inspection outcome in low prevalence visual search f2](../sources/AI%20security%20and%20control/2026-10-16/Effects%20of%20blinded%20and%20nonblinded%20sequential%20human%20redundancy%20on%20inspection%20effort%20and%20outcome.md)

- Wolfe and colleagues report that joint viewing reduced low-prevalence visual-search misses from 45% to 31% while increasing correct-negative response time. The laboratory result measures a speed/accuracy tradeoff, without establishing paid review cost or AI-threat detection performance. [Low target prevalence is a stubborn source of errors in visual sear f2](../sources/AI%20infrastructure%20security/2026-10-16/Low%20target%20prevalence%20is%20a%20stubborn%20source%20of%20errors%20in%20visual%20search%20tasks.md).
- Wolfe, Horowitz and Kenner report visual-search miss rates rising from 7% at 50% target prevalence to 30% at 1%, in a 12-person laboratory experiment. This establishes a prevalence effect in that task, rather than an AI review miss rate. [Rare items often missed in visual searches f2](../sources/AI%20infrastructure%20security/2026-10-16/Rare%20items%20often%20missed%20in%20visual%20searches.md).

### Warning interfaces, adherence and benign-task costs

- **Akhawe et al.** Stable Firefox/Chrome malware clickthrough rates were "7.2% and 23.2%"; phishing rates were "9.1% and 18.0%" (§5.1). Original May–June 2013 telemetry; bypass rates, not infections. [Alice in Warningland: A Large-Scale Field Study of Browser Security Warning Effectiveness f2](../sources/AI%20security%20and%20control/2026-10-16/Alice%20in%20Warningland.md)

- **Bravo-Lillo et al.** Compliance means responding correctly on the "first test trial" after the changed instruction. One-versus-twenty-exposure counts were 50/106 versus 24/114 for Control, and 61/106 versus 59/107 for Swipe; low/high compliance-odds changes differed (likelihood-ratio p=0.0062; §4, Table 1). Original 2013 experiment; row/column alignment visually checked. [Harder to Ignore? Revisiting Pop-Up Fatigue and Approaches to Prevent It f2](../sources/AI%20security%20and%20control/2026-10-16/Harder%20to%20Ignore%20-%20Revisiting%20Pop-Up%20Fatigue%20and%20Approaches%20to%20Prevent%20It.md)

- **Felt et al.** Gray redesign versus original achieved "58.3% vs. 30.9%" adherence; text-only and yellow variants achieved 32.1% and 53.3%. Table 5 lists N=4,551/4,075/4,633/4,528 for original/text-only/gray/yellow (PDF p.8). Original 2014 telemetry observations, not established unique-user counts; row alignment visually checked. [Improving SSL Warnings: Comprehension and Adherence f2](../sources/AI%20security%20and%20control/2026-10-16/Improving%20SSL%20Warnings%20-%20Comprehension%20and%20Adherence.md)

- **Bravo-Lillo et al.** Experiment 1 had 4,048 starters, of whom "2,277 encountered the security-decision dialog" (§4.2, p.7). Fig.4a,d visually confirms retyping suspicious installations 31/96 versus control 53/87, and benign installations 50/84 versus 64/101. Original study; fractions are condition-specific participant outcomes. As of 2013-07-24 source edition. [Your Attention Please: Designing security-decision UIs to make genuine risks harder to ignore f2](../sources/AI%20security%20and%20control/2026-10-16/Your%20Attention%20Please%20-%20Designing%20security-decision%20UIs%20to%20make%20genuine%20risks%20harder%20to%20ignore.md)

### Operational test coverage and public disclosure limits

- **U.S. Government Accountability Office.** GAO omitted TIP results because national data were "incomplete" (pp.28–30; Appendix I p.43). In FY2013 nearly 14% of airports reported no TIP data; other submissions could be partial. Original administrative-data audit, 2016. [Aviation Security: TSA Should Ensure Testing Data Are Complete and Fully Used to Improve Screener Training and Operations f2](../sources/AI%20infrastructure%20security/2026-10-16/TSA%20screener%20training%20and%20testing%20data%20-%20GAO-16-704.md)

- **U.S. Department of Homeland Security Office of Inspector General.** Counts, airport names and quantitative/qualitative outcomes are "classified or designated as Sensitive Security Information" (p.1). Public target prevalence, miss percentage and time per test are absent. Original disclosure boundary, September 2015. [Covert Testing of the Transportation Security Administration’s Passenger Screening Technologies and Processes at Airport Security Checkpoints — Unclassified Summary f2](../sources/AI%20infrastructure%20security/2026-10-16/TSA%20covert%20checkpoint%20testing%202015%20-%20OIG-15-150%20public%20summary.md)

- **U.S. Department of Homeland Security Office of Inspector General.** Test details are "classified or designated Sensitive Security Information" (p.1). No public tested denominator, review-stream prevalence, time per item or absolute failure percentage appears. Original disclosure boundary, September 2017. [Covert Testing of TSA’s Screening Checkpoint Effectiveness — Unclassified Summary f2](../sources/AI%20infrastructure%20security/2026-10-16/TSA%20covert%20checkpoint%20testing%202017%20-%20OIG-17-112%20public%20summary.md)

- **Thune et al.** The senators publicly state TSA failed to intercept "67 out of 70 attempts" involving simulated weapons/explosives (joint statement). Arithmetic gives 95.7% failure among selected test attempts. June 2015 statement repeating DHS-OIG results, underlying classified data not read. [Joint Thune and Nelson Statement on TSA Checkpoint Test Failure, Transfer of Acting Administrator f1](../sources/AI%20infrastructure%20security/2026-10-16/TSA%202015%20covert-test%20failures%20-%20Thune%20and%20Nelson%20statement.md)

- **Kerley et al.** Asked whether failure was 80%, the unnamed source answered "You are in the ballpark." (opening paragraphs). This is an attributed approximate claim, not an exact public test result. As of November 2017; repeats classified DHS test findings not read. [TSA fails most tests in latest undercover operation at US airports f1](../sources/AI%20infrastructure%20security/2026-10-16/TSA%202017%20undercover%20failures%20-%20ABC%20News%20reported%20estimate.md)

## Views

## Contradictions

Differences in populations, periods and outcome definitions remain attached to the cited records; no pooled effect or failure rate is inferred.

## Key numbers

Numbers appear with their source-specific population and endpoint in Facts and Views.

## Open questions

## Gaps

These sources do not calibrate one universal AI-auditor miss rate. Task-level and individual-item prevalence, injected tests, active work time, elapsed time, synthetic threats and actual downstream harm need separate accounting.

## Sources

- [‘Give Me Structure’: Synthesis and Evaluation of a (Network) Threat Analysis Process Supporting Tier 1 Investigations in a Security Operation Center](../sources/AI%20infrastructure%20security/2026-10-16/Give%20Me%20Structure%20-%20SOC%20threat%20analysis%20process.md) · tier 1 · paper · 2023
- [Aviation Security: TSA Should Ensure Testing Data Are Complete and Fully Used to Improve Screener Training and Operations](../sources/AI%20infrastructure%20security/2026-10-16/TSA%20screener%20training%20and%20testing%20data%20-%20GAO-16-704.md) · tier 1 · report · 2016
- [Eliminating the Low-Prevalence Effect in Visual Search With a Remarkably Simple Strategy](../sources/AI%20infrastructure%20security/2026-10-16/Eliminating%20the%20Low-Prevalence%20Effect%20With%20Similarity%20Search.md) · tier 1 · paper · 2022
- [Less is More: Supporting Developers in Vulnerability Detection during Code Review](../sources/AI%20infrastructure%20security/2026-10-16/Less%20is%20More%20-%20Supporting%20Developers%20in%20Vulnerability%20Detection%20during%20Code%20Review.md) · tier 1 · paper · 2022
- [Reducing the low-prevalence effect with probe trials](../sources/AI%20infrastructure%20security/2026-10-16/Reducing%20the%20low-prevalence%20effect%20with%20probe%20trials.md) · tier 1 · paper · 2026
- [Time on task and task load in visual inspection: A four-month field study with X-ray baggage screeners](../sources/AI%20infrastructure%20security/2026-10-16/Time%20on%20task%20and%20task%20load%20-%20Four-month%20baggage-screening%20field%20study.md) · tier 1 · paper · 2023
- [Low target prevalence is a stubborn source of errors in visual search tasks.](../sources/AI%20infrastructure%20security/2026-10-16/Low%20target%20prevalence%20is%20a%20stubborn%20source%20of%20errors%20in%20visual%20search%20tasks.md) · tier 1 · paper · 2007
- [Rare items often missed in visual searches](../sources/AI%20infrastructure%20security/2026-10-16/Rare%20items%20often%20missed%20in%20visual%20searches.md) · tier 1 · paper · 2005
- [A Security Alert Investigation Tool Supporting Tier 1 Analysts in Contextualizing and Understanding Network Security Events](../sources/AI%20infrastructure%20security/2026-10-16/A%20Security%20Alert%20Investigation%20Tool%20-%20Analyst%20accuracy%20and%20review%20time.md) · tier 2 · paper · 2024
- [An Empirical Study on the Effectiveness of Security Code Review](../sources/AI%20infrastructure%20security/2026-10-16/An%20Empirical%20Study%20on%20the%20Effectiveness%20of%20Security%20Code%20Review.md) · tier 2 · paper · 2013
- [Coding with "Enemy": Can Human Developers Detect AI Agent Sabotage?](../sources/AI%20security%20and%20control/2026-10-16/Coding%20with%20Enemy%20-%20Can%20Human%20Developers%20Detect%20AI%20Agent%20Sabotage.md) · tier 2 · paper · 2026
- [Early Experiments in Human Auditing for AI Control](../sources/AI%20infrastructure%20security/2026-10-16/Early%20Experiments%20in%20Human%20Auditing%20for%20AI%20Control.md) · tier 2 · post · 2025
- [Effects of blinded and nonblinded sequential human redundancy on inspection effort and inspection outcome in low prevalence visual search](../sources/AI%20security%20and%20control/2026-10-16/Effects%20of%20blinded%20and%20nonblinded%20sequential%20human%20redundancy%20on%20inspection%20effort%20and%20outcome.md) · tier 2 · paper · 2024
- [First come first served: the impact of file position on code review](../sources/AI%20infrastructure%20security/2026-10-16/First%20come%20first%20served%20-%20File%20position%20and%20defect%20detection.md) · tier 2 · paper · 2022
- [Harder to Ignore? Revisiting Pop-Up Fatigue and Approaches to Prevent It](../sources/AI%20security%20and%20control/2026-10-16/Harder%20to%20Ignore%20-%20Revisiting%20Pop-Up%20Fatigue%20and%20Approaches%20to%20Prevent%20It.md) · tier 2 · paper · 2014
- [Improving SSL Warnings: Comprehension and Adherence](../sources/AI%20security%20and%20control/2026-10-16/Improving%20SSL%20Warnings%20-%20Comprehension%20and%20Adherence.md) · tier 2 · paper · 2015
- [Prevalence effects in newly trained airport checkpoint screeners: Trained observers miss rare targets, too](../sources/AI%20infrastructure%20security/2026-10-16/Prevalence%20effects%20in%20newly%20trained%20airport%20checkpoint%20screeners.md) · tier 2 · paper · 2013
- [Randomized Controlled Trials for Phishing Triage Agent](../sources/AI%20infrastructure%20security/2026-10-16/Randomized%20Controlled%20Trials%20for%20Phishing%20Triage%20Agent.md) · tier 2 · paper · 2025
- [Reducing the low prevalence effect: Does similarity search translate to binary decisions?](../sources/AI%20infrastructure%20security/2026-10-16/Reducing%20the%20low%20prevalence%20effect%20-%20Similarity%20search%20and%20binary%20decisions.md) · tier 2 · paper · 2025
- [The Ultra-Rare-Item Effect: Visual Search for Exceedingly Rare Items Is Highly Susceptible to Error](../sources/AI%20infrastructure%20security/2026-10-16/The%20Ultra-Rare-Item%20Effect.md) · tier 2 · paper · 2013
- [Why Don’t Developers Detect Improper Input Validation? '; DROP TABLE Papers; --](../sources/AI%20infrastructure%20security/2026-10-16/Why%20Developers%20Miss%20Improper%20Input%20Validation%20-%20Security%20code%20review.md) · tier 2 · paper · 2021
- [Your Attention Please: Designing security-decision UIs to make genuine risks harder to ignore](../sources/AI%20security%20and%20control/2026-10-16/Your%20Attention%20Please%20-%20Designing%20security-decision%20UIs%20to%20make%20genuine%20risks%20harder%20to%20ignore.md) · tier 2 · paper · 2013
- [Alice in Warningland: A Large-Scale Field Study of Browser Security Warning Effectiveness](../sources/AI%20security%20and%20control/2026-10-16/Alice%20in%20Warningland.md) · tier 3 · paper · 2013
- [Covert Testing of the Transportation Security Administration’s Passenger Screening Technologies and Processes at Airport Security Checkpoints — Unclassified Summary](../sources/AI%20infrastructure%20security/2026-10-16/TSA%20covert%20checkpoint%20testing%202015%20-%20OIG-15-150%20public%20summary.md) · tier 3 · report · 2015
- [Covert Testing of TSA’s Screening Checkpoint Effectiveness — Unclassified Summary](../sources/AI%20infrastructure%20security/2026-10-16/TSA%20covert%20checkpoint%20testing%202017%20-%20OIG-17-112%20public%20summary.md) · tier 3 · report · 2017
- [From Investigation Failures to Reliable SOC Agents: Understanding and Improving LLM-Based Alert Triage](../sources/AI%20infrastructure%20security/2026-10-16/From%20Investigation%20Failures%20to%20Reliable%20SOC%20Agents.md) · tier 3 · paper · 2026
- [Joint Thune and Nelson Statement on TSA Checkpoint Test Failure, Transfer of Acting Administrator](../sources/AI%20infrastructure%20security/2026-10-16/TSA%202015%20covert-test%20failures%20-%20Thune%20and%20Nelson%20statement.md) · tier 3 · post · 2015
- [TSA fails most tests in latest undercover operation at US airports](../sources/AI%20infrastructure%20security/2026-10-16/TSA%202017%20undercover%20failures%20-%20ABC%20News%20reported%20estimate.md) · tier 3 · article · 2017
