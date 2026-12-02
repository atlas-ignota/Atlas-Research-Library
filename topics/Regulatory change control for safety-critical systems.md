---
type: topic
title: "Regulatory change control for safety-critical systems"
areas: ["AI security and control"]
updated: 2026-11-06
written-by: "gpt-6"
organized-by: "codex-1"
status: unreviewed
standing: noncanonical
---

# Regulatory change control for safety-critical systems

**Scope.** How FAA, FDA and NRC systems distinguish changes within an existing authorization from changes requiring new review; records, delegated approval, inspections and observed classification failures. [[Third-party evaluation and audit of frontier AI]] covers model evaluations; [[Engineering assurance cases for AI safety]] covers assurance arguments; [[Continuing regulatory obligations after ownership changes]] covers transfers rather than technical modifications.

**Read this first.** This topic organizes the cited source notes and their reported limits; it does not add a fresh audit of the underlying records. Preserve the edition, jurisdiction, sample and observed endpoint attached to each finding.

## Overview

- **A lighter approval route still has a defined authorization boundary.** FAA permits minor changes under an accepted method before underlying data submission. [Federal Aviation Administration undated f2](../sources/AI%20security%20and%20control/2026-10-16/14%20CFR%20Part%2021%20Subpart%20D%20-%20Major%20and%20minor%20type-design%20changes.md)

- **FDA’s preauthorized update exception is conditional.** The change must be described in an authorized PCCP and implemented according to its protocol. [Food and Drug Administration 2025 f2](../sources/AI%20security%20and%20control/2026-10-16/FDA%20AI%20predetermined%20change%20control%20plans%20-%202024%20final%20and%202025%20revision.md)

- **Retrospective oversight can challenge a manufacturer’s screen.** FDA disputed Nihon Kohden’s no-submission decision for alarm silencing. [Food and Drug Administration 2026 f2](../sources/AI%20security%20and%20control/2026-10-16/Nihon%20Kohden%202026%20warning%20-%20Alarm%20software%20change%20wrongly%20screened%20out.md) Its O.N. Diagnostics warning similarly challenges a desktop-to-web migration and distinguishes implemented CAPA from demonstrated effectiveness. [FDA 2026 f1-f2](../sources/Cyber%20and%20infrastructure%20resilience/2026-11-05/FDA%20Device%20Software%20-%20Change%20Review%20and%20Corrective%20Effectiveness.md).

- **Required reports and regulator review can diverge.** NRC OIG documented plans to cease headquarters report reviews while the reporting obligation continued. [Nuclear Regulatory Commission 2016 f2](../sources/AI%20security%20and%20control/2026-10-16/NRC%20OIG%202016%20-%20Audit%20of%20oversight%20of%2050.59%20changes.md)

- **Applying major/minor screens to foundation models remains a proposal.** GovAI authors recommend differentiated oversight, without testing an implemented regime. [Williams 2025 v1](../sources/AI%20security%20and%20control/2026-10-16/On%20Regulating%20Downstream%20AI%20Developers%20-%20Change-screen%20proposals.md)

- **FDA's draft lifecycle recommendations distinguish general monitoring duties from submission of a monitoring plan.** The January 2025 text remained marked draft at the source-note check; a proposed plan does not itself create a new statutory duty [FDA lifecycle draft f1–f5](../sources/AI%20security%20and%20control/2026-10-19/FDA%20AI%20device%20lifecycle%20draft%20-%20postmarket%20performance%20monitoring%20January%202025.md).

## Facts

### FAA classification, delegated approval and surveillance

- FAA Order 8110.4C requires minor changes to enter descriptive records and major changes to supply descriptive and substantiating data before approval; an accepted lighter process does not establish direct FAA review of every change. [Federal Aviation Administration 2005 f3](../sources/AI%20security%20and%20control/2026-10-16/FAA%20Order%208110.4C%20-%20Type-design%20change%20approval%20guidance.md)

- FAA Order 8100.15C requires quarterly retrospective reports of ODA-approved type-design changes lacking advance programme notification; that reporting population is narrower than every minor modification a manufacturer might make. [Federal Aviation Administration 2025 f1](../sources/AI%20security%20and%20control/2026-10-16/FAA%20Order%208100.15C%20-%20Change%20notification%20and%20oversight%20sampling.md)

