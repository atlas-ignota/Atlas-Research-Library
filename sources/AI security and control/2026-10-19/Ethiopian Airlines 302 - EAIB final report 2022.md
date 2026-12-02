---
type: "source"
kind: "report"
title: "Investigation Report on Accident to the B737-MAX8 Reg. ET-AVJ Operated by Ethiopian Airlines, 10 March, 2019"
author: ["Aircraft Accident Investigation Bureau of Ethiopia"]
issued: "2022-12-23"
publisher: "Federal Democratic Republic of Ethiopia, Ministry of Transport and Logistics"
link: "https://bea.aero/fileadmin/user_upload/ET_302__B737-8MAX_ACCIDENT_FINAL_REPORT.pdf"
report-number: "AI-01/19"
accessed: "2026-10-19"
tier: 1
areas: ["AI security and control"]
topics: ["737 MAX MCAS override and recovery evidence"]
found-by: "codex-1"
written-by: "gpt-6"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Investigation Report on Accident to the B737-MAX8 Reg. ET-AVJ Operated by Ethiopian Airlines, 10 March, 2019

**Provenance.** Ethiopian occurrence-state final investigation, read in the BEA-hosted copy: chronology pp.20–30, system description pp.70–71, recorder reconstruction pp.91–92, simulation limitation p.114, final findings/causation pp.254–256. Ethiopian Airlines 302 - EAIB final report 2022 - Full text. Its findings must be read with [[ET302 - US comments on draft final report 2022]], [[ET302 - NTSB response to final report 2023]] and [[ET302 - BEA comments on the final report]].

**Who is behind it.** EAIB is responsible to Ethiopia's transport ministry and conducted the Annex 13 occurrence-state investigation. BEA read the damaged recorders; NTSB and technical advisers participated. EAIB has primary access to the accident record, while its conclusions about crew contribution, the sensor's failure mechanism and recoverability are explicitly disputed by participating authorities. Its own foreword defines prevention, rather than blame, as the purpose.

## Facts

- Aft-column cutout was inhibited, "allowing Airplane nose-down stabilizer motion with Airplane nose-up column input" (p.70). Electric trim nevertheless "would immediately override any MCAS command" (p.71); persistent erroneous AOA could trigger another command after a five-second reset (p.70). As reconstructed December 2022; original investigation description of the installed system, corroborating KNKT. ^f1
- Pedestal cutout removes motor power: "neither main electric trim nor automatic trim can move the stabilizer" (p.71). As reconstructed December 2022; original system description. Disabling MCAS also removed electric trim assistance. ^f2
- Timing is inferred: "No discrete parameter records the positions of the stab trim cutout switches" (p.91), and "No discrete parameter records the MCAS activation" (p.92). The report reconstructs them from trim commands/motion, aircraft configuration and timing. As of its analysis; original methodological disclosure. ^f3
- First MCAS activation began "At 5:40:00" and lasted nine seconds (p.25). Pilot electric counter-trim began at 05:40:14; a second MCAS input began 05:40:22, interrupted by electric trim starting 05:40:28 (p.26). Original FDR/CVR reconstruction, March 10, 2019 UTC. ^f4
- At approximately 05:40:38 switches "were most likely put in the cut-out position" (p.26). A third nose-down command at 05:40:43 had "no corresponding motion of the stabilizer" (p.27). Original reconstructed sequence; the lack of motion demonstrates cutout prevented that command from moving the stabilizer, not that trim was restored to neutral. ^f5
- Manual effort proved difficult: the FO said "It is not working" at 05:41:56 (p.28). Original CVR statement; this is evidence of reported difficulty, not proof of mechanical trim failure or a measured force value. ^f6
- At 05:43:11, recorded electric-trim inputs confirmed switches "had been restored to the normal position" (p.30). Fourth MCAS activation occurred 05:43:21; vertical speed became negative three seconds later and the final descent developed (p.30). Original reconstructed sequence, separate from initial activation and cutout. ^f7
- "Both recorders stopped recording at around 05 h 43 min 44 s" (p.30). Original recorder endpoint. Derived intervals: first activation to approximate cutout **38 seconds**; first to fourth activation **3m21s**; fourth to recording end **23 seconds**; first to recording end **3m44s**. These arithmetic differences are not verified continuous recovery opportunities, exact impact times, or a single precisely identified loss-of-control instant. ^f8
- EAIB acknowledges both the November 6, 2018 Boeing bulletin and November 7 FAA AD "were incorporated in the Ethiopian airlines FCOM and AFM" (finding 80, p.254). Original investigation finding about prior dissemination. It disputes their adequacy; it does not find that no post-Lion-Air cutout instruction existed. ^f9
- Its CAE simulator limitation is explicit: control-column fidelity did not extend to the manual trim wheel, with "differences between Level D simulators and the actual Airplane" affecting feel (p.114). As tested July 2019 and reported December 2022; original methodological limit, relevant to interpreting manual-trim recovery experiments. ^f10

## Views

- EAIB's probable cause is "Repetitive and uncommanded airplane-nose-down inputs from the MCAS due to erroneous AOA input" and what it calls an "unrecoverable activation system" (p.255). These are the lead investigator's conclusions, not undisputed engineering facts: BEA/NTSB agree MCAS contributed but dispute the exclusion of crew performance and the broad unrecoverability framing. ^v1
- EAIB lists single-sensor dependence, inadequate assessment of combined alerts/cumulative effects, absent AOA DISAGREE, inadequate training and inadequate information/procedure support among contributing factors (pp.255–256). It recommends design and training changes to account for combined cockpit effects (p.256). These findings/recommendations are distinct from the FAA's already-adopted 2020 remedies. ^v2

## Summary

The report attributes the accident primarily to repetitive erroneous MCAS inputs and shortcomings in the system's design, warnings, assessment and training. Its own factual sequence supplies a more specific account of override than the phrase unrecoverable alone. The crew applied cutout, and a subsequent automatic command produced no stabilizer movement. The aircraft remained mistrimmed, manual trimming was reported difficult, electrical trim was re-enabled, and another MCAS command preceded the final rapid descent.

Several distinctions matter for later use. Column pullback, electric trim and pedestal cutout were different control channels. Cutout stopped the motor but did not restore stabilizer position, and it also disabled electric trim. Recorded MCAS and switch timestamps are reconstructed from other parameters rather than directly recorded switch-state channels. The interval from first activation to recording end was three minutes forty-four seconds, while the last activation preceded recording end by twenty-three seconds. Neither difference is an experimentally established opportunity to recover throughout that interval.

EAIB acknowledges the post-Lion-Air bulletin and AD were incorporated into airline manuals, while criticizing their adequacy. NTSB and BEA dispute the report's treatment of crew actions, thrust management, information dissemination and portions of the causal narrative. NTSB separately contests the final report's electrical-failure explanation for erroneous AOA. Those disagreements are recorded in companion notes rather than blended into a consensus finding. Simulator-derived claims also need care because EAIB itself identifies manual-trim-wheel fidelity limitations.

## Key numbers

- First MCAS 05:40:00; approximate cutout 05:40:38; fourth activation 05:43:21; recorder end about 05:43:44 UTC (pp.25–30).
- Derived intervals: 38s / 3m21s / 23s / 3m44s with the endpoints defined in ^f8.

## Methods and limits

Recorder/ATC reconstruction, physical and maintenance evidence, interviews, engineering and simulator work. This note does not assume the report's causal claims are universally accepted, infer an exact impact timestamp from recorder cessation, or use a flattened table for force values. The current BEA/NTSB comments are necessary because the final report's links did not reproduce their latest requested comments.
