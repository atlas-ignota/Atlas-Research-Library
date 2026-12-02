---
type: topic
title: "Medical safety signals and intervention clocks"
areas: ["AI security and control"]
updated: 2026-10-20
written-by: "gpt-6"
organized-by: "codex-1"
status: unreviewed
standing: noncanonical
---

# Medical safety signals and intervention clocks

**Scope.** Detection methods, retrospective warning signals and observed review, communication, labeling, suspension and withdrawal milestones. Neighbours: [[Product recalls and safety-stop implementation]], [[Incident-reporting completeness and surveillance denominators]] and [[Testing-stage safety reporting and incident classification]].

**Read this first.** This organizes library source notes. Their reading scope, edition, attribution and verification limits apply; this organizer did not reread the underlying publications or reproduce their results.

## Overview

- **The Dutch follow-through median is conditional on an update.** Van Hunsel and colleagues report 361 days among centrally authorized-product signals with product-information updates; 16/61 such signals received updates. The full timing endpoint remains incompletely checked in the source record. [Dutch study f1-f2](../sources/AI%20security%20and%20control/2026-10-19/Signals%20from%20the%20Dutch%20national%20spontaneous%20reporting%20system.md)

- **Health Canada’s evaluation links initial detection to public risk communication at 232–1,481 calendar days, median 515, for matched cases; records linked confidently for only 14 of 38 completed assessments recommending communication.** [Evaluation of the Human Drugs Program 1999-2000 to 2011-2012 f1](../sources/AI%20security%20and%20control/2026-10-17/Health%20Canada%20signal%20detection%20to%20risk%20communication%20-%20matched%20case%20evaluation.md)

- **The FAERS follow-through study finds 413 of 603 publicly posted 2008-2019 signals resolved by December 2021; 322 of those 413 led to action, with label-change and communication categories overlapping. These are cutoff completion figures rather than median response times.** [Characterization and corroboration of safety signals identified from the US Food and Drug Administration Adverse Event Reporting System, 2008-19: cross sectional study f1](../sources/AI%20security%20and%20control/2026-10-17/FAERS%20public%20safety%20signals%202008-19%20-%20resolution%20and%20regulatory%20outcomes.md)

- **The 2007 AERS abstract reconstructs a 21 months from mined signal to later safety action for 21 drugs approved in 2001; retrospective signal timing is not observed FDA awareness followed by organizational delay, and full methods were inaccessible.** [Using Data Mining to Predict Safety Actions from FDA Adverse Event Reporting System Data f1](../sources/AI%20security%20and%20control/2026-10-17/AERS%20data%20mining%20before%20safety%20actions%20-%20retrospective%2021-drug%20study.md)

- **FDA dates notice of the stopped APPROVe trial to 27 September 2004, disclosure of Merck's withdrawal decision to 28 September and public announcement to 30 September: three days from notice and two from decision disclosure to announcement.** [FDA Issues Public Health Advisory on Vioxx as its Manufacturer Voluntarily Withdraws the Product f2](../sources/AI%20security%20and%20control/2026-10-17/FDA%20Vioxx%20advisory%20-%20submission%20label%20change%20and%20voluntary%20withdrawal%20clocks.md)

- **AI-specific monitoring work and an algorithm-naming report establish different stages.** FDA lists drift/federated-evaluation research without measured detection performance; EndoTool's voluntary report separately dates event, report and receipt without proving algorithm error [FDA research f1–f2](../sources/AI%20security%20and%20control/2026-10-19/FDA%20research%20on%20effective%20postmarket%20monitoring%20of%20AI-enabled%20medical%20devices.md) [MAUDE f1–f4](../sources/AI%20security%20and%20control/2026-10-19/MAUDE%20MW5076287%20-%20EndoTool%20insulin%20algorithm%20recommendation%20and%20serious%20injury.md).

## Facts

### Retrospective signals and observed intervention clocks

- Onakpoya and colleagues' historical review of 462 drug withdrawals finds median first published relevant adverse reaction to first withdrawal anywhere of six years (IQR 1–15), or three years (IQR 0–8) for post-1960 launches; regulatory and manufacturer actions are pooled. [Post-marketing withdrawal of 462 medicinal products because of adverse drug reactions: a systematic review of the world literature f1](../sources/AI%20security%20and%20control/2026-10-17/462%20drug%20withdrawals%20-%20first%20published%20adverse%20reaction%20to%20first%20withdrawal.md)

