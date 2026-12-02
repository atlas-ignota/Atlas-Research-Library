---
type: source
kind: report
title: "Boeing 737 MAX Flight Control System: Observations, Findings, and Recommendations"
author: ["Joint Authorities Technical Review"]
issued: 2019-10-11
publisher: "Federal Aviation Administration"
link: "https://www.faa.gov/sites/faa.gov/files/2021-08/Final_JATR_Submittal_to_FAA_Oct_2019.pdf"
accessed: 2026-10-15
tier: 1
areas: ["AI security and control"]
topics: ["Resident regulators and independence of embedded oversight"]
found-by: "codex-2"
written-by: "gpt-6"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# 737 MAX delegation and regulator communication - JATR 2019

**Provenance.** Multinational technical review read at the executive delegation discussion and Recommendation R5 with supporting observations/findings, printed pp.26–29. The FAA-hosted 2021 upload is the October 2019 report, not a new edition. 737 MAX delegation and regulator communication - JATR 2019 - Full text

**Who is behind it.** Civil aviation authorities from multiple jurisdictions and NASA, convened to review certification. Relevant technical expertise and cross-authority participation strengthen the diagnosis, but this is a certification review rather than an independent causal experiment or comprehensive accident investigation.

## Facts

- Delegation expanded during the project: "approximately 40%" of certification plans were initially delegated, and some retained plans were later delegated (p.26, O5.1-A). Safety-critical MCAS system-safety documents were among retained items subsequently delegated (F5.1-A). As of the 2019 review; original technical-review findings. ^f1
- Resources were asymmetric: approximately 1,500 Boeing ODA personnel versus 45 BASOO personnel, including 24 engineers (p.27, O5.2-B/F5.2-A: "24 engineers total"). As reviewed 2019; original staffing description. These groups have different roles, so this is not a directly comparable caseload ratio. ^f2
- The team observed "signs of undue pressure" on engineering unit members performing delegated work (p.28, F5.3-A). As of 2019 review; original qualitative finding, not a measured prevalence estimate. ^f3
- Boeing procedures required internal resolution attempts first, narrowed direct FAA contact to technical-method clarification, and required a conversation summary to the ODA. JATR says the layers "may prevent “free” communication" (p.29, F5.5-A). As of 2019 procedures; original document review and assessment. ^f4

## Views

- JATR recommends retaining or directly overseeing safety-critical approvals, staffing FAA sufficiently that resource shortages do not determine delegation, and enabling contact "without fear of punitive action or process violation" (p.26, R5/R5.1). These are recommendations, with reasoning from lost information and constrained oversight; no measured reform effect is claimed. ^v1
- R5.5 recommends direct technical contact protected from reprisal; R5.6 recommends reviewing both open and closed corrective actions and survey results for systemic trends (pp.28–29). Closing a case should therefore not remove it from institutional learning. ^v2

## Summary

JATR identifies a coupling between regulator capacity, delegated technical decisions and communication barriers. FAA progressively delegated important work while its staff lacked sufficient involvement to understand some design issues. That is different from a claim that all delegation is unsafe: the recommendation is to retain enough technical capacity and involvement to make meaningful independent judgments on critical questions.

Formal access also fell short of candid access. A unit member could contact FAA in some circumstances, but internal-resolution and reporting procedures could make the interaction visible, narrow its scope or discourage raising unresolved safety concerns. Protected contact, clearer procedures and review of recurrent findings are intended to address those mechanisms. These are concrete institutional designs for AI oversight, but the report does not demonstrate their later effectiveness.

## Key numbers

- Approximately 40% initial plan delegation, followed by further delegation (p.26; ^f1).
- Approximately 1,500 company ODA staff; 45 FAA office staff, 24 engineers (p.27; ^f2), not equivalent functional denominators.

## Methods and limits

Focused reading of expert observations, documentary review and recommendations. JATR did not exhaustively review other ODAs (p.26), and its staffing concerns sometimes reflect uncertainty about experience rather than verified incompetence. Recommendation R5 is a proposal; later legislation and audits must supply implementation and outcome evidence.

## 2026-10-16 — codex-1 — gpt-6 — Change screens

