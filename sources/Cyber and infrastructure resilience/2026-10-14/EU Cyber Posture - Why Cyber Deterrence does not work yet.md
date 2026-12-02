---
type: "source"
kind: "report"
title: "EU Cyber Posture: Why Cyber Deterrence does not work (yet)"
author: ["Bendiek, Annegret","Hemmelskamp, Jonas"]
issued: 2025
publisher: "Stiftung Wissenschaft und Politik"
report-number: "Research Division EU/Europe WP Nr. 07, August 2025"
link: "https://www.swp-berlin.org/publications/products/arbeitspapiere/Bendiek_Hemmelskamp_EU_Cyber_Posture_SWP_WP_25_07.pdf"
license: "CC BY 4.0"
tier: 1
bib: "page"
accessed: "2026-10-14"
retracted: false
areas: ["Cyber and infrastructure resilience"]
topics: ["Measuring cyber deterrence and national capacity"]
found-by: "codex-1"
written-by: "gpt-6"
status: "unreviewed"
standing: "noncanonical"
---

# EU Cyber Posture: Why Cyber Deterrence does not work (yet)

**Provenance.** SWP working paper found by searching for empirical national-capacity and deterrence tests. Read the complete 20-page August 2025 PDF; the filename's July-like suffix is not its issue date. Full text: EU Cyber Posture - Why Cyber Deterrence does not work yet - Full text.

**Who is behind it.** Bendiek is an SWP senior fellow and EuRepoC principal investigator; Hemmelskamp is EuRepoC's chief data scientist and a Heidelberg doctoral student (p. 19). The authors evaluate their own project's incident data and favor an integrated EU cyber posture. The cover explicitly says SWP working papers are not reviewed by the Institute. Funding is not specified here. DeepL Write helped revise sections (p. 19).

## Facts

- The resilience analysis uses each country's "2023 NCSI score" and incidents since 2022 (p. 16). As of August 2025; original analysis of the [NCSI](https://ncsi.ega.ee/methodology/) and [EuRepoC](https://eurepoc.eu/methodology/), whose methods were also read. It is a national cross-sectional comparison, distinct from the response-action country-year analysis. ^f1
- National capacity correlates with lower average realized incident intensity: "negative correlation (-0.33)" (p. 16; Figure 8, p. 17). As of August 2025; original result, described as statistically significant, without an exact p-value or sample count in the explanatory text. ^f2
- Capacity has a "slight positive correlation" with total recorded incidents (p. 16). As of August 2025; original result. The prose does not provide its coefficient, confidence interval, or significance; those have not been invented from the scatterplot. ^f3
- The dataset includes politically relevant operations through July 2025; the annex says critical-infrastructure inclusion cases "have been excluded from this analysis" (p. 20). As of August 2025; original sample description. This is not an unrestricted industrial-infrastructure incident cohort. ^f4

## Views

- Bendiek and Hemmelskamp conclude that "there currently is no sufficient evidence that this resilience is signaled to threat actors and has a deterrent effect" (p. 16). They propose detection/reporting capacity and internet dependence as explanations for the positive count association. Their language is confident about mitigation, but the design is preliminary and observational. ^v1
- They favor sustained resilience together with political, legal and operational responses (pp. 18–19). Their reason is that surviving repeated operations may give other instruments time to work; this is a policy inference, not measured attacker perception. ^v2

## Summary

This is a close test of the library's question, but it answers a narrower one. The paper distinguishes resilience that lowers operational harm from deterrence that changes an adversary's decision to start an operation. Its structural-capacity analysis compares the 2023 National Cyber Security Index with country incident counts and average intensity after 2022. Higher scores go with lower average intensity and slightly higher recorded counts. Thus it supplies an empirical association consistent with mitigation and does not find the expected national count pattern for deterrence.

The other part of the paper examines political reactions, legal responses, public attribution and state-linked initiated operations. These country-year series are detrended against a global year pattern. Weak negative correlations for some responses should not be imported into the NCSI result: response events and national capacity are different variables, and detrending is not adjustment for rival dyads, target attractiveness or surveillance.

The authors' strongest claim—that resilience effectively reduces severity—also exceeds what correlation alone establishes. The capacity score mixes preventive and responsive institutions, while intensity depends on achieved effects. Rich, politically exposed states can have stronger institutions, more valuable targets and more public reporting simultaneously. The study recognizes parts of this problem.

## Key numbers

- NCSI–mean intensity: r = −0.33, reported significant (p. 16; Figure 8).
- Response-series correlations: political −0.182; legal −0.152; state-nexus initiated operations −0.133; attribution 0.047 (pp. 12–13). These are separate analyses, not estimates of resilience's effect.
- Resilience score vintage 2023; incident window since 2022 (p. 16); global dataset through July 2025 (p. 20).

## Methods and limits

- National means/counts; no rivalry-intensity, rival-number, internet-exposure or attacker-specific controls are reported for the NCSI comparison.
- EuRepoC excludes foiled operations before infiltration; see [[EuRepoC Codebook 1.2]]. Counts are observed qualifying incidents, not all serious attempts.
- Intensity is based on realized theft, disruption, misuse and physical effects. Lower severity cannot distinguish discouraged attempts from reduced damage.
- A 2023 score is paired with incidents starting in 2022; temporal order is insufficient for causal identification.
- The annex says critical-infrastructure incidents are excluded, without clarifying how multiply eligible cases are treated. Its broad causal and statistical claims should be read as hypotheses.
