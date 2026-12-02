---
type: topic
title: "Radiotherapy interlocks and corrective action"
areas: ["AI security and control"]
updated: 2026-10-19
written-by: "gpt-6"
organized-by: "codex-1"
status: unreviewed
standing: noncanonical
---

# Radiotherapy interlocks and corrective action

**Scope.** Therac-25, Białystok and Panama radiation incidents: independent protection, software/procedure failure, regulator intervention and corrective-plan milestones. These are comparators for [[Engineering assurance cases for AI safety]], [[Regulatory change control for safety-critical systems]] and [[Product recalls and safety-stop implementation]].

**Read this first.** The library sources describe different failure mechanisms. Białystok is not evidence of software replacing an interlock, and Panama is not evidence of removing physical shielding. Historical synthesis, contemporary agency assurance and database transcription retain different evidential weight.

## Overview

- **Therac-25 omitted some independent protection.** Leveson and Turner contrast related Therac-20 software behavior contained by hardware protection with Therac-25's design and follow-through failures; they do not say every interlock disappeared ([Investigation f2–f4, v1–v2](../sources/AI%20security%20and%20control/2026-10-19/An%20investigation%20of%20the%20Therac-25%20accidents.md)).
- **Initial interim assurance preceded a distinct later fault and a recommendation to stop routine use.** FDA's December 1986 editing restrictions differ from its March 1987 account requiring an approved, implemented corrective plan ([FDA December f1–f3, v1](../sources/AI%20security%20and%20control/2026-10-19/FDA%20Monitoring%20Correction%20of%20Therac%20Radiation%20Therapy%20Units.md); [FDA March f1–f4](../sources/AI%20security%20and%20control/2026-10-19/Therac-25%20Accelerator%20Purchasers%20Advised%20To%20Discontinue%20Routine%20Use.md)).
- **Interlock hardware can itself fail latently.** IAEA reconstructs Białystok's combined fuse/diode fault; its safety failure was a faulty diode rather than documented replacement by software ([Białystok f1–f3](../sources/AI%20security%20and%20control/2026-10-19/Accidental%20Overexposure%20of%20Radiotherapy%20Patients%20in%20Bialystok.md)).
- **Unverified procedural changes can create a different route to overdose.** IAEA's Panama report describes multiple blocks entered as one contour and use without verification testing ([Panama f1–f4](../sources/AI%20security%20and%20control/2026-10-19/Investigation%20of%20an%20Accidental%20Exposure%20of%20Radiotherapy%20Patients%20in%20Panama.md)).

## Facts

### Therac design, recognition and correction

- Leveson and Turner reconstruct six known overdoses in June 1985–January 1987, independent-protection omissions and repeated warnings. Their account separates the May 2, 1986 defect declaration, June 13 plan submission, February 10, 1987 adverse findings, May 26 conditional approval and July 21 final revision. These are correspondence-based historical reconstructions, not proof of installation completion ([Investigation f1–f9](../sources/AI%20security%20and%20control/2026-10-19/An%20investigation%20of%20the%20Therac-25%20accidents.md)).
- FDA's December 1986 bulletin publicly states that it must approve the corrective action program, records interim edit-mode disabling, and reports a related Therac-20 fault contained by fuse protection. Its prediction that interim measures would prevent similar events is a dated assessment ([FDA December f1–f3, v1](../sources/AI%20security%20and%20control/2026-10-19/FDA%20Monitoring%20Correction%20of%20Therac%20Radiation%20Therapy%20Units.md)).
- FDA's March 1987 bulletin says a manufacturer telegram recommended discontinuing routine patient use until a plan was approved and implemented. The January 17 Yakima fault was unrelated to the Tyler editing fault, and proposed additional protection was to be independent of computer control. The bulletin does not give a precise telegram date ([FDA March f1–f4](../sources/AI%20security%20and%20control/2026-10-19/Therac-25%20Accelerator%20Purchasers%20Advised%20To%20Discontinue%20Routine%20Use.md)).
- FDA Consumer distinguishes interim changes, a November 1986 plant assessment and final plan approval on July 29, 1987. Its description of new interlocks/fail-safe shutdown does not itself specify every circuit's independence or verify all later outcomes ([FDA Consumer f1–f4](../sources/AI%20security%20and%20control/2026-10-19/Faulty%20Therapy%20Machines%20Cause%20Radiation%20Overdoses.md)).
- GAO's selected-recall review records Therac-25's two software defects and patient-death consequence. Its database is explicitly not the primary recall record; the June 3, 1987 date/five-unit profile remains a transcription lead without rendered-page confirmation in the source note ([GAO f1–f3](../sources/AI%20security%20and%20control/2026-10-19/Medical%20Device%20Recalls%20-%20Examination%20of%20Selected%20Cases.md)).

### Different failure mechanisms in later clinical cases

- IAEA reports five affected Białystok patients after February 27, 2001 treatment resumed following power interruption. A fuse fault combined with a latent open diode and ineffective monitoring; the diode damage history is speculative ([Białystok f1–f3](../sources/AI%20security%20and%20control/2026-10-19/Accidental%20Overexposure%20of%20Radiotherapy%20Patients%20in%20Bialystok.md)).
- IAEA's Panama mission covers 28 patients treated August 2000–March 2001 with the altered contour-entry procedure. Exposure times were about twice those needed; eight had died by the mission, with at least five deaths probably radiation related and other attribution uncertain. Those are mission-time assessments, not a final mortality count ([Panama f1–f4](../sources/AI%20security%20and%20control/2026-10-19/Investigation%20of%20an%20Accidental%20Exposure%20of%20Radiotherapy%20Patients%20in%20Panama.md)).

## Views