- FAA regulations allow minor changes under an FAA-acceptable approval method before underlying data submission; this is a defined approval route rather than a general exemption from airworthiness compliance. [Federal Aviation Administration undated f2](../sources/AI%20security%20and%20control/2026-10-16/14%20CFR%20Part%2021%20Subpart%20D%20-%20Major%20and%20minor%20type-design%20changes.md)

- DOT OIG reviewed 123 FAA audit findings at five ODAs during FY2013–2014, roughly half minor paperwork issues. These are audit outputs rather than wrong minor-change classifications; manufacturer-level sampling does not provide a random sample of change decisions. [Department of Transportation 2015 f1](../sources/AI%20security%20and%20control/2026-10-16/DOT%20OIG%202015%20ODA%20oversight%20-%20123%20findings%20without%20a%20change-decision%20denominator.md)

- FAA’s Lycoming review rejected three of nine later minor-classified crankshaft ECOs. Three additional early changes remained uncertain, and retrospective ECO-to-report intervals are not measured discovery delays; this failure-following investigation does not estimate routine surveillance sensitivity. [Rumizen 2004 f2](../sources/AI%20security%20and%20control/2026-10-16/Lycoming%202004%20special%20review%20-%20Three%20wrongly%20minor%20changes%20among%20nine%20ECOs.md)

### FDA authorization envelopes and inspection

- FDA’s PCCP guidance allows an update without a new marketing submission only when the authorized plan describes the modification and its protocol is followed; the guidance specifies bounded, verifiable modifications. [Food and Drug Administration 2025 f2](../sources/AI%20security%20and%20control/2026-10-16/FDA%20AI%20predetermined%20change%20control%20plans%20-%202024%20final%20and%202025%20revision.md)

- FDA’s software-change guidance requires concurrent changes to be assessed separately and together, and cumulative changes to be compared with the most recently cleared device, preserving a reference beyond the last unreviewed revision. [Food and Drug Administration 2017 f1](../sources/AI%20security%20and%20control/2026-10-16/FDA%20software%20changes%20-%20When%20a%20new%20510k%20is%20required%202017.md)

- The HeartFocus clearance permits retraining without changing model architecture or training procedure; this is a manufacturer-described envelope within an actually cleared PCCP, not evidence that subsequent updates achieved clinical outcomes. [Food and Drug Administration 2025 f2](../sources/AI%20security%20and%20control/2026-10-16/HeartFocus%20K242807%20-%20Authorized%20model%20retraining%20and%20change%20control%20plan.md)

- FDA’s February 2026 inspection programme directs inspectors to examine how changes affect marketing authorization and gather supporting evidence; significant changes lacking required submissions can lead to an Official Action Indicated classification. [Food and Drug Administration 2026 f2](../sources/AI%20security%20and%20control/2026-10-16/FDA%20CP%207382.850%20-%20Inspection%20of%20device%20changes%20under%20QMSR%202026.md)

- FDA’s Nihon Kohden warning letter disputes a documented no-submission decision for alarm-silencing software, saying the change-control question should have triggered a new 510(k); the letter assesses potential harm rather than reporting patient injuries. [Food and Drug Administration 2026 f2](../sources/AI%20security%20and%20control/2026-10-16/Nihon%20Kohden%202026%20warning%20-%20Alarm%20software%20change%20wrongly%20screened%20out.md)

- FDA categorizes the RefleXion X1 recall as software change control and lists 12 units in commerce; that cause category does not establish an omitted 510(k) or an unlawful no-submission decision. [Food and Drug Administration 2026 f1](../sources/AI%20security%20and%20control/2026-10-16/RefleXion%20X1%202026%20recall%20-%20Software%20change-control%20cause%20category.md)

- Rosen and Mandl found no postmarket studies or recalls in their early PCCP review and could not establish that possible updates for two devices used their plans; public-document absence does not establish absence of confidential validation. [Rosen 2025 f3](../sources/AI%20security%20and%20control/2026-10-16/FDA%20PCCP%20early%20experience%20-%20Rosen%20and%20Mandl%202025.md)

