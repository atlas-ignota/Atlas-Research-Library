---
type: "source"
kind: "report"
title: "Collision Between Vehicle Controlled by Developmental Automated Driving System and Pedestrian, Tempe, Arizona, March 18, 2018"
author: ["National Transportation Safety Board"]
issued: "2019-11-19"
publisher: "National Transportation Safety Board"
link: "https://www.ntsb.gov/investigations/AccidentReports/Reports/HAR1903.pdf"
accessed: "2026-10-19"
tier: 1
areas: ["AI security and control"]
topics: ["Tempe Uber crash, human fallback and legal accountability"]
found-by: "codex-1"
written-by: "gpt-6"
bib: "page"
retracted: false
report-number: "NTSB/HAR-19/03; HWY18MH010; PB2019-101402"
status: "unreviewed"
standing: "noncanonical"
---

# Collision Between Vehicle Controlled by Developmental Automated Driving System and Pedestrian, Tempe, Arizona, March 18, 2018

**Provenance.** Official final report HAR-19/03, investigation HWY18MH010; adopted November 19, 2019. Read the factual chronology, braking design, operator oversight, safety-culture analysis, postcrash changes, testing-policy discussion and conclusions. The downloaded corrected edition says it was reissued June 26, 2020 to correct the title on its bibliographic page. Printed page numbers below come from the actual pages. The event table on pp. 15–16 was checked against rendered PDF pages 27–28. Full text: NTSB Tempe Uber crash - HAR-19-03 - Full text. Follow-up classifications were read separately in the official CAROL records on October 19, 2026.

**Who is behind it.** Independent US transport safety investigator. Volvo, Uber ATG and ADOT participated as investigation parties (Appendix, p. 64); manufacturer simulations are identified below rather than treated as independent crash replications. The report explains that NTSB investigations determine safety causes rather than legal liability. Its findings, proposed safeguards and later implementation judgments have different evidential roles.

## Facts

- The crash occurred March 18, 2018 at 9:58 p.m. mountain standard time, on northbound N. Mill Avenue, Tempe; the developmental ADS was controlling a modified 2017 Volvo XC90: "The ADS was active at the time of the crash" (§1.1, p. 1). The pedestrian was walking a bicycle across the road outside a crosswalk and died. Original investigation of the 2018 event. ^f1
- **First detection to impact was 5.6 seconds:** "the system first detected the pedestrian 5.6 seconds before the crash" (§1.1, p. 1; also §1.5.6.1, p. 16). Initial detection classified her as a vehicle, followed by unknown object and bicycle classifications; the system never correctly classified her as a pedestrian or predicted her crossing path. Original ADS-data analysis, as of the crash; this is detection, not correct recognition or a warning to the driver. ^f2
- **Collision-imminent recognition was 1.2 seconds before impact:** "1.2 seconds before impact" (§1.1, p. 1; §1.5.6.1, p. 17). The required avoidance braking exceeded the ADS design specifications. This final-report endpoint is distinct from its 5.6-second first detection. Original reconstruction of March 18, 2018. ^f3
- Uber's ADS applied a one-second suppression period: "No alert was given to the operator when action suppression was initiated" (§1.5.5.3, p. 13). Uber told investigators this addressed false alarms. If the crash could not be avoided within the system's braking/jerk limits, it would issue an alert and gradually slow, rather than apply maximum braking solely to reduce injury severity (pp. 13–14). Original system-design examination; Uber's rationale is a party statement. ^f4
- The vehicle's factory Volvo forward-collision warning and automatic emergency braking were disabled during Uber autonomous operation: "all the Volvo ADAS components were automatically deactivated" (§1.6.3, p. 22). They were active in manual mode; passive protections remained active. Volvo and ATG cited radar-frequency interference and unresolved priority between competing braking commands. Original investigation, reporting both companies' explanation as of the crash. This is separate from Uber's own suppression/no-mitigation logic. ^f5
- The driver returned her gaze to the road about one second before impact; "the operator initiated a steering maneuver 0.02 seconds before impact" (§1.5.6.2, p. 18). The table records operator braking **0.7 seconds after impact**, at 37 mph (pp. 15–16, time-to-impact row +0.7; exact action: "Vehicle operator brakes."). These table columns and the sign of the time were visually checked. Original ADS/video evidence; do not describe the car as automatically emergency-braking before impact. ^f6
- During the 31.5 minutes the vehicle was moving on public roads, "the operator spent 34 percent of her time gazing down" (§1.5.6.2, p. 18); the denominator excludes 7.5 stopped minutes from the approximately 39-minute road trip. Her last downward glance began six seconds before impact and lasted five seconds. Original camera analysis, March 18, 2018; gaze direction is observed, while the report's video-streaming conclusion also uses phone records. ^f7
- Uber reduced two onboard roles to one in September–October 2017: "ATG consolidated the responsibilities of two vehicle operators into that of a single operator" (§1.8.4, p. 29). The prior passenger tagged events and supplied additional observation; Uber said the HMI tablet simplified tagging and enabled more test vehicles. Original operational record plus company explanation. ^f8
- Uber had no dedicated corporate safety division/sole-purpose safety manager and no formal safety plan (§1.8.2, pp. 26–27: "did not have a formal safety plan"). Supervisors described infrequent camera review, typically following a reported infraction; investigators found no evidence of a precrash review of this driver's recordings (§1.8.2, p. 28). Original investigation of arrangements at the crash date. ^f9
- Uber stopped public-road ADS testing across its centers on March 19, 2018; Arizona's governor directed suspension on March 26 (§1.9, p. 29: "8 days after the crash"). Testing restarted in Pittsburgh on December 20, 2018, initially on a one-mile loop with a 25 mph maximum. Original reconstruction; separate company pause, state action and resumption milestones. ^f10
- At resumption, "the Volvo forward collision mitigation ADAS remains active during ATG ADS operation" (§1.9.1.1, p. 30). Uber changed radar frequencies and braking-command arbitration, removed action suppression and allowed mitigation braking (p. 30), restored two operators and added real-time attention monitoring (p. 31). These are report-documented postcrash changes through 2019, not proof of their long-term effectiveness. ^f11
- Volvo simulated 20 pedestrian trajectories, assuming ideal sensors and constant linear movement; "avoid a collision with the pedestrian in 17 out of 20 variations" (§1.6.2.2, pp. 21–22). In the remaining three, modeled impact speed was below 10 mph. This is Volvo's counterfactual simulation reported by NTSB, not 20 field trials or a measured probability that the disabled system would have saved this particular life. ^f12
- Pennsylvania task-force members told NTSB that "the circumstances of the Tempe crash" significantly influenced their July 2018 testing guidance (§2.3.4.2, p. 53). NTSB also reported that the application process was "voluntary" but that all six developers then testing had obtained authorization (§2.3.4.2, p. 54). Original interviews; see [[PennDOT Automated Vehicle Testing Guidance - July 2018]] for the instrument itself. ^f13
- Arizona's March 1, 2018 executive order predated the crash. At the report date, the state still lacked a safety-focused approval process for testing with an onboard operator; "Arizona has not made any changes to the requirements for ADS testing" (§2.3.4.3, p. 54). NTSB's historical assessment is limited to 2019; [[Arizona autonomous vehicle law - HB2813 2021 and current provisions]] records later law separately. ^f14