**Provenance.** Read the existing primary full-text copy at observations O 3.4-A/B, p.18; finding F 2.7-A, pp.13–14; recommendations R 1.2/R 1.3, pp.5–6. New scope: change evolution and integration, supplementing the original delegation-focused reading.

### Facts

- The low-speed expansion followed testing: “Extension of MCAS to the low-speed and 1g environment during the flight program was due to unacceptable stall characteristics with STS only” (O 3.4-B, p.18). As reconstructed October 2019; original technical-review finding. This places the change during development, not as a post-deployment update. ^f20261016c1-1
- JATR describes MCAS information as “fragmented” and delivered to “disconnected groups” (F 2.7-A, p.13). As reconstructed 2019; original qualitative finding. It explicitly says FAA was not completely unaware of MCAS. ^f20261016c1-2

### Views

- JATR believes full awareness likely would have prompted an issue paper on the novel use of the stabilizer and exposed its potential to overpower the elevator (F 2.7-A, pp.13–14); this is the team's counterfactual judgment, not demonstrated accident-prevention effectiveness. ^v20261016c1-1
- JATR recommends reviewing the “change, areas affected by the change, and areas affecting a change” and mandatory aircraft-level reviews along certification (R 1.2/R 1.3, pp.5–6). It reasons that one-way affected-area analysis misses interactions such as AOA/MCAS. ^v20261016c1-2

## 2026-10-19 - codex-1 - gpt-6 - MCAS authority and crew response

**Provenance.** Read the original helper extraction b790a0364692b46f.txt at printed pp.13–16 and 30–35, extending the prior delegation/change-screen readings. This is the October 11, 2019 review; the existing full text remains the same work.

### Facts

- Test-flight guidance was carried into a design assumption: "recognition time is assumed to be 1 second, and reaction time is assumed to be 3 seconds" (O2.8-A, p.14); O2.8-C says the 4-second total was used to bound erroneous MCAS travel. As reconstructed October 2019; original certification review. This is neither an observed accident response time nor the elapsed time until impact. ^f20261019c1mcas1
- JATR found "No studies were found that substantiate the FAA guidance" on recognition/reaction time (O2.8-D, p.14). As of its review; original literature/documentary finding, not proof that all relevant human-factors research was absent. ^f20261019c1mcas2
- The team found no complete workload validation: "A complete workload assessment was not performed" for erroneous AOA effects with MCAS added (F6.4-A, p.31). As reconstructed 2019; original expert finding. The analysis had not integrated simultaneous cockpit effects. ^f20261019c1mcas3
- Repetition was dismissed using an assumed response: Boeing considered multiple erroneous activations no worse than one because crews would "return the aircraft to a trimmed state" after each (O6.9-H, p.34). As reconstructed 2019; JATR's report of Boeing's rationale, not JATR endorsement or proof of recoverability throughout either accident. ^f20261019c1mcas4

### Views

- JATR says prioritizing pilot action over hazard elimination or design mitigation was "not in accordance with Boeing’s process instructions for safe design" (F6.1-B, p.31). Its reasoning concerns the order of safeguards, not the absence of any override control. ^v20261019c1mcas1
- Recommendations R2.8–R2.10 call for scientifically supported, failure-specific recognition/reaction assumptions that include surprise and all cockpit effects (pp.14–16). These are recommendations; the 2020 FAA requirements need their own source. ^v20261019c1mcas2
- F2.7-A says a fully informed review would likely have identified "the potential for the stabilizer to overpower the elevator" (pp.13–14). This is the team's counterfactual assessment, not a new measured actuator-authority result. ^v20261019c1mcas3

### Summary and limits

JATR's override-relevant contribution is that available pilot controls were not enough to validate the assumed human mitigation. The analysis had treated recovery as prompt, correct and complete, without a workload assessment encompassing the initiating AOA failure's full effects. A repeated command looked manageable only if crews fully restored trim each time. The review distinguishes a forewarned test pilot from a line crew encountering a surprising event and recommends validating assumptions under realistic conditions. It is a certification-process review, not the final investigation of either accident or a measured accident recovery deadline.
