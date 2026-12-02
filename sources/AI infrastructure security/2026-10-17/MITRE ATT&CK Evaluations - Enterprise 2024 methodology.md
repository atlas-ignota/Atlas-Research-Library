---
type: source
kind: webpage
title: "Enterprise 2024"
author: ["MITRE"]
issued: 2024-12-11
publisher: "MITRE ATT&CK Evaluations"
link: "https://evals.mitre.org/enterprise/er6"
accessed: 2026-10-17
tier: 2
areas: ["AI infrastructure security"]
topics: ["Cybersecurity control effectiveness and insurance evidence"]
found-by: "codex-1"
written-by: "gpt-6"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# Enterprise 2024

**Provenance.** Official evaluation overview and definitions, not a vendor results interpretation. The public HTML is a JavaScript shell. Read the official [overview API](https://evals.mitre.org/api/templates/?adversary=er6&domain=enterprise&template_type=OVERVIEW), its linked DetectionResultsER6 component in the site's [JavaScript bundle](https://d2xukolcsd1us5.cloudfront.net/static/js/AdversaryOverview.js), and MITRE's dated [2024 release](https://www.mitre.org/news-insights/news-release/mitre-posts-latest-findings-attack-evaluations-cybersecurity-solutions). Publication date and display title are also recorded in the official adversaries API. Read the [2025 release](https://www.mitre.org/news-insights/news-release/mitre-attck-evaluations-advance-cloud-security-and-counter-espionage) to bound historical comparability.

**Who is behind it.** MITRE runs the evaluation and describes it as independent. The exercise is collaborative purple teaming: participating vendors provide product configurations and detection evidence, which MITRE evaluates. These are evaluator-produced records, while vendor winner/100% claims are separate interpretations. MITRE's institutional description of objectivity is its own characterization. This is not a trial of a victim SOC responding without notice.

## Facts

- DetectionResultsER6 defines five categories: Technique, Tactic, General, None and Not Applicable. Positive categories require the solution to have "autonomously identified" malicious/suspicious events; differences concern tactical/technical context. Telemetry is not among these 2024 categories, unlike older rounds. Section: Definitions, Detections; original round-specific rules as accessed October 2026. ^f1
- "None" can mean successful substep execution with vendor evidence failing documented criteria or no supplied red-team evidence. N/A includes incomplete execution or an unsupported platform (Definitions). Neither should be silently read as an observed production analyst deciding a benign event occurred. Original scoring definitions. ^f2
- "Blocked" requires unsuccessful procedure execution and confirming product evidence; successful execution is Not blocked (Definitions, Protections). This is product prevention of that procedure, not demonstrated campaign eradication or incident closure. Original definitions. ^f3
- "Noise" separately records false-positive reports on benign activity or correct nonreporting; setup steps "do not receive a detection assignment" (Definitions, Noise; Emulation Notes). Thus the scored substeps exclude some scenario-continuity actions and the denominator is not every action an attacker performed. Original methodology. ^f4
- Alert volume is the "raw number of alerts" during the evaluation, with initial and post-configuration-change executions recorded separately (Highlighted Metrics, Volume). It is not a production incident rate or a human investigation count. Original methodology. ^f5
- The 2024 round covers CL0P/LockBit ransomware behaviors on Windows/Linux and DPRK-inspired macOS activity plus protection micro-emulations (Overview; official release). The public scope's protection line reverses plausible technique/tactic counts; it is not used here as a validated quantity. Original scope. ^f6
- MITRE's 2025 round adds a first cloud emulation, Scattered Spider and Mustang Panda scenarios, reconnaissance coverage and changed weighting toward actionable alerts/protection (2025 release, December 10). Therefore the historical critique in [[Decoding MITRE ATT&CK Enterprise Evaluation - Shen 2024]] does not establish that its old missing-noise criticism still applies unchanged to 2024–2025. Original program update. ^f7

## Views

- MITRE says the program helps organizations assess fit and identify gaps; it explicitly supplies no vendor ranking (2024 and 2025 releases). This is a claim about intended use, not evidence that one product catches an adaptive adversary in a specific production environment. ^v1

## Summary

Enterprise 2024 supplies an operationally useful separation between malicious detections, benign-noise handling, prevention and raw alert volume. Positive detection categories represent product identification plus contextual detail; they do not certify that an on-call analyst noticed the output, understood a campaign, or contained an attacker. The distinction is central when comparing these tests with CISA's live-organization exercises.

The 2024 method also changes the terms used in earlier rounds. Historical telemetry visibility should not be merged with its positive analytic detections. Some setup actions are excluded from scoring, and initial configuration results must be kept apart from post-change executions. Alert volume and noise tests help address the burden of indiscriminate alerting but do not reproduce a production organization's traffic, staffing or escalation rules.

MITRE's next release adds cloud and reconnaissance scope and revises the emphasis on protection and high-context alerts. Product versions, participating vendors, emulated procedures and scoring conditions can change together. These observations make cross-year headline percentages hard to interpret without the round-specific rules. No product-by-product detection percentage is copied into this note.

## Key numbers

- Five detection categories in the 2024 definitions; no Telemetry category.
- 2024 release December 11; next-round release December 10, 2025 (official releases).

## Methods and limits

A collaborative evaluation of product behavior against selected emulations. This note reads scope and scoring definitions, not all vendor result evidence. No numerical ranking, production SOC triage recall, human response-time distribution or universal all-access containment rate is established. Published per-substep evidence must be consulted for a specific product, configuration and execution. The dynamic public site can revise documentation; these details are a dated October 2026 reading of the 2024 round.