## Views

- **Probable cause and contributors.** NTSB identifies the driver's failure to monitor because of cell-phone visual distraction as probable cause. It attributes contributing Uber risk-assessment, operator-oversight and automation-complacency deficiencies to "its inadequate safety culture"; pedestrian impairment/crossing behavior and ADOT's insufficient testing oversight were further contributors (§3.2, p. 59). This is the Board's safety determination, not a criminal verdict. ^v1
- **Redundancy.** NTSB finds that removing the full Volvo warning/braking capability removed a layer of safety, and that eliminating the second operator both increased the remaining operator's demands and reduced redundancy (findings 7, 12–13, pp. 57–58). Its finding says an attentive operator "would likely have had sufficient time" to avoid or mitigate the crash (finding 9, p. 57); the counterfactual is qualified, not certain. ^v2
- **Human oversight.** NTSB attributes the prolonged visual distraction to a typical effect of automation complacency and finds Uber failed to recognize and counter this risk (findings 10–11, pp. 57–58). The report treats inattention as an anticipated system-design and management risk, while also assessing the operator's conduct. ^v3
- **Federal recommendations, rather than rules adopted by this report.** H-19-47 calls on NHTSA to require pretesting safety self-assessments; H-19-48 calls for their ongoing evaluation, including appropriate operator-engagement safeguards (§4, p. 60). NTSB reasons that voluntary, unevaluated submissions did not supply a uniform minimum assessment (§2.3.2, pp. 49–51). ^v4
- **State and association recommendations.** H-19-49 asks Arizona for risk-management applications addressing crashes and operator inattentiveness; H-19-50 for an expert review group before permission; H-19-51 asks AAMVA to inform and encourage states on those measures (§4, p. 60). These recommendations do not themselves establish a permit duty. ^v5
- **Developer recommendation.** H-19-52 asks Uber ATG to complete a safety management system covering safety policy, risk management, assurance and promotion (§4, p. 60). The report calls the changes a beginning; it does not claim full implementation as of November 2019. ^v6

## Recommendation status checked October 19, 2026

