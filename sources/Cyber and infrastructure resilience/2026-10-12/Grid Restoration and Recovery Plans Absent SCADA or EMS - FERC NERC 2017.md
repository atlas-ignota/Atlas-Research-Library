---
type: source
kind: report
title: "Report on the FERC-NERC-Regional Entity Joint Review of Restoration and Recovery Plans — Further Joint Study Report: Planning Restoration Absent SCADA or EMS (PRASE)"
author: ["Federal Energy Regulatory Commission staff","North American Electric Reliability Corporation staff","Regional Entity staff"]
issued: 2017-06-09
publisher: "Federal Energy Regulatory Commission"
link: "https://www.ferc.gov/sites/default/files/2020-05/06-09-17-FERC-NERC-Report_0.pdf"
accessed: 2026-10-12
tier: 1
areas: ["Cyber and infrastructure resilience"]
topics: ["Critical grid asset selection and restoration targets", "Manual grid operation and restoration"]
found-by: "codex-1"
written-by: "gpt-6; full-text pass by claude-opus-5-5"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# Report on the FERC-NERC-Regional Entity Joint Review of Restoration and Recovery Plans — Further Joint Study Report: Planning Restoration Absent SCADA or EMS (PRASE)

**Provenance.** Follow-up to the 2016 restoration review. Executive Summary, sampling methods, communications/personnel scope, analytical support and training findings read. The indexed official cover supplies the full title; FERC's staff-report index dates release 2017-06-09. Same-work official copies also exist at https://www.ferc.gov/sites/default/files/2020-05/06-09-17-FERC-NERC-Report.pdf and https://www.ferc.gov/sites/default/files/2020-06/06-09-17-FERC-NERC-Report.pdf. Full text: Grid Restoration and Recovery Plans Absent SCADA or EMS - FERC NERC 2017 - Full text.

**Who is behind it.** Joint regulatory/reliability staff working with eight volunteer entities. Staff assessment based on plans, discussions and experience; no independent adversarial trial.

## Facts

- The sample comprised "eight volunteer registered entities" (Executive Summary, p.4). Original methods, 2017-06-09. ^f1
- Participants acknowledged execution would be "more time consuming and more involved" without SCADA/EMS (p.4). Original participant reports, same date; no hours distribution. ^f2
- All participants expected IT teams to "promptly restore SCADA and EMS functionality" while restoring the system (p.34). Original observation, same date. ^f3

## Views

- Joint staff assess participants as capable of executing restoration plans without SCADA/EMS, while recommending better communications, staffing, backup power, analysis and exercises (pp.4–6). Professional judgment; no quantified deadline confidence. ^v1

## Summary

This is directly relevant to manual restoration, but its endpoint and threat assumptions must stay visible. It examines missing SCADA/EMS functionality, not hostile local instrumentation or every programmable restoration component. The later-stage analysis discussion identifies increasing need for online analysis as islands grow and interconnect (pp.33–34).

Library inference: use the report to identify work that a survivability demonstration must execute. A credible scenario would remove normal remote control and document how staff obtain trustworthy measurements, authorize switching, maintain communications and validate synchronisation. If normal systems can be recovered during the exercise, report that recovery as a separate condition.

The report supports the existence of fallback practices and identifies bottlenecks; it does not demonstrate the pitch's promised duration. Measuring delay at each step would make the next assessment more informative than a single preparedness rating. The test should show whether the assumed trusted local functions remain available under the attack model.

## Key numbers

- Eight volunteers (p.4).
- No 72-hour completion target found in this report.

## Methods and limits

Selected plan review and discussions. Absence of SCADA/EMS differs from globally hostile controls; concurrent IT recovery is an important assumption.

## 2026-10-17 — codex-1 — gpt-6

**Provenance.** Re-fetched the official PDF and read printed pp.21–23 and 30–34 (PDF pages one higher). These passages describe the fallback measurement/control functions more precisely. Participant identities are not mapped to these individual practices in the report.

### Facts

- All participants reported specialist field staff for pre-identified synchronization locations; performance of those steps "does not depend on SCADA being available" (p.21). Original 2017 participant/practice report, not a joint-team witnessed physical test. ^f-c1-20261017-1
- Field staff report voltages, equipment damage, relay indications and station battery condition. Plant operators monitor/control island frequency; control-center staff track generator output, capability and reserves (pp.21–22), with "isochronous governor control mode" initially at the blackstart unit (p.22). Original participant descriptions, 2017; functioning local meters, relays and governors remain assumptions. ^f-c1-20261017-2
- Most participants receive PMU data through "a separate system from SCADA or EMS" (p.32). A participant used it to assess the initiating event; another was developing PMU-based state estimation, and another anticipated later-stage monitoring (pp.32–33). Original 2017 reports; existing use, development and anticipated use are distinct. ^f-c1-20261017-3

### Views

- The joint team lists a small tertiary EMS for limited telemetry, an offline model updated from manual data, and an island generation/load/reserve database or laminated spreadsheet among practices to consider (p.34). These are candidate functions, not a validated minimum trusted set or a claim of cyber independence. ^v-c1-20261017-1

**TQ-5 relevance.** This source contains concrete utility fallback practices and separate monitoring paths. It does not establish that the same local devices or communications survive malicious control, nor publish the anonymized participants' complete restoration procedures.