- FDA’s regulation exempts changes consistent with a cleared PCCP from a new submission, alongside separate significant-safety-effect and intended-use triggers; the exception depends on the authorized envelope rather than absence of observed injury. [Food and Drug Administration undated f2](../sources/AI%20security%20and%20control/2026-10-16/21%20CFR%20807.81%20-%20Device%20modification%20and%20PCCP%20submission%20triggers.md)

- FDA’s 2023 iRhythm warning disputes an algorithm change made in September 2019 and concludes a new 510(k) is required. The inspection occurred in 2022; public dates establish change-to-inspection intervals, without a sampled-decision denominator or exact first-discovery date. [Food and Drug Administration 2023 f2](../sources/AI%20security%20and%20control/2026-10-16/iRhythm%202023%20warning%20-%20Algorithm%20change%20disputed%20after%20the%202022%20inspection.md)

- FDA’s 2025 ICU Medical warning says an April 2023 assessment documented software changes only to file despite new or significantly modified risks. The software addressed a Class I recall; safety remediation did not remove the agency’s fresh-clearance requirement. [Food and Drug Administration 2025 f2](../sources/AI%20security%20and%20control/2026-10-16/ICU%20Medical%202025%20warning%20-%20Recall%20software%20corrections%20documented%20only%20to%20file.md)

- Gonzalez and Mullen report finding more than eighty warning letters apparently challenging absent clearance for device changes. Their legal-practice article provides no exact verified total, corpus period or inspected-change denominator, so the tally cannot establish a decision-error or detection rate. [Gonzalez 2025 f1](../sources/AI%20security%20and%20control/2026-10-16/FDA%20Law%20Blog%202025%20-%20More%20than%20eighty%20warnings%20about%20device%20changes.md)

- FDA’s K240177 database record dates receipt to January 23, 2024 and decision to October 30, 2024 for Zio AT. These independently recorded review milestones do not establish closure of iRhythm’s warning letter or completion of every remediation. [Food and Drug Administration 2024 f1](../sources/AI%20security%20and%20control/2026-10-16/FDA%20K240177%20-%20Zio%20AT%20clearance%20in%20October%202024.md)

- iRhythm’s October 21, 2024 release announced clearance of earlier Zio AT modifications made via letter to file. The company identified this as one of two submissions in remediation; the read passage supplies no clearance number or complete warning-letter close-out. [iRhythm Technologies 2024 f1](../sources/AI%20security%20and%20control/2026-10-16/iRhythm%20October%202024%20-%20Clearance%20of%20changes%20previously%20made%20by%20letter%20to%20file.md)

- FDA's January 7, 2025 lifecycle document remained marked draft on the October 19, 2026 landing-page check. Section XI distinguishes ongoing performance/reporting duties, routine 510(k) review limits and plan submission that is generally not required absent specified circumstances; De Novo/PMA controls can differ. Its pre-2026 quality-system citations need current-law checking [FDA draft f1–f5](../sources/AI%20security%20and%20control/2026-10-19/FDA%20AI%20device%20lifecycle%20draft%20-%20postmarket%20performance%20monitoring%20January%202025.md).

- FDA's September 1, 2026 O.N. Diagnostics warning letter says VirtuOst VFA 3.0.0's desktop-to-web migration expanded internet-exposed risk and required a new premarket notification. It separately finds CAPA 0080 verified implementation but lacked an effectiveness-verification plan. These March 2026 inspection-based regulatory positions are not adjudicated violations, demonstrated patient harm or verified corrective completion. [FDA O.N. Diagnostics 2026 f1-f2](../sources/Cyber%20and%20infrastructure%20resilience/2026-11-05/FDA%20Device%20Software%20-%20Change%20Review%20and%20Corrective%20Effectiveness.md)

### NRC screens, reference configurations and oversight

- NRC OIG found headquarters planned to stop biennial-report reviews while reports remained required, with poor communication of the change; management’s reliance on inspections was a stated position rather than an OIG finding of effectiveness. [Nuclear Regulatory Commission 2016 f2](../sources/AI%20security%20and%20control/2026-10-16/NRC%20OIG%202016%20-%20Audit%20of%20oversight%20of%2050.59%20changes.md)