Primary source: official [CAROL H-19-047](https://data.ntsb.gov/carol-main-public/sr-details/H-19-047) through H-19-052, read via public `api/Query/GetSrRecord/<identifier>` responses. Each response supplies a status code and its own lookup dictionary; the labels below are decoded from that dictionary. These are current database classifications observed on this date, rather than an assertion of independently measured safety outcomes.

- [H-19-47](https://data.ntsb.gov/carol-main-public/api/Query/GetSrRecord/H-19-047) and [H-19-48](https://data.ntsb.gov/carol-main-public/api/Query/GetSrRecord/H-19-048), NHTSA: "Open - Unacceptable Response" (Status lookup, value 15; DateClosed null). The July 31, 2020 NTSB correspondence says AV TEST provided voluntary sharing without agency evaluation and did not meet these recommendations' goals. Original official status/correspondence, read October 19, 2026. ^f15
- [H-19-49](https://data.ntsb.gov/carol-main-public/api/Query/GetSrRecord/H-19-049) and [H-19-50](https://data.ntsb.gov/carol-main-public/api/Query/GetSrRecord/H-19-050), Arizona: "Open - Await Response" (Status lookup, value 11; DateClosed null). This is the database's recorded recommendation status; it does not establish that Arizona passed no later AV laws. Original official records, read October 19, 2026. ^f16
- [H-19-51](https://data.ntsb.gov/carol-main-public/api/Query/GetSrRecord/H-19-051), AAMVA: "Closed - Acceptable Action" (Status lookup, value 2), closed December 15, 2020 (DateClosed and same-date NTSB correspondence). Closure credits dissemination in the March 2020 MOVE magazine, not verified adoption by every state. Original agency record. ^f17
- [H-19-52](https://data.ntsb.gov/carol-main-public/api/Query/GetSrRecord/H-19-052), recipient now Aurora (formerly Uber Technologies): "Closed - Exceeds Recommended Action" (Status lookup, value 1), closed **April 26, 2021** (DateClosed and correspondence 114966). The NTSB letter credits Uber's four-element SMS put into practice, a company-wide safety-case framework and external safety advocacy, and urges integration into Aurora. This is NTSB's implementation judgment. ^f18
- **Date discrepancy:** the [NTSB advocacy summary](https://www.ntsb.gov/Advocacy/safetyissues/pages/vehicle-automations-investigative-outcomes.aspx), marked updated December 4, 2024, says H-19-52 "was closed on 4/26/2024". CAROL's closure field, April 26, 2021 correspondence, and an April 10, 2026 NTSB correspondence entry explicitly saying "In 2021" agree on 2021. Use 2021; the discrepancy is retained rather than silently harmonized. ^f19

## Summary

The investigation reconstructs a failure of several safeguards around a developmental autonomous-driving system. Radar first detected the crossing pedestrian 5.6 seconds before impact. Changing classifications discarded tracking history and yielded incorrect path predictions. The system recognized imminent collision 1.2 seconds before impact, triggered its one-second action suppression and did not apply maximum braking simply to mitigate an unavoidable collision. This was distinct from the separate decision to disable Volvo's factory warning and emergency braking whenever Uber's system controlled the car.

Uber relied on an attentive onboard operator to identify danger and intervene. It had consolidated two roles into one, did not routinely use its inward camera to check compliance, and lacked important safety-management structures. The driver was visually distracted and responded too late. The Board's probable-cause statement names her failure to monitor; its contributing findings address company safety culture and state oversight alongside pedestrian behavior. Safety findings should not be substituted for the later criminal disposition.

The report documents restored braking redundancy, two operators, attention monitoring and organizational changes when Uber resumed Pittsburgh testing. It supports stronger advance assessment and oversight, with six recommendations to NHTSA, Arizona, AAMVA and Uber. Later CAROL records show two closures with different bases and four open recommendations. In particular, a voluntary transparency initiative is not equivalent to NHTSA mandating and evaluating a safety plan. Neither a favorable closure label nor the report's counterfactual simulations quantify subsequent crash-risk reduction.

## Key numbers

- First detection: 5.6 seconds before impact; collision-imminent recognition: 1.2 seconds (§1.1, p. 1; §1.5.6.1, pp. 16–17).
- Action suppression: one second, initially without an alert (§1.5.5.3, p. 13).
- Human steering: 0.02 seconds before impact; human braking: 0.7 seconds after impact (table, p. 16; rendered row alignment checked).
- Downward gaze: 34% of 31.5 moving minutes (§1.5.6.2, p. 18).
- Volvo simulation: 17/20 trajectories avoid collision; three retain impact below 10 mph (§1.6.2.2, pp. 21–22).

## Methods and limits

ADS logs, Volvo modules, fleet video, phone records, training/policy records, interviews, site visibility work, police braking/friction tests and manufacturer simulations. NTSB checked overlapping vehicle-dynamics records for consistency (§1.6.2.1, p. 21). Data show detection and action timing, not a generic human takeover-time distribution. Counterfactual simulation assumptions and developer participation limit independent conclusions; the weak forward-camera picture was not the same as the driver's actual view (§1.5.6.2, p. 17). Policy descriptions are historical to 2019 unless explicitly dated as later CAROL checks. The six CAROL JSON snapshots and two rendered table pages are retained in the run working folder named in the lane log.