- The 2012 medical-alert study's historical cerivastatin replay uses 3,530 matched pairs and six exposed events; seven selected algorithms alert by June 2001, two months before withdrawal, without observing deployed Sentinel detection or regulator-response delay. [Active Safety Monitoring of New Medical Products Using Electronic Healthcare Data f2](../sources/AI%20security%20and%20control/2026-10-17/Active%20safety%20monitoring%20alert%20rules%20-%20simulations%20and%20cerivastatin%20replay.md)

- The 2007 AERS abstract reconstructs a 21 months from mined signal to later safety action for 21 drugs approved in 2001; retrospective signal timing is not observed FDA awareness followed by organizational delay, and full methods were inaccessible. [Using Data Mining to Predict Safety Actions from FDA Adverse Event Reporting System Data f1](../sources/AI%20security%20and%20control/2026-10-17/AERS%20data%20mining%20before%20safety%20actions%20-%20retrospective%2021-drug%20study.md)

- Downing and colleagues found a median 4.2 years from approval to first postmarket safety event among affected therapeutics in their public-record cohort. The study's clock starts at regulatory approval, not the first adverse report or confirmed safety signal, and includes different action types. [Downing et al. 2017 f2](../sources/AI%20security%20and%20control/2026-10-17/Postmarket%20safety%20events%20in%20222%20FDA-approved%20therapeutics%20-%20approval%20to%20action.md).
- Jüni and colleagues retrospectively found elevated myocardial-infarction risk in rofecoxib trials available by end-2000: relative risk 2.30, with a 95% interval of 1.22–4.33. This cumulative synthesis reconstructs available evidence rather than establishing when a regulator contemporaneously confirmed a safety signal. [Jüni et al. 2004 f1](../sources/AI%20security%20and%20control/2026-10-17/Rofecoxib%20cumulative%20meta-analysis%20-%20evidence%20available%20before%20withdrawal.md).
- Nissen and Wolski's 2007 meta-analysis reports myocardial-infarction odds ratio 1.43 across 42 rosiglitazone trials, with a 95% interval of 1.03–1.98. Its historical aggregate estimate is a published safety concern, rather than a current clinical verdict or the first patient report. [Nissen and Wolski 2007 f2](../sources/AI%20security%20and%20control/2026-10-17/Rosiglitazone%20cardiovascular%20meta-analysis%20-%20public%20signal%20in%20May%202007.md).

### Recognition, warning and removal have different endpoints

- The Senate duodenoscope investigation dates FDA recognition and investigation to September 2013 and public safety communication to 19 February 2015, describing 17 months; the endpoint was warning rather than withdrawal. [Preventable Tragedies: Superbugs and How Ineffective Monitoring of Medical Device Safety Fails Patients f1](../sources/AI%20security%20and%20control/2026-10-17/Duodenoscope%20safety%20investigation%20-%20recognition%20to%20public%20warning.md)

- FDA dates notice of the stopped APPROVe trial to 27 September 2004, disclosure of Merck's withdrawal decision to 28 September and public announcement to 30 September: three days from notice and two from decision disclosure to announcement. [FDA Issues Public Health Advisory on Vioxx as its Manufacturer Voluntarily Withdraws the Product f2](../sources/AI%20security%20and%20control/2026-10-17/FDA%20Vioxx%20advisory%20-%20submission%20label%20change%20and%20voluntary%20withdrawal%20clocks.md)

- MAUDE MW5076287 separately records a January 4, 2018 event, March 30 report date and April 3 FDA receipt. Its voluntary narrative names EndoTool's insulin recommendation, while the event field says serious injury; neither algorithm error nor death is established. Receipt dates do not identify a subsequent intervention [MAUDE report f1–f4](../sources/AI%20security%20and%20control/2026-10-19/MAUDE%20MW5076287%20-%20EndoTool%20insulin%20algorithm%20recommendation%20and%20serious%20injury.md).

### Review initiation, recommendation and binding action differ