- NRC reconstructed a Monticello screen against an obsolete reference configuration, which treated a changed levee strategy as enhancement rather than change; the later inspection required evaluation and a licence amendment. [Nuclear Regulatory Commission 2015 f1](../sources/AI%20security%20and%20control/2026-10-16/Monticello%202015%20-%20Stale%20safety%20baseline%20defeated%20flood-change%20screening.md)

- NRC’s San Onofre lessons report identifies at least 14 unevaluated analytical-method changes but says that issue was not inspected and dispositioned for enforcement after permanent shutdown; these are not 14 adjudicated violations. [Nuclear Regulatory Commission 2016 f2](../sources/AI%20security%20and%20control/2026-10-16/NRC%20San%20Onofre%20lessons%202016%20-%20Unevaluated%20analysis-method%20changes.md)

- NEI guidance says screened-out changes fall outside §50.59 documentation and reporting duties but should be documented under plant procedures; an internal screen, fuller evaluation and regulatory approval are distinct steps. [Nuclear Energy Institute 2000 f3](../sources/AI%20security%20and%20control/2026-10-16/NEI%2096-07%20Revision%201%20-%20Nuclear%20change%20screening%20and%20evaluation.md)

- NRC’s 2016 procedure prescribes triennial review of 18–37 evaluations, screenings or applicability determinations, selected by significance and complexity. This risk-selected audit includes no-evaluation decisions; it is neither a random sample nor exhaustive inspection of all changes. [Nuclear Regulatory Commission 2016 f1](../sources/AI%20security%20and%20control/2026-10-16/NRC%20IP%2071111.17T%20-%20Triennial%20audit%20of%20change%20screens.md)

- Clinton’s 2015 inspection rejected a 1997 evaluation allowing seismically unanalyzed switchgear configurations for up to 48 hours without prior approval. This was an inadequate formal evaluation rather than a failed screen-out; the violation period does not establish the first-discovery date. [Nuclear Regulatory Commission 2015 f2](../sources/AI%20security%20and%20control/2026-10-16/Clinton%202015%20inspection%20-%20Six%20evaluations%20and%2016%20screens%20with%20a%201997%20error.md)

- Nine Mile Point’s 2022 inspection traced a newer evaluation to a March 2009 change screened as equivalent. NRC found an amendment necessary after correcting the dose baseline; the 27-item scope does not classify all remaining entries as screen-outs. [Nuclear Regulatory Commission 2022 f2](../sources/AI%20security%20and%20control/2026-10-16/Nine%20Mile%20Point%202022%20inspection%20-%20A%202009%20equivalent%20change%20found%20in%20a%2027-item%20sample.md)

- Fermi’s 2021 change-review inspection produced a Green design-control finding over replacement-strainer loads and welds. Its association with procedure 71111.17T does not make it a published 50.59 violation or a reversal of the decision to forgo a license amendment. [Nuclear Regulatory Commission 2021 f2](../sources/AI%20security%20and%20control/2026-10-16/Fermi%202021%20inspection%20-%2024%20change%20reviews%20and%20a%20design-control%20finding.md)

- The source-note extraction identifies 15 NRC dataset rows coded 71111.17T during 2017–2022. Those are findings or violations rather than 15 erroneous screen-outs; the dataset supplies neither the sampled-decision denominator nor change-implementation and first-discovery dates. [Nuclear Regulatory Commission undated f3](../sources/AI%20security%20and%20control/2026-10-16/NRC%20findings%20and%20violations%20dataset%20-%20Procedure%20counts%20are%20not%20screen-error%20rates.md)

- Hope Creek’s 2025 report overturned one sampled EDG change screen and then rejected its follow-up no-approval evaluation. These were successive decisions about one change, not two independently sampled failures; immediate restrictions prevented use while the procedure was reconsidered. [Nuclear Regulatory Commission 2025 f2](../sources/AI%20security%20and%20control/2026-10-16/Hope%20Creek%202025%20inspection%20-%20One%20failed%20change%20screen%20among%2014%20reviews.md)

- NRC’s October 2023 inspection-basis document records that 71111.17T became a reference procedure in January 2023 and its objectives moved to 71111.21M. Missing later findings under the old code therefore cannot establish that change-control errors stopped. [Nuclear Regulatory Commission 2023 f1](../sources/AI%20security%20and%20control/2026-10-16/NRC%20engineering%20inspection%20basis%202023%20-%2050.59%20audits%20moved%20into%2071111.21M.md)

