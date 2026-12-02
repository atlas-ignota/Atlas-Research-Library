---
type: "source"
kind: "report"
title: "Capabilities and conflict in the cyber domain: an empirical study"
author: ["Craig, Anthony John Stuart"]
issued: 2020
publisher: "Cardiff University"
link: "https://orca.cardiff.ac.uk/id/eprint/136860/"
tier: 2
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

# Capabilities and conflict in the cyber domain: an empirical study

**Provenance.** Cardiff Politics and International Relations PhD thesis found through a targeted search for defensive-capacity and rivalry tests. Read the cover, repository record, Chapter 8, and Chapter 10's model design/results, especially Tables 36, 37 and 56. Other chapters were not read comprehensively. The cover says January 2020; the repository records acceptance in November 2020. No DOI was shown.

**Who is behind it.** Craig's PhD was funded by Cardiff's School of Law and Politics; Andrea Calderaro supervised it and Brandon Valeriano is acknowledged as a mentor (acknowledgments). It uses the Valeriano–Maness data and advocates alternatives to military deterrence. A doctoral examination is not journal peer review. No external funding is specified in the sections read.

**Full-text restriction.** ORCA's [Full Text Policy, §2](https://orca.cardiff.ac.uk/policies.html) states: "Where full items are harvested permanently permission must be sought from Cardiff University." No library reproduction was made. The public thesis PDF is readable; the restricted supplemental publication form was not accessed.

## Facts

- Chapter 8 operationalizes defense through "national CSIRT", a national cybersecurity strategy and "secure Internet servers per million" (printed p. 143). As of 2020; original capacity data combined with [DCID](https://www.ryanmaness.com/cyber-conflict-dataset) rival-state incidents, not measured restoration performance. ^f1
- Table 36 predicts an incident in "the subsequent year" with country-clustered errors and internet-penetration adjustment (pp. 150–151). Model 1 reports CSIRT β = 1.862, strategy β = 1.337, both p < .001; model 2 reports CSIRT 1.683, strategy 1.635 and log secure servers −.056 (insignificant). As of 2020; original analysis. ^f2
- Chapter 10 adds "MIDs by A", attacker regime/major-power status and peace-year polynomials to directed rival-dyad models (pp. 185–188, Table 56). In the controlled model, defender military-unit possession is insignificant (β = .103, SE .378); defender latent capacity remains positive (β = .018, SE .007, p < .01). As of 2020; original analysis using prior conventional disputes and DCID. ^f3
- Observed-operation success comparisons are nonsignificant for secure servers (p = .592), CSIRT (.214) and strategy (.128): "Defensive cyber capabilities and incident success" (Table 37, pp. 152–153). As of 2020; original comparison, conditional on included incidents. ^f4

## Views

- Craig concludes that the defensive proxies fail to reduce recorded rival operations, but acknowledges a "reverse causal relationship" and valuable-asset exposure as explanations (pp. 152–154). His causal phrasing is stronger than the observational evidence; he explicitly regards threat-driven capacity investment as plausible. ^v1

## Summary

The thesis provides the strongest direct DCID lead found in this pass. Chapter 8 asks whether national defensive initiatives reduce operation occurrence or success. Country response-team and strategy indicators are associated with more recorded incidents in the next year. Encrypted-server density has no statistically clear protective association after internet penetration is included. A separate comparison of observed operations finds lower success proportions in more capable countries, but none is statistically significant.

The rivalry qualification requires care. Chapter 8's outcome comes from rival-state incidents, so the sample already concerns rivalry. It does not, however, adjust for how many adversaries a target has or how intense each rivalry is. Chapter 10 uses directed dyads and prior militarized disputes, but its defender measures are military cyber-unit possession and an index of programming/computer-science resources. Neither is the response-team, strategy or recovery measure required for the original resilience question. That model also supplies no protective defender association.

This is evidence against assuming that institutional readiness automatically produces fewer disclosed operations. It does not establish that effective resilience increases attacks, or that resilience cannot deter. The measures are coarse, causal sequencing is incomplete, and the event source misses covert and unsuccessful activity.

## Key numbers

| Model/location | Estimate or sample |
| --- | --- |
| Table 36 model 1, p. 151 | N = 1,490; CSIRT β = 1.862, SE 0.474; strategy β = 1.337, SE 0.399; both p < .001 |
| Table 36 model 2, p. 151 | N = 568; CSIRT β = 1.683, SE 0.659; strategy β = 1.635, SE 0.484; log secure servers β = −0.056, SE 0.287, insignificant |
| Table 37, pp. 152–153 | Success-comparison p-values: secure servers .592; CSIRT .214; strategy .128 |
| Table 56 controlled model, pp. 187–188 | N = 2,398; defender CNO unit β = .103, SE .378, insignificant; defender latent capacity β = .018, SE .007, p < .01 |

These are logit coefficients, not percentage changes in attack probability.

## Methods and limits

- The nominal incident window is 2000–2016; the Chapter 8 lead outcome drops 2016 predictor observations because 2017 events are absent (p. 150 n. 33). Secure-server data begins in 2010.
- Table 36 controls internet penetration, with country-clustered errors; Table 56 additionally models conventional rivalry and temporal dependence with dyad-clustered errors. Do not transfer the latter controls to the defensive model.
- Institutional existence and encrypted-server density do not measure recovery time, exercise performance or an adversary's belief about them.
- Observed incidence and success are selected on public DCID inclusion; unsuccessful undisclosed attempts lack a denominator.
- No fresh regression was run in this pass. Printed p. 151 is PDF page 160; printed pp. 187–188 are PDF pages 196–197.