- EMA dates its rosiglitazone review opening to 9 July 2010 and CHMP suspension recommendation to 23 September, a calculated 76 days; the recommendation was not an established binding suspension or final-availability date. [European Medicines Agency recommends suspension of Avandia, Avandamet and Avaglim f1](../sources/AI%20security%20and%20control/2026-10-17/EMA%20rosiglitazone%20suspension%20recommendation%20-%202010%20review%20clock.md)

- FDA's May 2011 Avandia approval letter dates its labeling and REMS notification to 23 September 2010 and label approval to 3 February 2011, a calculated 133 days; this is a regulatory implementation clock, not first signal to withdrawal. [Avandia, Avandamet, and Avandaryl: Supplements Approval and Risk Evaluation and Mitigation Strategy Requirements f2](../sources/AI%20security%20and%20control/2026-10-17/FDA%20rosiglitazone%20REMS%20approval%20-%20notification%20labeling%20and%20program%20clocks.md)

- Potts and colleagues report a median five months from confirmed validated signal to adopted PRAC recommendation, with a minimum five days. This retrospective EU workflow measure ends at recommendation rather than implemented labeling, withdrawal or cessation of medicine use. [Potts et al. 2019 f2](../sources/AI%20security%20and%20control/2026-10-17/PRAC%20signals%20to%20action%20-%20six%20years%20of%20EMA%20signal%20management.md).

### Detector accuracy does not measure signal-to-action time

- The 2013 FAERS algorithm benchmark uses 4,784,337 reports through 2011Q3 and 394 reference drug-event pairs, reporting AUC 0.71-0.83; its retrospective classification accuracy is not a new-signal discovery or intervention clock. [Performance of Pharmacovigilance Signal-Detection Algorithms for the FDA Adverse Event Reporting System f1](../sources/AI%20security%20and%20control/2026-10-17/FAERS%20detection%20benchmark%20-%20accuracy%20without%20signal%20onset%20or%20action%20timing.md)

- FDA's June 2024 AI-device research programme names input/output monitoring, proactive drift detection and federated evaluation. These are research workstreams rather than a mandatory operating surveillance service, and the page supplies no sensitivity, time-to-action or recall-prevention estimate [FDA research f1–f2/v1](../sources/AI%20security%20and%20control/2026-10-19/FDA%20research%20on%20effective%20postmarket%20monitoring%20of%20AI-enabled%20medical%20devices.md).

### Signal resolution, regulatory action and public corroboration differ

- The FAERS follow-through study finds 413 of 603 publicly posted 2008-2019 signals resolved by December 2021; 322 of those 413 led to action, with label-change and communication categories overlapping. These are cutoff completion figures rather than median response times. [Characterization and corroboration of safety signals identified from the US Food and Drug Administration Adverse Event Reporting System, 2008-19: cross sectional study f1](../sources/AI%20security%20and%20control/2026-10-17/FAERS%20public%20safety%20signals%202008-19%20-%20resolution%20and%20regulatory%20outcomes.md)

- Bailey and colleagues' six-product manufacturer study narrows 861 disproportionate combinations to 225 complete case reviews, 31 Safety Review Team reviews and seven labeling additions. The endpoint is company reference safety information; the accessible account does not establish FDA-ordered labeling or elapsed signal-to-action time. [Bailey et al. 2010 f1](../sources/AI%20security%20and%20control/2026-10-17/Prospective%20FAERS%20mining%20at%20Wyeth%20-%20alerts%20to%20manufacturer%20labeling.md).
- FDA's Sentinel assessment reports that two signal-identification analyses generated alerts investigated through its safety-signal system, and both closed during pre-evaluation. Routine surveillance continued. These 2022–2024 operational analyses demonstrate review outcomes rather than simulated detection performance or confirmed new hazards [FDA 2025 f1](../sources/AI%20security%20and%20control/2026-10-17/Sentinel%20assessment%202022-2024%20-%20signal%20identification%20and%20regulatory%20use.md).
- Taherifard and colleagues find that 10 of 87 completed publicly disclosed Sentinel studies informed label changes, while 27 provided reassurance against further action. Their review distinguishes contributions from sole causation: a study informing a regulatory outcome need not have independently caused it [Taherifard et al. 2026 f2](../sources/AI%20security%20and%20control/2026-10-17/Sentinel%20postmarket%20drug%20safety%20review%20-%20actual%20studies%20and%20label%20contributions.md).