- Prairie Island inspectors identified a missing hydrogen-blast analysis on December 4, 2008 after an August 11 screen approval, prompting immediate stopped work before tank filling. The calculated 115-day interval has a documented discovery endpoint, unlike most change-to-report intervals. [Nuclear Regulatory Commission 2008 f3](../sources/AI%20security%20and%20control/2026-10-16/Prairie%20Island%202008%20inspection%20-%20One%20failed%20screen%20among%2019%20screen-outs.md)

- Shearon Harris’s 2001 inspection reports no findings of significance after reviewing 25 decision documents, including fourteen screen-outs and eleven full determinations. This significance-qualified negative outcome balances enforcement-selected cases, without proving every decision error-free or measuring inspection sensitivity. [U.S. Nuclear Regulatory Commission 2001 f2](../sources/AI%20security%20and%20control/2026-10-16/Shearon%20Harris%20Nuclear%20Power%20Plant%20-%20NRC%20Inspection%20Report%2050-400-01-03.md)

- NRC found that Dominion's removal of Millstone protection required fuller evaluation and likely prior approval, contrary to its original screen. The enforcement record directly links an incorrect decision to skip review with a credited offsite-power arrangement. [Millstone 2015 enforcement - Failed change screen and loss of offsi f2](../sources/AI%20security%20and%20control/2026-10-16/Millstone%202015%20enforcement%20-%20Failed%20change%20screen%20and%20loss%20of%20offsite%20power.md).

## Views

### NRC screens, reference configurations and oversight

- NRC’s regulatory guide treats loss of credited safety functions or assumptions, including single-failure tolerance, as relevant even when numerical acceptance results pass; it endorses industry screening guidance with specific qualifications. [Nuclear Regulatory Commission 2021 v1](../sources/AI%20security%20and%20control/2026-10-16/NRC%20RG%201.187%20Revision%203%20-%20Endorsed%20screens%20and%20digital%20modification%20limits.md)

- NRC’s 2025 oversight self-assessment measures completion, timeliness, consistency and supportability. Its thresholds do not estimate the false-negative rate of operator change screening; issue-identification-to-final-significance timing also starts later than change implementation. [Nuclear Regulatory Commission 2026 v1](../sources/AI%20security%20and%20control/2026-10-16/NRC%20ROP%20metrics%202025%20-%20Audit%20completion%20is%20not%20change-screen%20detection.md)

### Proposals and comparative evidence

- Stein and Dunlop recommend declaring foreseeable foundation-model modifications during initial assessment and triggering additional safety checks for substantial changes outside that scope; their FDA-inspired recommendation is a proposal without measured implementation effectiveness. [Stein 2023 v1](../sources/AI%20security%20and%20control/2026-10-16/Safe%20before%20sale%20-%20FDA-inspired%20change%20control%20for%20foundation%20models.md)

- Williams, Schuett and Anderljung propose lighter oversight for minor model updates and full reevaluation for major changes, drawing on aviation review; this conditional downstream-AI policy design has no tested effectiveness result. [Williams 2025 v1](../sources/AI%20security%20and%20control/2026-10-16/On%20Regulating%20Downstream%20AI%20Developers%20-%20Change-screen%20proposals.md)

- Regulatory consultant Shrestha infers that letter-to-file decisions generally work from relatively few published challenges. The note rejects that inference as unsupported without inspected-decision denominators; its AI-classified warning-letter corpus has unchecked counts, heterogeneous inclusions and an internal subset mismatch. [Shrestha 2026 v1](../sources/AI%20security%20and%20control/2026-10-16/FDA%20warning-letter%20tally%202026%20-%20Innolitics%20counts%2086%20change%20disputes.md)

## Contradictions

- FDA’s software-change-control recall category is not itself proof that premarket authorization was skipped. [Food and Drug Administration 2026 f1](../sources/AI%20security%20and%20control/2026-10-16/RefleXion%20X1%202026%20recall%20-%20Software%20change-control%20cause%20category.md)

