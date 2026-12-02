---
type: source
kind: report
title: "Towards a common reporting framework for AI incidents"
author: ["Perset, Karine", "Aranda, Luis", "Rispal, Bénédicte", "OECD"]
issued: 2025-02-28
publisher: "OECD Artificial Intelligence Papers"
link: "https://doi.org/10.1787/f326d4ac-en"
doi: "10.1787/f326d4ac-en"
report-number: "OECD Artificial Intelligence Papers No. 34; DSTI/DPC/GPAI(2024)5/FINAL"
accessed: 2026-10-15
license: "CC BY 4.0 (third-party material and OECD cover image excluded)"
tier: 1
areas: ["AI security and control"]
topics: ["AI incident reporting regimes and precedents"]
found-by: "claude-1"
written-by: "claude-opus-5-5"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# Towards a common reporting framework for AI incidents (OECD, February 2025)

**Provenance.** OECD Artificial Intelligence Papers No. 34, 27 pages, dated "February 2025" on the cover. `bib` gives 2025-02-28 and the open-access PDF at https://www.oecd.org/content/dam/oecd/en/publications/reports/2025/02/towards-a-common-reporting-framework-for-ai-incidents_8c488fdb/f326d4ac-en.pdf. A delegated reader located it and retrieved it with `fetch-source`. This lane read the whole extracted text in this session. `bib` lists only "OECD" as author; the byline names (p. 2) are used here. The extracted text lost the italics that mark the ten "recurrent" criteria, so which ten they are is not recorded. Full text: Towards a common reporting framework for AI incidents - OECD 2025 - Full text. Other versions: the same document on O.N.E. as DSTI/DPC/GPAI(2024)5/FINAL; the read-online edition at oecd-ilibrary.

**Who is behind it.** Written by OECD Secretariat staff (Perset, Aranda and Rispal, AI and Emerging Digital Technologies Division) for the OECD.AI Expert Group on AI Incidents. The group's co-chairs came from the European Commission, NIST, the US AI Safety Institute and the Jožef Stefan Institute (p. 4). Contributors include CSET (Murdick), verAItech (Frase), the Responsible AI Collaborative (McGregor), Microsoft, IBM and several governments. GPAI approved and declassified it on 13 December 2024 (p. 2). This is a consensus intergovernmental product. It aims at interoperability across jurisdictions, not investigation, and says so.