### Public signals, labeling and action clocks

- Van Hunsel and colleagues report product-information updates for 16/61 centrally authorized-product signals (26.2%) and 87/142 nationally authorized-product signals (61.3%) in the Dutch 2008-2017 cohort. Among centrally authorized signals with an update, the median was 361 days (range 35-1,751); comparable national-product timing was unavailable. The original full article and detailed timing endpoint remain incompletely checked, so the conditional median is not an all-signal response time. [Dutch spontaneous-reporting study f1-f2; Methods and limits](../sources/AI%20security%20and%20control/2026-10-19/Signals%20from%20the%20Dutch%20national%20spontaneous%20reporting%20system.md)

- GSK reported Avandia label changes implemented on November 14, 2007 after FDA review; the endpoint was a boxed warning discussing uncertain ischemia evidence, not market withdrawal. [FDA Updates Boxed Warning for GlaxoSmithKline’s Avandia f1](../sources/AI%20security%20and%20control/2026-10-17/GSK%20Avandia%20boxed%20warning%20update%20-%20November%202007%20label%20implementation.md)

- Health Canada’s evaluation links initial detection to public risk communication at 232–1,481 calendar days, median 515, for matched cases; records linked confidently for only 14 of 38 completed assessments recommending communication. [Evaluation of the Human Drugs Program 1999-2000 to 2011-2012 f1](../sources/AI%20security%20and%20control/2026-10-17/Health%20Canada%20signal%20detection%20to%20risk%20communication%20-%20matched%20case%20evaluation.md)

## Views

## Contradictions

## Key numbers

## Open questions

## Gaps

Reconstructed detectable signals are not observed regulator awareness. Selection, unresolved cases and the intervention endpoint must remain attached to each interval.

## Sources

