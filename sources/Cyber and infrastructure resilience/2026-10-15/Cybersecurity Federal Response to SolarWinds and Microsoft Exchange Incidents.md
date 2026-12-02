---
type: source
kind: report
title: "Cybersecurity: Federal Response to SolarWinds and Microsoft Exchange Incidents"
author: ["United States Government Accountability Office"]
issued: 2022-01-13
publisher: "United States Government Accountability Office"
link: "https://www.gao.gov/assets/gao-22-104746.pdf"
report-number: "GAO-22-104746"
accessed: 2026-10-15
tier: 1
areas: ["Cyber and infrastructure resilience"]
topics: ["Rapid software dependency assessment and incident scoping"]
found-by: "codex-1"
written-by: "gpt-6"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# Cybersecurity: Federal Response to SolarWinds and Microsoft Exchange Incidents

**Provenance.** Federal performance audit; read methods, federal response reporting, after-action findings and SolarWinds chronology. Found via targeted GAO searches and the CSRB citation. Full text: Cybersecurity Federal Response to SolarWinds and Microsoft Exchange Incidents - Full text.

**Who is behind it.** Congressional audit institution, independently reviewing agencies. Technical event descriptions use agency/vendor evidence; response counts rely substantially on agency self-reporting. GAO audited January 2021–January 2022 under government auditing standards (pp. 2–4).

## Facts
- Six of 23 civilian reporting agencies could not maintain enough telemetry "to effectively determine what actions had occurred on their networks" (p. 28, Telemetry information). As of audit reporting in 2021, published January 2022; original GAO aggregation of agency self-reports for SolarWinds. This is a limit on knowing scope, not a measured completion duration. ^f1
- Eight of 12 agencies providing after-action information said "gaps in network and log coverage prevented them from quickly responding"; five needed new tools or configuration changes (p. 35). As of the audit; original aggregation spanning SolarWinds and Exchange, not SolarWinds-only denominators. ^f2
- "In June 2021" CISA still had required SolarWinds response actions outstanding at several agencies (p. 29). As of June 2021; repeats CISA's report to GAO. About six months after disclosure, this measures ongoing response/eviction, not six months to inventory Orion. ^f3
- In August 2021, four agencies reported pre-eviction completed and eviction either completed or planned with deviations; another four reported only pre-eviction and were not required to do later sections (pp. 29–30). The report preserves "completed or planned to complete" (p. 30); original agency reporting, not a clean all-agencies eradication count. ^f4

## Views
- Agency officials attribute faster scale identification to private-sector information sharing, while log retention and sharing restrictions impeded investigation (pp. 33–35). Attributions are retrospective and unquantified. GAO does not establish an SBOM-mediated speed improvement. ^v1

## Summary
The audit is stronger on evidentiary limits than on a time-to-inventory distribution. It distinguishes a broad population that received trojanized Orion updates from the smaller subset selected for further exploitation. Merely identifying installed Orion or the tainted update cannot reconstruct credentials, cloud access and later persistence.

The six agencies lacking enough telemetry could not reliably determine historical activity, even after extensive response. In the separate after-action subset, most reporting agencies identified network/log coverage gaps. Those figures have different populations and should not be combined. June and August milestones show long-running response and conditional eviction processes, rather than dates at which every compromised asset was known. The dissolution of the unified response group in April likewise did not mean all agencies had finished.

For a complete-scope claim, the case supports asking what evidence could reveal second-stage effects and what historical evidence has already been lost. An inventory can answer where software was installed; absent logs can make the subsequent compromise boundary unknowable from available evidence. This is an inference from the audit, not an evaluated new intervention.

## Key numbers
- 23 civilian agencies in emergency-directive reporting; 6 unable to determine historical activity adequately (pp. 27–28; f1).
- 12 after-action contributors; 8 cite coverage gaps; 5 need tooling/configuration changes across the two incidents (pp. 33–35; f2).
- Required SolarWinds response still ongoing June/August 2021 (pp. 29–30; f3–f4).

## Methods and limits
Agency interviews, directives, self-reported incident data and after-action records. Only 12 of 24 major agencies provided completed after-action reports (p. 33 n.64); DOD is excluded from the 23-agency CISA reporting cohort (p. 27 n.51). No per-agency discovery completion timestamps, residual miss rates, inventory coverage comparison or quantified SBOM effect.

## 2026-10-15 — codex-1 — gpt-6 — emergency-directive outcomes

**Provenance.** Re-read the retained full text, printed pp. 16 and 26–35, specifically distinguishing agency reporting from device counts, historical deadlines and final eviction. Existing topics are preserved.

### Facts
- All 23 civilian CFO Act agencies reported initial Exchange forensic triage and either patched affected servers or disconnected them; the text says "all 23 agencies" (pp. 28–29). As of the 2021 audit reporting, published January 2022; original GAO aggregation of self-reports plus CISA confirmation. No action-date distribution or patch/disconnect device split is disclosed. ^f5
- "None of the 24 agencies" reported a major incident for the Exchange vulnerabilities, whereas five reported SolarWinds as a major incident (p. 29). As of audit reporting; original GAO aggregation under the major-incident reporting definition. This is not proof of zero Exchange compromises or exactly five total SolarWinds victims. ^f6
- For SolarWinds, five of the 23 civilian agencies reported anomalous activity and 18 reported forensic analysis (pp. 27–28; "Eighteen agencies"). Original self-reported audit counts; five did not answer the forensic-analysis item. The six agencies without adequate telemetry remain a separate finding, not a residual-infection rate. ^f7
- An NSC official told GAO "nine federal agencies" had been compromised by SolarWinds (p. 16). As of GAO's 2021 work; repeats the named institutional source. This overall campaign estimate is distinct from five major-incident declarations, five anomalous-activity reports and August's conditional eviction reports. ^f8

### Views and interpretation
- The August four-agency statement in f4 combines completed eviction with plans to complete and deviations. Neither its wording nor June's outstanding-response finding yields an exact number late against the July 16 deadline. GAO's data support broad initial action, followed by prolonged conditional response; they do not establish a verified government-wide clean endpoint. This is this lane's inference from the cited reporting language. ^v2

### Outcome synthesis and limits
The strongest Exchange agency numerator is 23/23 in the civilian CFO Act cohort, for reported initial triage plus patch-or-disconnect action. It is not a census of all FCEB agencies, proof that every deadline was met, or a physical-device total. For SolarWinds, the audit's early reporting and August eviction states leave actual completed rebuilds/replacements and post-eviction detections uncounted. A campaign victim count cannot be subtracted from a later declaration count to calculate undetected residual compromises. CISA's separate 72-hour agency claim and DHS's August 99% instance metric use different populations. See [[DHS FY2021-2023 Annual Performance Report - emergency directive outcomes]], [[CISA 2020 Year in Review - SolarWinds disconnection within 72 hours]], and [[CISA ED 21-01 - deadlines extensions and closure]].