- Leveson and Turner recommend independent protection, defensive design, incident tracking and useful operator information; they reject fixing a single observed bug as sufficient assurance ([Investigation v1–v2](../sources/AI%20security%20and%20control/2026-10-19/An%20investigation%20of%20the%20Therac-25%20accidents.md)).
- In her 2017 retrospective, Leveson distinguishes safety from software reliability and requirements compliance, criticizes unsupported probabilistic reassurance and later follow-through, and recommends early hazard analysis. This short expert article is not a sampled prevalence study or re-investigation ([Leveson f1–f2, v1–v4](../sources/AI%20security%20and%20control/2026-10-19/The%20Therac-25%20-%2030%20Years%20Later.md)).
- IAEA recommends pre-treatment interlock testing and independent monitoring for Białystok; Panama recommendations include independent manual dose/time checks, change testing/approval, staffing and integrated QA ([Białystok v1](../sources/AI%20security%20and%20control/2026-10-19/Accidental%20Overexposure%20of%20Radiotherapy%20Patients%20in%20Bialystok.md); [Panama v1](../sources/AI%20security%20and%20control/2026-10-19/Investigation%20of%20an%20Accidental%20Exposure%20of%20Radiotherapy%20Patients%20in%20Panama.md)).
- GAO recommends deeper investigation of recall-system vulnerabilities rather than treating database profiles as complete histories ([GAO v1](../sources/AI%20security%20and%20control/2026-10-19/Medical%20Device%20Recalls%20-%20Examination%20of%20Selected%20Cases.md)).

## Contradictions

- FDA's December 1986 interim assurance and March 1987 stop recommendation concern successive states of knowledge and distinct faults. They should not be compressed into one unchanged agency position ([FDA December v1](../sources/AI%20security%20and%20control/2026-10-19/FDA%20Monitoring%20Correction%20of%20Therac%20Radiation%20Therapy%20Units.md); [FDA March f1–f4](../sources/AI%20security%20and%20control/2026-10-19/Therac-25%20Accelerator%20Purchasers%20Advised%20To%20Discontinue%20Routine%20Use.md)).
- May conditional approval, July final revision, July 29 approval and a database recall date describe different events, rather than competing dates for a single universal stop ([Investigation f8–f9](../sources/AI%20security%20and%20control/2026-10-19/An%20investigation%20of%20the%20Therac-25%20accidents.md); [FDA Consumer f3](../sources/AI%20security%20and%20control/2026-10-19/Faulty%20Therapy%20Machines%20Cause%20Radiation%20Overdoses.md); [GAO f2](../sources/AI%20security%20and%20control/2026-10-19/Medical%20Device%20Recalls%20-%20Examination%20of%20Selected%20Cases.md)).

## Key numbers

- Six known Therac-25 accidents; five Białystok patients; 28 Panama patients in the stated cohort. Different cases and exposure definitions preclude pooling as a failure rate ([Investigation f1](../sources/AI%20security%20and%20control/2026-10-19/An%20investigation%20of%20the%20Therac-25%20accidents.md); [Białystok f1](../sources/AI%20security%20and%20control/2026-10-19/Accidental%20Overexposure%20of%20Radiotherapy%20Patients%20in%20Bialystok.md); [Panama f1](../sources/AI%20security%20and%20control/2026-10-19/Investigation%20of%20an%20Accidental%20Exposure%20of%20Radiotherapy%20Patients%20in%20Panama.md)).

## Open questions

No directly matching existing Q-note was identified in the targeted search.

## Gaps

The complete original Therac correspondence and installation ledger, rendered GAO case profile and comparable hazardous-demand denominators are absent. Planned independent protection and regulatory approval do not establish a quantified stop-failure probability.

## Sources
- [An investigation of the Therac-25 accidents](../sources/AI%20security%20and%20control/2026-10-19/An%20investigation%20of%20the%20Therac-25%20accidents.md) · tier 1 · paper · 1993
- [Faulty Therapy Machines Cause Radiation Overdoses](../sources/AI%20security%20and%20control/2026-10-19/Faulty%20Therapy%20Machines%20Cause%20Radiation%20Overdoses.md) · tier 1 · article · 1987
- [FDA Monitoring Correction of Therac Radiation Therapy Units](../sources/AI%20security%20and%20control/2026-10-19/FDA%20Monitoring%20Correction%20of%20Therac%20Radiation%20Therapy%20Units.md) · tier 1 · article · 1986
- [The Therac-25: 30 Years Later](../sources/AI%20security%20and%20control/2026-10-19/The%20Therac-25%20-%2030%20Years%20Later.md) · tier 1 · paper · 2017
- [Therac-25 Accelerator Purchasers Advised To Discontinue Routine Use](../sources/AI%20security%20and%20control/2026-10-19/Therac-25%20Accelerator%20Purchasers%20Advised%20To%20Discontinue%20Routine%20Use.md) · tier 1 · article · 1987

- [Accidental Overexposure of Radiotherapy Patients in Białystok](../sources/AI%20security%20and%20control/2026-10-19/Accidental%20Overexposure%20of%20Radiotherapy%20Patients%20in%20Bialystok.md) · tier 2 · report · 2004
- [Investigation of an Accidental Exposure of Radiotherapy Patients in Panama: Report of a Team of Experts, 26 May-1 June 2001](../sources/AI%20security%20and%20control/2026-10-19/Investigation%20of%20an%20Accidental%20Exposure%20of%20Radiotherapy%20Patients%20in%20Panama.md) · tier 2 · report · 2001
- [Medical Device Recalls: Examination of Selected Cases](../sources/AI%20security%20and%20control/2026-10-19/Medical%20Device%20Recalls%20-%20Examination%20of%20Selected%20Cases.md) · tier 2 · report · 1989