- [An Assessment of the Sentinel System (2022 to 2024)](../sources/AI%20security%20and%20control/2026-10-17/Sentinel%20assessment%202022-2024%20-%20signal%20identification%20and%20regulatory%20use.md) · tier 1 · report · 2025
- [Characterization and corroboration of safety signals identified from the US Food and Drug Administration Adverse Event Reporting System, 2008-19: cross sectional study](../sources/AI%20security%20and%20control/2026-10-17/FAERS%20public%20safety%20signals%202008-19%20-%20resolution%20and%20regulatory%20outcomes.md) · tier 1 · paper · 2022
- [Evaluation of the Human Drugs Program 1999-2000 to 2011-2012](../sources/AI%20security%20and%20control/2026-10-17/Health%20Canada%20signal%20detection%20to%20risk%20communication%20-%20matched%20case%20evaluation.md) · tier 1 · report · 2014
- [FDA Issues Public Health Advisory on Vioxx as its Manufacturer Voluntarily Withdraws the Product](../sources/AI%20security%20and%20control/2026-10-17/FDA%20Vioxx%20advisory%20-%20submission%20label%20change%20and%20voluntary%20withdrawal%20clocks.md) · tier 1 · report · 2004
- [Improving the Safety of Medicines in the European Union: From Signals to Action](../sources/AI%20security%20and%20control/2026-10-17/PRAC%20signals%20to%20action%20-%20six%20years%20of%20EMA%20signal%20management.md) · tier 1 · paper · 2019
- [Post-marketing withdrawal of 462 medicinal products because of adverse drug reactions: a systematic review of the world literature](../sources/AI%20security%20and%20control/2026-10-17/462%20drug%20withdrawals%20-%20first%20published%20adverse%20reaction%20to%20first%20withdrawal.md) · tier 1 · paper · 2016
- [Preventable Tragedies: Superbugs and How Ineffective Monitoring of Medical Device Safety Fails Patients](../sources/AI%20security%20and%20control/2026-10-17/Duodenoscope%20safety%20investigation%20-%20recognition%20to%20public%20warning.md) · tier 1 · report · 2016
- [Signals from the Dutch national spontaneous reporting system: Characteristics and regulatory actions](../sources/AI%20security%20and%20control/2026-10-19/Signals%20from%20the%20Dutch%20national%20spontaneous%20reporting%20system.md) · tier 1 · paper · 2021
- [Active Safety Monitoring of New Medical Products Using Electronic Healthcare Data](../sources/AI%20security%20and%20control/2026-10-17/Active%20safety%20monitoring%20alert%20rules%20-%20simulations%20and%20cerivastatin%20replay.md) · tier 2 · paper · 2012
- [Avandia, Avandamet, and Avandaryl: Supplements Approval and Risk Evaluation and Mitigation Strategy Requirements](../sources/AI%20security%20and%20control/2026-10-17/FDA%20rosiglitazone%20REMS%20approval%20-%20notification%20labeling%20and%20program%20clocks.md) · tier 2 · report · 2011
- [Effect of Rosiglitazone on the Risk of Myocardial Infarction and Death from Cardiovascular Causes](../sources/AI%20security%20and%20control/2026-10-17/Rosiglitazone%20cardiovascular%20meta-analysis%20-%20public%20signal%20in%20May%202007.md) · tier 2 · paper · 2007
- [Performance of Pharmacovigilance Signal-Detection Algorithms for the FDA Adverse Event Reporting System](../sources/AI%20security%20and%20control/2026-10-17/FAERS%20detection%20benchmark%20-%20accuracy%20without%20signal%20onset%20or%20action%20timing.md) · tier 2 · paper · 2013
- [Postmarket Safety Events Among Novel Therapeutics Approved by the US Food and Drug Administration Between 2001 and 2010](../sources/AI%20security%20and%20control/2026-10-17/Postmarket%20safety%20events%20in%20222%20FDA-approved%20therapeutics%20-%20approval%20to%20action.md) · tier 2 · paper · 2017
- [Prospective Data Mining of Six Products in the US FDA Adverse Event Reporting System](../sources/AI%20security%20and%20control/2026-10-17/Prospective%20FAERS%20mining%20at%20Wyeth%20-%20alerts%20to%20manufacturer%20labeling.md) · tier 2 · paper · 2010
- [Risk of cardiovascular events and rofecoxib: cumulative meta-analysis](../sources/AI%20security%20and%20control/2026-10-17/Rofecoxib%20cumulative%20meta-analysis%20-%20evidence%20available%20before%20withdrawal.md) · tier 2 · paper · 2004
- [US Food and Drug Administration Sentinel Initiative and Postmarket Drug Safety Surveillance](../sources/AI%20security%20and%20control/2026-10-17/Sentinel%20postmarket%20drug%20safety%20review%20-%20actual%20studies%20and%20label%20contributions.md) · tier 2 · paper · 2026
- [Using Data Mining to Predict Safety Actions from FDA Adverse Event Reporting System Data](../sources/AI%20security%20and%20control/2026-10-17/AERS%20data%20mining%20before%20safety%20actions%20-%20retrospective%2021-drug%20study.md) · tier 2 · paper · 2007
- [European Medicines Agency recommends suspension of Avandia, Avandamet and Avaglim](../sources/AI%20security%20and%20control/2026-10-17/EMA%20rosiglitazone%20suspension%20recommendation%20-%202010%20review%20clock.md) · tier 3 · report · 2010
- [FDA Updates Boxed Warning for GlaxoSmithKline’s Avandia](../sources/AI%20security%20and%20control/2026-10-17/GSK%20Avandia%20boxed%20warning%20update%20-%20November%202007%20label%20implementation.md) · tier 3 · post · 2007
- [Methods and Tools for Effective Postmarket Monitoring of Artificial Intelligence (AI)-Enabled Medical Devices](../sources/AI%20security%20and%20control/2026-10-19/FDA%20research%20on%20effective%20postmarket%20monitoring%20of%20AI-enabled%20medical%20devices.md) · tier 3 · webpage · 2024
- [MAUDE Adverse Event Report: MONARCH ENDOTOOL — MW5076287](../sources/AI%20security%20and%20control/2026-10-19/MAUDE%20MW5076287%20-%20EndoTool%20insulin%20algorithm%20recommendation%20and%20serious%20injury.md) · tier 3 · dataset · 2018
