---
type: "source"
kind: "paper"
title: "An investigation of the Therac-25 accidents"
author: ["Leveson, Nancy G.","Turner, Clark S."]
issued: "1993-07"
publisher: "Computer"
link: "https://doi.org/10.1109/MC.1993.274940"
doi: "10.1109/mc.1993.274940"
accessed: "2026-10-19"
tier: 1
areas: ["AI security and control"]
topics: ["Radiotherapy interlocks and corrective action"]
found-by: "codex-1"
written-by: "gpt-6"
bib: "verified"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# An investigation of the Therac-25 accidents

**Provenance.** Original investigation, Computer 26(7), pp. 18-41; read the complete published PDF's relevant historical, technical and corrective-action sections in a [Columbia university mirror](https://www.cs.columbia.edu/~junfeng/08fa-e6998/sched/readings/therac25.pdf), cross-checking the [MIT HTML reprint](https://web.mit.edu/6.033/2004/wwwdocs/papers/Therac_1.html). DOI verified by bib; author names expanded from the PDF byline. Found from the assigned question and citation tracing.

**Who is behind it.** Leveson was a University of Washington computer-science professor specializing in software safety; Turner was her doctoral student and an attorney. FDA's Ed Miller and Canadian regulator Gordon Symonds reviewed drafts (p. 41). This is an independent research reconstruction of lawsuits, correspondence and regulator records, not the regulator's own accident report. No funding statement found in the sections read. The authors advocate system safety and acknowledge missing manufacturer development/management information.

## Facts

- The authors reconstruct six overdoses during June 1985-January 1987: "six known accidents" (p. 18). As of July 1993; original synthesis of clinical/legal/regulatory records, underlying individual files not independently read here. The history covers Marietta, Hamilton, two Tyler incidents and two Yakima incidents, with differing evidence about causes and outcomes. ^f1
- The first Yakima account places the relevant treatment in "December 1985" and separately says treatments ended "January6,1986" (p. 26; spacing as extracted from PDF). As of the 1993 reconstruction; original documentary synthesis. January 6 is a treatment-completion date, not a verified overdose date. ^f10
- Earlier Theracs retained stand-alone hardware safeguards; for Therac-25 AECL decided "not to duplicate" all existing hardware safety mechanisms (pp. 19-20). As of design history reconstructed in 1993; author synthesis. This means some independent protection was omitted, not that every interlock or room emergency switch disappeared. ^f2
- Therac-20 users reproduced a related editing fault after the Tyler accidents, but its independent protective circuits prevented beam activation: "no danger" of patient radiation exposure from that fault (p. 29). As of 1986 investigation, reported in 1993; repeats physicist Frank Borger's investigation. The [December 1986 FDA bulletin](<FDA Monitoring Correction of Therac Radiation Therapy Units.md>) independently describes the fuse protection. ^f3
- A consultant recommended independent turntable-position verification after Hamilton; Canadian authorities and the clinic requested it, but it was not installed at that stage: "No independent" interlock (p. 25). As of the 1985-early-1986 requests; repeats consultant/Canadian-regulator/clinic correspondence not independently obtained. ^f4
- On May 2, 1986 FDA declared Therac-25 defective, demanded a corrective action plan (CAP), and required purchaser renotification: "May 2, 1986" (p. 31). As of that letter, reconstructed in 1993; repeats FDA correspondence. AECL's preceding April 15 notice had proposed disabling the cursor-up key; FDA objected that it inadequately explained the defect and hazard. ^f5
- AECL's initial CAP was submitted June 13, 1986: "June 13" (p. 31). It combined software changes with an independent hardware high-pulse shutdown circuit, restricted editing and manual revisions (pp. 31-32). As of that submission; repeats AECL's plan, not evidence that all changes were already installed. ^f6
- On February 10, 1987 FDA issued a Notice of Adverse Findings: "Findings" (p. 35), sought hardware turntable interlocking and asked AECL to recommend discontinuing routine therapy until an approved amended CAP was completed. The quoted letter allowed an exceptional individual-treatment risk judgment; avoid calling this an unconditional ban. As of that notice; repeats FDA correspondence. The [March 1987 bulletin](<Therac-25 Accelerator Purchasers Advised To Discontinue Routine Use.md>) is a directly read original FDA account. ^f7
- FDA conditionally approved CAP revision 4 on "May 26", 1987 (p. 37), subject to final test results, independent safety analysis, revised manual distribution and a completion deadline. As of that response; repeats FDA correspondence. This is distinct from final approval. ^f8
- AECL issued final revision 5 on "July 21", 1987 (p. 37). Final measures included independent hardware single-pulse shutdown, improved position logic, a potentiometer, bending-magnet interlocking, dose-fault suspension and software/interface changes. As of that submission; repeats AECL's plan, not installation-completion evidence. This is distinct from FDA Consumer's July 29 approval and GAO's June 3 recall database date. ^f9

## Views

- Leveson and Turner argue that software must be treated as one potentially failing component, so a single software defect cannot cause catastrophic loss; they recommend retaining independent protection, defensive design, incident tracking and meaningful operator information (pp. 38-40). Strong engineering recommendation, not a measured comparative failure rate. ^v1
- They reject a single-bug explanation: poor incident follow-up, inadequate engineering, unrealistic risk analysis and organizational/regulatory interactions contributed. Fixing the observed bug alone does not establish system safety (pp. 38-39). ^v2

## Summary

The investigation's strongest architectural comparison is between Therac-20 and Therac-25. Computer control was added to older machines while existing hardware protection remained. Therac-25 instead gave software greater safety responsibility. A related editing fault could trip protection on Therac-20 without irradiating the patient; on Therac-25, unsafe combinations of beam intensity and machine configuration could reach the patient.

The paper distinguishes the rapid-editing race implicated at Tyler from the setup-check counter/coordination problem implicated in the second Yakima accident. It does not establish the precise software mechanism of the three earlier overdoses. Patient-dose estimates varied across reconstructions, partly because dose monitors saturated; avoid one universal overdose multiplier.

Corrective action was iterative. An initial operating workaround and successive software changes did not establish safety against additional failure modes. Following Yakima, FDA required broader safeguards and recommended discontinuing routine therapy during the remaining corrective work. The final plan combined software fixes, independent hardware shutdown and configuration protection, changed restart behavior, and documentation. Later safety analysis identified further protection needs, so approval of the 1987 CAP is not the same event as completion of every subsequent modification.

The authors' central recommendation is to engineer the whole hazardous process so that software failure has bounded consequences. Their account also gives users an important role: local physicists reproduced the problem and user meetings helped determine the corrective design.

## Key numbers

- Six reconstructed overdoses, June 1985-January 1987 (p. 18; individual dates in Facts).
- Initial CAP June 13, 1986; conditional approval May 26, 1987; final revision July 21, 1987 (pp. 31, 37). No demand-based reliability estimate follows from these counts.

## Methods and limits

Documentary reconstruction, not direct access to all source code, all clinical records or manufacturer management records. Some underlying documents were unpublished; p. 41 says the journal omitted references to unavailable records. Read original FDA publications alongside this synthesis. The 1992 [UCI technical report](https://escholarship.org/uc/item/5dr206s3) and 1995 Safeware chapter are versions of this investigation, not independent corroboration; their complete texts were not read in this run. The author-hosted chapter URL timed out.