- NRC’s identified San Onofre method-change concerns were explicitly not enforcement-dispositioned; keep them separate from adjudicated violations. [Nuclear Regulatory Commission 2016 f2](../sources/AI%20security%20and%20control/2026-10-16/NRC%20San%20Onofre%20lessons%202016%20-%20Unevaluated%20analysis-method%20changes.md)

## Key numbers

The values above retain their source-specific dates, populations and cost or outcome definitions; they are not pooled.

## Open questions

No directly matching existing Q-note was located in the shared knowledge folder; the neighboring topics in Scope provide the current routes.

## Gaps

- Public, matched records connecting authorized envelopes, actual later updates, regulator sampling and sustained safety outcomes.

- A tested major/minor boundary for frontier-model scaffolds, fine-tuning and cumulative changes, with named decision owners.

## Sources

- [14 CFR Part 21, Subpart D—Changes to Type Certificates](../sources/AI%20security%20and%20control/2026-10-16/14%20CFR%20Part%2021%20Subpart%20D%20-%20Major%20and%20minor%20type-design%20changes.md) · tier 1 · legislation · undated
- [21 CFR 807.81—When a premarket notification submission is required](../sources/AI%20security%20and%20control/2026-10-16/21%20CFR%20807.81%20-%20Device%20modification%20and%20PCCP%20submission%20triggers.md) · tier 1 · legislation · undated
- [Audit of NRC’s Oversight of 10 CFR 50.59, “Changes, tests and experiments”](../sources/AI%20security%20and%20control/2026-10-16/NRC%20OIG%202016%20-%20Audit%20of%20oversight%20of%2050.59%20changes.md) · tier 1 · report · 2016
- [Clinton Power Station — Evaluations of Changes, Tests, and Experiments and Permanent Plant Modifications Baseline Inspection Report 05000461/2015008](../sources/AI%20security%20and%20control/2026-10-16/Clinton%202015%20inspection%20-%20Six%20evaluations%20and%2016%20screens%20with%20a%201997%20error.md) · tier 1 · report · 2015
- [Deciding When to Submit a 510(k) for a Software Change to an Existing Device](../sources/AI%20security%20and%20control/2026-10-16/FDA%20software%20changes%20-%20When%20a%20new%20510k%20is%20required%202017.md) · tier 1 · report · 2017
- [FAA Order 8100.15C: Organization Designation Authorization Procedures](../sources/AI%20security%20and%20control/2026-10-16/FAA%20Order%208100.15C%20-%20Change%20notification%20and%20oversight%20sampling.md) · tier 1 · report · 2025
- [Guidance for Implementation of 10 CFR 50.59, “Changes, Tests, and Experiments”](../sources/AI%20security%20and%20control/2026-10-16/NRC%20RG%201.187%20Revision%203%20-%20Endorsed%20screens%20and%20digital%20modification%20limits.md) · tier 1 · report · 2021
- [Guidelines for 10 CFR 50.59 Implementation](../sources/AI%20security%20and%20control/2026-10-16/NEI%2096-07%20Revision%201%20-%20Nuclear%20change%20screening%20and%20evaluation.md) · tier 1 · report · 2000
- [Hope Creek Generating Station — Comprehensive Engineering Team Inspection Report 05000354/2024010](../sources/AI%20security%20and%20control/2026-10-16/Hope%20Creek%202025%20inspection%20-%20One%20failed%20change%20screen%20among%2014%20reviews.md) · tier 1 · report · 2025
- [ICU Medical — Warning Letter CMS 702535](../sources/AI%20security%20and%20control/2026-10-16/ICU%20Medical%202025%20warning%20-%20Recall%20software%20corrections%20documented%20only%20to%20file.md) · tier 1 · report · 2025
- [Inspection of Medical Device Manufacturers](../sources/AI%20security%20and%20control/2026-10-16/FDA%20CP%207382.850%20-%20Inspection%20of%20device%20changes%20under%20QMSR%202026.md) · tier 1 · report · 2026
- [Inspection Procedure 71111 Attachment 17T: Evaluations of Changes, Tests, and Experiments](../sources/AI%20security%20and%20control/2026-10-16/NRC%20IP%2071111.17T%20-%20Triennial%20audit%20of%20change%20screens.md) · tier 1 · report · 2016
- [iRhythm Technologies, Inc. — Warning Letter CMS 643474](../sources/AI%20security%20and%20control/2026-10-16/iRhythm%202023%20warning%20-%20Algorithm%20change%20disputed%20after%20the%202022%20inspection.md) · tier 1 · report · 2023
- [Lycoming Special Certification Review Team (SCRT): Final Report](../sources/AI%20security%20and%20control/2026-10-16/Lycoming%202004%20special%20review%20-%20Three%20wrongly%20minor%20changes%20among%20nine%20ECOs.md) · tier 1 · report · 2004
- [Marketing Submission Recommendations for a Predetermined Change Control Plan for Artificial Intelligence-Enabled Device Software Functions](../sources/AI%20security%20and%20control/2026-10-16/FDA%20AI%20predetermined%20change%20control%20plans%20-%202024%20final%20and%202025%20revision.md) · tier 1 · report · 2025
- [Nine Mile Point Nuclear Station — Integrated Inspection Report 05000220/2022002 and 05000410/2022002 and Independent Spent Fuel Storage Installation Report 07201036/2022001](../sources/AI%20security%20and%20control/2026-10-16/Nine%20Mile%20Point%202022%20inspection%20-%20A%202009%20equivalent%20change%20found%20in%20a%2027-item%20sample.md) · tier 1 · report · 2022
- [On Regulating Downstream AI Developers](../sources/AI%20security%20and%20control/2026-10-16/On%20Regulating%20Downstream%20AI%20Developers%20-%20Change-screen%20proposals.md) · tier 1 · report · 2025
- [Prairie Island Nuclear Generating Plant, Units 1 and 2 — Evaluations of Changes, Tests, or Experiments and Permanent Plant Modifications Baseline Inspection Report 05000282/2008007; 05000306/2008007](../sources/AI%20security%20and%20control/2026-10-16/Prairie%20Island%202008%20inspection%20-%20One%20failed%20screen%20among%2019%20screen-outs.md) · tier 1 · report · 2008
- [Safe before sale: Learnings from the FDA’s model of life sciences oversight for foundation models](../sources/AI%20security%20and%20control/2026-10-16/Safe%20before%20sale%20-%20FDA-inspired%20change%20control%20for%20foundation%20models.md) · tier 1 · report · 2023
- [Millstone Power Station Units 2 and 3—Notice of Violation and Exercise of Enforcement Discretion](../sources/AI%20security%20and%20control/2026-10-16/Millstone%202015%20enforcement%20-%20Failed%20change%20screen%20and%20loss%20of%20offsite%20power.md) · tier 1 · report · 2015
- [Artificial Intelligence-Enabled Device Software Functions: Lifecycle Management and Marketing Submission Recommendations](../sources/AI%20security%20and%20control/2026-10-19/FDA%20AI%20device%20lifecycle%20draft%20-%20postmarket%20performance%20monitoring%20January%202025.md) · tier 1 · report · 2025
- [O.N. Diagnostics, LLC - 730301 - 09/01/2026](../sources/Cyber%20and%20infrastructure%20resilience/2026-11-05/FDA%20Device%20Software%20-%20Change%20Review%20and%20Corrective%20Effectiveness.md) · tier 1 · report · 2026
- [A note too far. When a letter to file gets a warning letter instead.](../sources/AI%20security%20and%20control/2026-10-16/FDA%20warning-letter%20tally%202026%20-%20Innolitics%20counts%2086%20change%20disputes.md) · tier 2 · post · 2026
- [FAA Lacks an Effective Staffing Model and Risk-Based Oversight Process for Organization Designation Authorization](../sources/AI%20security%20and%20control/2026-10-16/DOT%20OIG%202015%20ODA%20oversight%20-%20123%20findings%20without%20a%20change-decision%20denominator.md) · tier 2 · report · 2015
- [FAA Order 8110.4C, Type Certification, with Changes 1 through 7](../sources/AI%20security%20and%20control/2026-10-16/FAA%20Order%208110.4C%20-%20Type-design%20change%20approval%20guidance.md) · tier 2 · report · 2005
- [Fermi Power Plant, Unit 2 — Triennial Inspection of Evaluation of Changes, Tests and Experiments Baseline Inspection Report 05000341/2021011](../sources/AI%20security%20and%20control/2026-10-16/Fermi%202021%20inspection%20-%2024%20change%20reviews%20and%20a%20design-control%20finding.md) · tier 2 · report · 2021
- [Findings and Violations — Operating Reactor Historical Dataset and Data Dictionary](../sources/AI%20security%20and%20control/2026-10-16/NRC%20findings%20and%20violations%20dataset%20-%20Procedure%20counts%20are%20not%20screen-error%20rates.md) · tier 2 · dataset · undated
- [HeartFocus (V.1.1.1): K242807 clearance letter and 510(k) summary](../sources/AI%20security%20and%20control/2026-10-16/HeartFocus%20K242807%20-%20Authorized%20model%20retraining%20and%20change%20control%20plan.md) · tier 2 · report · 2025
- [Inspection Manual Chapter 0308, Attachment 2: Technical Basis for Inspection Program](../sources/AI%20security%20and%20control/2026-10-16/NRC%20engineering%20inspection%20basis%202023%20-%2050.59%20audits%20moved%20into%2071111.21M.md) · tier 2 · report · 2023
- [Monticello Nuclear Generating Plant—NRC 95002 Supplemental Inspection Report 05000263/2014009 and Exercise of Enforcement Discretion](../sources/AI%20security%20and%20control/2026-10-16/Monticello%202015%20-%20Stale%20safety%20baseline%20defeated%20flood-change%20screening.md) · tier 2 · report · 2015
- [Nihon Kohden Digital Health Solutions, LLC — Warning Letter MARCS-CMS 727803](../sources/AI%20security%20and%20control/2026-10-16/Nihon%20Kohden%202026%20warning%20-%20Alarm%20software%20change%20wrongly%20screened%20out.md) · tier 2 · report · 2026
- [Regulating Flexibility for Artificial Intelligence FDA Experience with Predetermined Change Control Plans](../sources/AI%20security%20and%20control/2026-10-16/FDA%20PCCP%20early%20experience%20-%20Rosen%20and%20Mandl%202025.md) · tier 2 · paper · 2025
- [10 CFR 50.59 Issues Identified in NRC’s San Onofre Steam Generator Tube Degradation Lessons Learned Report](../sources/AI%20security%20and%20control/2026-10-16/NRC%20San%20Onofre%20lessons%202016%20-%20Unevaluated%20analysis-method%20changes.md) · tier 3 · report · 2016
- [510(k) Premarket Notification K240177 — Zio AT® device (A100A1001)](../sources/AI%20security%20and%20control/2026-10-16/FDA%20K240177%20-%20Zio%20AT%20clearance%20in%20October%202024.md) · tier 3 · dataset · 2024
- [Calendar Year 2025 Reactor Oversight Process Self-Assessment Metric Overview and Report](../sources/AI%20security%20and%20control/2026-10-16/NRC%20ROP%20metrics%202025%20-%20Audit%20completion%20is%20not%20change-screen%20detection.md) · tier 3 · report · 2026
- [Class 2 Device Recall: RefleXion X1 Radiotherapy System, Z-1656-2026](../sources/AI%20security%20and%20control/2026-10-16/RefleXion%20X1%202026%20recall%20-%20Software%20change-control%20cause%20category.md) · tier 3 · dataset · 2026
- [iRhythm Technologies Receives FDA 510(k) Clearance for Design Updates Previously Made to Its Zio® AT Device](../sources/AI%20security%20and%20control/2026-10-16/iRhythm%20October%202024%20-%20Clearance%20of%20changes%20previously%20made%20by%20letter%20to%20file.md) · tier 3 · post · 2024
- [Shearon Harris Nuclear Power Plant, Unit 1: Baseline Integrated Resident Inspection Report 50-400/01-03](../sources/AI%20security%20and%20control/2026-10-16/Shearon%20Harris%20Nuclear%20Power%20Plant%20-%20NRC%20Inspection%20Report%2050-400-01-03.md) · tier 3 · report · 2001
- [Warning Letters: An Untapped Source for Understanding When Device Changes Require a New 510(k)](../sources/AI%20security%20and%20control/2026-10-16/FDA%20Law%20Blog%202025%20-%20More%20than%20eighty%20warnings%20about%20device%20changes.md) · tier 3 · post · 2025