## Facts
- Size and status: "Through its 29 criteria, the framework aims to help policymakers understand AI incidents across diverse contexts" (Abstract, p. 7). Only "seven mandatory criteria" (p. 15) are required: title, description, how the AI system is related, submitter information, supporting material, severity and harm type (asterisked in Table 2.2, pp. 17–18). Edition of February 2025; original. ^f1
- Derivation: four resources ("the OECD Framework for the Classification of AI systems … the Responsible AI Collaborative AI Incidents Database (AIID…), the OECD Global Portal on Product Recalls … and the OECD AI Incidents Monitor (AIM)") supplied "88 criteria" (pp. 13–14). Ten "recurrent" criteria appear in at least three of the four; the other 19 are "complementary" (p. 15). The EU AI Act, aviation and medical-device formats are not among the sources compared. ^f2
- Fields bearing on agent reconstruction (all optional): "8. Name and version of the AI system(s)/product(s)"; "9. Organisation(s) that developed and/or deployed the AI system"; "24. Incident linked to interaction of multiple AI systems"; "25. Task(s) of AI system(s)" (options include "goal-driven organisation"); "26. Maximum autonomy level of AI system(s)" (from "No-action autonomy (human support)" to "high-action autonomy (human-out-of-the-loop)"); "27. If applicable, action(s) taken" ("Prevention; mitigation; ceasing; remediation"); "28. If applicable, steps to reproduce the incident" (Table 2.2, pp. 17–18; Table B.1, pp. 23–24). ^f3
- The only time field is "5. Date of first known occurrence" (Table 2.2, p. 17). It has no field for detection, stop or report date, and none for inputs or outputs, tools or permissions, scaffold, retained logs, who detected the incident, or how certain the reporter is of any value. This is this lane's reading of all 29 criteria and their sub-criteria. ^f4
- Evidence is a mandatory but unstructured field: "7. Supporting material(s) about the incident*", answer format "Open text, URLs and upload button" (Table B.1, p. 23). ^f5
- Causes are mostly out of scope. "Additional reporting guidelines may still be helpful … to incorporate information about causes, impacts, mitigations, or other elements that policymakers may wish to solicit from specific actors with privileged access" (p. 12). The report "does not provide specific guidelines … on how to take preventive or corrective actions" (pp. 11–12). ^f6
- The cause link uses a six-category taxonomy (Annex C, p. 25). Its categories: direct cause; contributing factor; failure to act; overreliance and intentional misuse; human error (developer, operator, user); failure to comply with legal frameworks. "Operator error" includes "incorrect system configuration, inadequate monitoring, or inappropriate application". The categories are "not mutually exclusive" (p. 25). ^f7
- Burden rationale: "Making only some criteria mandatory streamlines the reporting process. Meanwhile, optional criteria facilitate the inclusion of supplementary information where available" (p. 15). Other interfaces "may wish to make further adjustments – such as making additional criteria mandatory" (p. 15). ^f8
- Not yet tested: "By enabling open submissions, AIM will provide a real-world environment for testing and evaluating the common reporting framework" (p. 10). As of 2026-10-14, the AIM methodology page still described that submission process as "currently being developed" ([[OECD AI Incidents and Hazards Monitor - methodology and coverage#^f3]]). ^f9

## Views
- The OECD argues that alignment is urgent: "Pursuing reporting alignment is urgent, as a retroactive approach would prove costly and inefficient" (p. 9). It encourages national authorities "to test the common reporting framework in practice" so that evidence enables "deeper investigations of serious incidents" (p. 19). No confidence is stated, and no pilot results are reported. ^v1
- The OECD says the AIM should tag media-reported incidents "using the criteria defined within the framework", and aligning with the G7 Hiroshima code-of-conduct reporting would "encourage uptake and interoperability" (p. 19). ^v2

## Summary
The OECD framework is a short, interoperable intake format for AI incidents and hazards, open to anyone (regulators, NGOs, users, affected people, developers). The Secretariat pooled 88 criteria from four existing resources. It kept the ten that recurred in at least three of them and added 19 "complementary" ones. The result is 29 criteria in eight dimensions taken mostly from the OECD's 2022 AI-system classification framework. Seven are mandatory and mostly descriptive: title, description, AI link, submitter, supporting material, severity and harm type. Most answers are checkboxes or multi-selects, to aid comparison.

For reconstructing an AI agent incident it is thin. It records system name and version (one free-text field), developer or deployer (one merged field), task, a four-level autonomy scale, a multi-system checkbox, actions taken and steps to reproduce, all optional. It has one date ("first known occurrence"). It has no structured fields for the tools and permissions the system held, its scaffold, inputs and outputs, retained logs, detection and stop times, the detector, or uncertainty. The paper defers causes and mitigations to "additional reporting guidelines" for actors with privileged access. It was designed for comparison across jurisdictions, not investigation, and as of October 2026 the open submission route that would test it had not launched.

Compared with the EU GPAI template ([[AI Act - GPAI serious-incident reporting template publication]]), which asks for chain of events, evidence available, root cause and "failures or circumventions of systemic risk mitigations", the OECD framework is less forensic but open to anyone. Neither has a known/estimated/unknown convention, which [[Open Problems in Incident Governance - Reporting Templates Need Operational Validation]] proposes.

## Key numbers
- 88 candidate criteria from 4 sources; 29 kept (10 recurrent, 19 complementary); 7 mandatory; 8 dimensions (pp. 14–15; ^f1–f2).
- Dimension sizes: metadata 9, harm 4, people and planet 3, economic context 4, data 1, model 3, task and output 2, other 3 (Box 2.2, p. 16).
- Source taxonomies: CSETv1 has 70 criteria, GMF 18, the recalls portal 16 and AIM 27 (Annex A, pp. 21–22).

## Methods and limits
- Selection by recurrence across four existing schemas. It favours what earlier schemas, mostly built from news reports, recorded, not what investigators need. The paper reports no user testing, completion-burden or fill-rate measurement, and no inter-rater test of the severity or cause taxonomies.
- Answer formats for criteria 1–12 are hard to align with criteria in the extracted text of Table B.1. Those for 13–29 are clear.
