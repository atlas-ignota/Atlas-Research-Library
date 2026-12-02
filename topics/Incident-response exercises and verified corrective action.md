---
type: topic
title: "Incident-response exercises and verified corrective action"
areas: ["AI security and control", "Cyber and infrastructure resilience"]
updated: 2026-11-05
written-by: "gpt-6"
organized-by: "codex-2"
status: unreviewed
standing: noncanonical
---

# Incident-response exercises and verified corrective action

**Scope.** What operational rehearsals test, what participants report, whether corrective actions are completed and checked, and whether rehearsed changes transfer to actual events. Neighbours: [[Maintaining readiness for rare incident response]], [[Rogue AI incident response planning]] and [[Safety investigation recommendations and verified follow-through]].

**Read this first.** This organizes library source notes. Their reading scope, edition, attribution and verification limits apply; this organizer did not reread the underlying publications or reproduce their results.

## Overview

- **Live power drills can expose gaps despite successful startup.** Hill AFB reports missing backup coverage; Fort Knox reports a seven-minute initial restart followed by a five-minute single-plant interruption. Neither account supplies a verified ledger closing all earlier faults or independently measured mission continuity. [Hill AFB 2024 f1-f2, v1](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-27/Resilience%20exercise%20tests%20base%20readiness%20without%20power.md); [Pilgrim 2022 f1-f3, v2](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-28/Fort%20Knox%20touts%20most%20successful%20energy%20resilience%20exercise%20to%20date.md)

- **Treasury OIG's later observed TCS exercise supplies follow-through after the 2005 failure.** Management's September 2006 deadline was a commitment; the January 2007 observation verifies service transfer and all five earlier corrections, while recording new deficiencies. The two reports describe different evidence stages. [Treasury OIG-06-001 f1-f4](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-21/Treasury%20TCS%20Disaster%20Recovery%20Exercise%20-%20Aborted%20Failover%20and%20Planned%20Retest%20(2005).md), [Treasury OIG 2007 f1-f3](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-21/Treasury%20TCS%20Disaster%20Recovery%20-%20OIG-07-041.md)

- **GAO validated 42 of Cyber Storm I's 66 distinct corrective activities as complete by June 2008; one additional activity was reported complete without sufficient validation, 16 were ongoing and seven planned.** [Critical Infrastructure Protection: DHS Needs to Fully Address Lessons Learned from Its First Cyber Storm Exercise f2](../sources/AI%20security%20and%20control/2026-10-17/Cyber%20Storm%20corrective%20actions%20and%20verified%20follow-through%20-%20GAO%202008.md)

- **Cyber Europe 2024 reports 92% of responding players felt readiness improved, with findings based on data from at least 64% of players; this is sponsor-collected feedback rather than a 92% operational pass rate.** [Cyber Europe 2024: after action report. f2](../sources/AI%20security%20and%20control/2026-10-17/Cyber%20Europe%202024%20after-action%20evidence%20and%20follow-through%20limits.md) The UK implementation account separately distinguishes a delivered assurance pilot and initial PEGASUS findings from a still-future final report. [UK Resilience Action Plan f1-f2](../sources/Cyber%20and%20infrastructure%20resilience/2026-11-04/UK%20Resilience%20Action%20Plan%20-%20Delivery%20Claims%20and%20Assurance%20Gaps.md)

- **FIA reports 21 exchanges/clearinghouses and 44 FCMs in its October 2024 disaster-recovery test; market-level script completion ranged from 50% to 100%, a rehearsal endpoint.** [2024 FIA Industry-Wide Disaster Recovery Test: Summary Report f1](../sources/AI%20security%20and%20control/2026-10-17/FIA%202024%20disaster%20recovery%20test%20-%20Results%20and%20discovered%20faults.md)

- **A hospital case-report abstract reports evacuation of 947 patients from three hospitals during Hurricane Irene without resulting deaths or serious injuries; the full methods were unavailable.** [A Hospital System’s Response To A Hurricane Offers Lessons, Including The Need For Mandatory Interfacility Drills f1](../sources/AI%20security%20and%20control/2026-10-17/Hospital%20evacuation%20after%20rehearsal%20-%20Verni%202012.md)

## Facts

### Exercised logistics and corrective-action closure

- Arizona's January 2021 vaccination plan reports a full-scale exercise complementing Crimson Contagion that received a stockpile push package and delivered assets to county partners within 24 hours; no exact exercise date or lesson-closure ledger is supplied. [Arizona COVID-19 Vaccination Plan, 3rd Edition f1](../sources/AI%20security%20and%20control/2026-10-17/Arizona%20Crimson%20follow-up%20exercise%20-%20vaccination%20plan%20January%202021.md)

### Production experiments, exposure limits and transfer

- **Fort Knox's faster startup did not make its whole exercise interruption-free.** Pilgrim's April 14, 2022 Army article reports seven minutes from grid disconnection to installation-wide power on April 13, against an earlier best over twelve minutes. Earlier automatic-start failures are described, but no fault-by-fault remediation/retest ledger is supplied. During approximately eight hours islanded, one plant went offline for about five minutes at 10:30, with other plants unaffected; Ward's bird-or-squirrel cause remains an attributed operator explanation. The trial used natural gas/diesel and excluded solar. These operator/public-affairs timings do not measure uninterrupted mission service or recovery under compromised local controls. [Pilgrim 2022 f1-f4; Methods](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-28/Fort%20Knox%20touts%20most%20successful%20energy%20resilience%20exercise%20to%20date.md)

- The Air Force's November 7, 2024 Hill AFB account reports intentionally disconnecting commercial electricity for ten hours. Energy manager Nick King says Civil Engineer Group generators functioned as expected, but the exercise exposed circuits without assumed backup and other generators needing attention. This institutional participant report supplies neither the exact exercise date, a complete asset/load denominator nor a later verified repair/retest; ten hours is the disconnection duration, not restoration latency. [Hill AFB 2024 f1-f2; Methods](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-27/Resilience%20exercise%20tests%20base%20readiness%20without%20power.md)

- Netflix's 2019 production-chaos paper limits concurrent regional experiments to 5% of total traffic, with business-hour scheduling and automatic impact stops; these are programme safeguards rather than a demonstrated general incident-risk reduction. [Automating Chaos Experiments in Production f2](../sources/AI%20security%20and%20control/2026-10-17/Automating%20Chaos%20Experiments%20in%20Production%20-%20Netflix%202019.md)

- Netflix's 2016 chaos-engineering account says regional exercises redirect real client requests but do not actually take an entire AWS region offline; real production traffic effects and simulated infrastructure loss are separate. [Chaos Engineering f2](../sources/AI%20security%20and%20control/2026-10-17/Chaos%20Engineering%20-%20Basiri%20et%20al%202016.md)

- Netflix's September 2015 account reports injecting 30 ms cache latency into half of Subscriber traffic and says subsequent experiments verified improvements; this is a company-reported experiment and follow-up, not an identified causal effect on later incident recovery. [Chaos Engineering Upgraded f2](../sources/AI%20security%20and%20control/2026-10-17/Chaos%20Engineering%20Upgraded%20-%20Netflix%20regional%20failover%20and%20a%20real%20outage.md)

- Netflix's 2011 Simian Army post describes Chaos Monkey randomly disabling production instances during business hours while engineers monitor. This is the company's contemporary account of an operating fault-injection practice, with those exposure limits, rather than measured defect yield or demonstrated improvement in later outages [Izrailevsky 2011 f1](../sources/AI%20security%20and%20control/2026-10-17/The%20Netflix%20Simian%20Army.md).

### Training endpoints and exercise-running time

- AWS's July 2025 Fault Injection Service GameDay account reports a mean 2.7-point rise in operators' subjective confidence on a 1–10 before/after scale; the exercises used pre-production and do not measure real-incident recovery improvement. [Learn from AWS Fault Injection Service team’s approach to Game Days f2](../sources/AI%20security%20and%20control/2026-10-17/AWS%20FIS%20game%20days%20-%20Preproduction%20training%20and%20confidence%20scores.md)

### Closure documentation and sustained preparedness differ

- DHS OIG found adequate initial closure documentation for all 11 judgmentally selected pandemic-planning recommendations, but ineffective corrective work for three; this is a selected audit follow-up, not an exercise-lesson failure rate. [Ineffective Implementation of Corrective Actions Diminishes DHS' Oversight of Its Pandemic Planning f3](../sources/AI%20security%20and%20control/2026-10-17/Closed%20pandemic%20recommendations%20rechecked%20-%20DHS%20OIG%202020.md)

- The January 23, 2020 Pandemic Flu Readiness Board minutes record that communications staff still needed a contact list before completing strategy distribution. A next-meeting completion request is an outstanding action, rather than evidence that the guidance had reached recipients or been exercised. [Pandemic Flu Readiness Board 2020 f3](../sources/AI%20security%20and%20control/2026-10-17/PFRB%20minutes%20-%2023%20January%202020%20INQ000131543.md).
- The Pandemic Flu Readiness Board's November 2018 progress paper lists surge/triage among completed or mainstreamed workstreams while NHS England was still incorporating the briefing into service guidance. Its status label therefore records a stage of program delivery rather than tested response capability. [Pandemic Flu Readiness Board 2018 f1](../sources/AI%20security%20and%20control/2026-10-17/PFRB%20work%20programme%20forward%20look%20-%20November%202018.md).
- Sturgeon's 2023 witness statement says 14 of 22 Cygnus recommendations were considered complete for Scottish Government interests before the pandemic. This retrospective government account records its completion judgment, rather than supplying the underlying tracker or evidence that the associated emergency capabilities had been tested. [Sturgeon 2023 f1](../sources/AI%20security%20and%20control/2026-10-17/Scotland%20Cygnus%20completion%20evidence%20-%20Sturgeon%20INQ000182606.md).
- The June 2023 Inquiry hearing reads June 2019 papers listing legislation, care guidance, communications, Scottish preparedness and UK strategy review as outstanding work. Those contemporaneous rows lack individual lesson numbers and closure dates; later retrospective completion claims require their own evidence. [UK Covid-19 Inquiry 2023 f4](../sources/AI%20security%20and%20control/2026-10-17/Scotland%20pandemic%20readiness%20workstreams%20-%2028%20June%202023%20hearing.md).

### Exercise editions, disclosure and evaluable evidence differ

- The Crimson Contagion final AAR cover dates the edition to January 2020, distinct from the earlier October 2019 draft; this note records edition and release provenance rather than restricted substantive findings. [Crimson Contagion 2019 Functional Exercise After-Action Report f1](../sources/AI%20security%20and%20control/2026-10-17/Crimson%20Contagion%20final%20AAR%20-%20January%202020%20release%20record.md)

- The Information Commissioner's June 17, 2021 decision upheld withholding PHE's Cygnus implementation records and required no further action. This is a documented barrier to inspecting follow-through under that request, assessed against its circumstances rather than a permanent prohibition on later disclosure. [ICO 2021 f4](../sources/AI%20security%20and%20control/2026-10-17/PHE%20Cygnus%20implementation%20records%20withheld%20-%20ICO%20IC-55785-Q0Y1.md).

### Self-reported readiness and observed incident performance differ

- Cyber Europe 2024 reports 92% of responding players felt readiness improved, with findings based on data from at least 64% of players; this is sponsor-collected feedback rather than a 92% operational pass rate. [Cyber Europe 2024: after action report. f2](../sources/AI%20security%20and%20control/2026-10-17/Cyber%20Europe%202024%20after-action%20evidence%20and%20follow-through%20limits.md)

- DORA's 2019 survey reports only 40% conducting production-infrastructure recovery tests at least annually; the almost-1,000-person survey and performance associations do not establish a causal rehearsal benefit. [2019 Accelerate State of DevOps Report f2](../sources/AI%20security%20and%20control/2026-10-17/DORA%202019%20-%20Production%20recovery%20tests%20and%20performance%20associations.md)

- Agboola and colleagues' abstract reports better scored tabletop performance among hospitals with more exercises in the preceding three years. The comparison was observational, not randomized, and measured exercise performance; the accessible abstract supplied neither sample/effect size nor actual-incident transfer evidence. [Agboola et al. 2013 f2](../sources/AI%20security%20and%20control/2026-10-17/Prior%20exercises%20and%20observed%20tabletop%20performance%20-%20Agboola%202013.md).

### Participation and response-chain coverage

- The Cabinet Office's 2026 implementation account says PEGASUS ran three core days and its final post-exercise report was still aimed for winter 2026. A December 2025 assurance pilot precedes the full programme; a delivered pilot and initial findings are separate from a published independent assurance result. [UK Resilience Action Plan f1-f2](../sources/Cyber%20and%20infrastructure%20resilience/2026-11-04/UK%20Resilience%20Action%20Plan%20-%20Delivery%20Claims%20and%20Assurance%20Gaps.md)

- CISA reports about 210 organizations and more than 2,000 players and observers in Cyber Storm 2020; these participation counts do not establish readiness or incident-response effectiveness. [Cyber Storm 2020 After-Action Report f2](../sources/AI%20security%20and%20control/2026-10-17/Cyber%20Storm%202020%20public%20after-action%20evaluation.md)

- Smeets reports that Locked Shields' strategic and technical tracks could interact without being fully dependent on one another. His qualitative case study uses exercise reports and interviews across nine editions; it does not verify subsequent real-operation outcomes or quantify transferable learning. [Smeets 2022 f3](../sources/AI%20security%20and%20control/2026-10-17/Locked%20Shields%20learning%20opportunities%20and%20limits%20-%20Smeets%202022.md).

- Ohio’s December 2016 water/wastewater exercise had eighty day-one participants in presentations and a tabletop. It identified radio/staff-access dependencies and planned action tracking, including a one-year backup-power-contact task. Participation and proposed follow-up supply neither operational restoration tests nor completed corrective-action evidence. [Ohio exercise 2017 f1-f3](../sources/Cyber%20and%20infrastructure%20resilience/2026-11-05/Ohio%20Water%20Exercise%20-%20Tabletop%20Gaps%20and%20Unverified%20Improvements.md)

### Validated corrective work and administrative closure differ

- Treasury OIG verified three earlier BEPMIS recommendations during the April 3, 2008 exercise, including successful connections by two remote users. The main restoration used prepared unencrypted tapes; encrypted production-backup recovery failed, and management promised a September 24 retest. Verified dependency corrections therefore coexist with an uncompleted recovery objective; OIG's acceptance of the plan is not a later successful test. [Treasury OIG 2008 f1-f4, v1](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-21/BEP%20BEPMIS%20Disaster%20Recovery%20Exercise%20Was%20Successful.md)

- GAO validated 42 of Cyber Storm I's 66 distinct corrective activities as complete by June 2008; one additional activity was reported complete without sufficient validation, 16 were ongoing and seven planned. [Critical Infrastructure Protection: DHS Needs to Fully Address Lessons Learned from Its First Cyber Storm Exercise f2](../sources/AI%20security%20and%20control/2026-10-17/Cyber%20Storm%20corrective%20actions%20and%20verified%20follow-through%20-%20GAO%202008.md)

- The June 2020 Cygnus tracker classified eight of 22 lessons fully addressed, six partly addressed and eight ongoing; these are departmental status labels at that date, not operational capability tests. [Lessons identified from Exercise Cygnus and progress made in implementing them f1](../sources/AI%20security%20and%20control/2026-10-17/Cygnus%20implementation%20analysis%20-%20INQ000057522.md)

- GAO's 2014 review found corrective-action closure could include items no longer applicable or declined for implementation, with records inconsistently distinguishing reasons. Consequently, high reported closure counts for national exercises cannot be converted into completed-fix rates or evidence of operational preparedness. [GAO 2014 f4](../sources/AI%20security%20and%20control/2026-10-17/National%20exercise%20corrective-action%20closure%20and%20its%20limits%20-%20GAO%202014.md).
- Harries's 2023 corporate statement reports that three PHE Cygnus actions lacked documented evidence of completeness. These concerned technical exercise delivery and the NICC; the statement identifies a documentation gap rather than proving that the actions themselves had not been completed. [Harries 2023 f2](../sources/AI%20security%20and%20control/2026-10-17/PHE%20internal%20Cygnus%20action%20status%20-%20Harries%20INQ000148429.md).

### Earlier exercise findings and later emergency response

- The UK Covid-19 Inquiry reports 14 of Cygnus's 22 UK lessons incomplete in June 2020, repeating the official tracker; this is not the separate Scotland count or a UK count measured before pandemic onset. [UK Covid-19 Inquiry: Module 1 — The resilience and preparedness of the United Kingdom f2](../sources/AI%20security%20and%20control/2026-10-17/Cygnus%20lessons%20and%20pandemic%20preparedness%20-%20UK%20Covid-19%20Inquiry%20Module%201.md)

- GAO inventories 74 interagency biological exercises from 2009-2019, while its detailed non-generalizable sample contains 11 exercise AARs and eight real-incident AARs; the inventory is not 74 outcome evaluations. [Biodefense: After-Action Findings and COVID-19 Response Revealed Opportunities to Strengthen Preparedness f1](../sources/AI%20security%20and%20control/2026-10-17/Earlier%20exercise%20findings%20compared%20with%20COVID-19%20response%20-%20GAO%202021.md)

- Skryabina and colleagues surveyed 86 responders after the May 2017 Manchester attack, including 79 Manchester responders, with 36 exercise participants and 50 nonparticipants, and interviewed 21 Manchester responders; these are respondent counts rather than patient outcomes. [The role of emergency preparedness exercises in the response to a mass casualty terrorist incident: A mixed methods study f2](../sources/AI%20security%20and%20control/2026-10-17/Emergency%20preparedness%20exercises%20and%20the%20Manchester%20Arena%20response%20-%20Skryabina%202020.md) The importer's checked Table 2 reports a difference only in perceptions of personal training (p=.001); personal-response ratings did not differ (p=.514). Retrospective self-reports do not establish improved incident outcomes. [Skryabina c1imp-20261019-1-f1-f2](../sources/AI%20security%20and%20control/2026-10-17/Emergency%20preparedness%20exercises%20and%20the%20Manchester%20Arena%20response%20-%20Skryabina%202020.md).

### Delivered guidance, used protocols and measured outcomes differ

- DHSC's 25 June 2020 parliamentary answer says commissioned ADASS work was completed in spring 2018 and circulated to adult-social-services directors; advice delivery does not itself establish a numbered Cygnus lesson's closure or surge capacity. [Exercise Cygnus and care homes: written question 57913 f1](../sources/AI%20security%20and%20control/2026-10-17/Cygnus%20social%20care%20follow-up%20-%20Whately%20answer%2057913.md)

- UKHSA's February 2022 Alice follow-up says a developed assay procedure was used in managing the imported August 2018 case; this is a specific agency account of operational use rather than independent validation of response effectiveness. [UKHSA Freedom of Information response on actions following Exercise Alice f1](../sources/AI%20security%20and%20control/2026-10-17/Exercise%20Alice%20action%20follow-up%20-%20UKHSA%20FOI%20February%202022.md)

### Failover tests and actual-event transfer

- CoffeeSprout reports restoring seven VMs and nine healthy database clusters at another datacenter in 49 minutes against a four-hour RTO, using an isolated network with production untouched. Its three restore checks in one day are different tests, not repeated full failovers. This vendor case supplies no raw validation or dataset size and does not demonstrate live production cutover or AI-model migration. [Recovery, proven 2026 f1-f3, v1](../sources/Cyber%20and%20infrastructure%20resilience/2026-11-05/Recovery%20Proven%20-%20Isolated%20Failover%20Test%20and%20Vendor%20Evidence.md)

- USPS OIG verifies that management completed a previously omitted full operational Enterprise Payment Switch recovery test between April 29 and May 6, 2009; the application passed requirements. The audit closes that testing issue without a recommendation, while the separate comprehensive disaster-recovery-plan recommendation still requires OIG concurrence. Reviewed test evidence therefore supports a completed corrective action, without demonstrating that OIG attended every test or that the planning deficiency closed. [USPS Payment Switch 2009 f1-f3](../sources/Cyber%20and%20infrastructure%20resilience/2026-11-05/USPS%20Payment%20Switch%20-%20Verified%20Recovery%20Test%20and%20Open%20Planning%20Finding.md)

- LASERS internal auditors observed restoration and validation of included systems within eight hours on October 18, 2019. The June 2020 report excludes backup solutions, finds alternate-workplace arrangements lacked formal review, approval and documentation and recommends broader users, scenarios, system coverage and success criteria. It establishes one scoped rehearsal, without actual-hostile-event transfer, a whole-enterprise denominator or verified completion of the proposed improvements. [LASERS 2020 f1-f3, v1](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-22/Disaster%20Recovery%20Process%20Modernization%20-%20LASERS%202020.md)

- Treasury OIG records the TCS exercise aborted August 18, 2005 and some emails delayed three days despite reassuring diagnostics. Management attributed the failures to configuration/procedural mistakes and promised a full retest by September 30, 2006; that earlier report contains no completed retest. The semiannual synopsis repeats the audit rather than independently confirming it. OIG's later report observes January 20-22, 2007 transfer and sustained service for every bureau/component and verifies all five earlier recommendations implemented. It also records three new recommendations and stale continuity material. Neither the later success nor accepted plans for new work verifies present readiness or the earlier causal explanation. [Treasury OIG-06-001 f1-f4](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-21/Treasury%20TCS%20Disaster%20Recovery%20Exercise%20-%20Aborted%20Failover%20and%20Planned%20Retest%20(2005).md), [Treasury OIG 2007 f1-f3, v1](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-21/Treasury%20TCS%20Disaster%20Recovery%20-%20OIG-07-041.md)

- DOT OIG's 2016 audit records FRA's March 2015 disaster-recovery test stopping at an expired license and remaining incomplete during the audit; FMCSA and PHMSA used tabletop exercises rather than required functional tests. DOT's agreement with nine recommendations left them resolved but open pending planned actions. These are historical selected-system findings, rather than present failure rates or independently observed FRA recovery. [DOT OIG 2016 f1-f3](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-20/DOT%20Disaster%20Recovery%20-%20An%20Expired%20License%20Stopped%20the%20Test.md)
- VAGO's 2017 audit found DEDJTR had plans for nine of thirteen identified critical systems, seven tested annually, against inherited business requirements that had not been validated. DHHS functionally tested eleven systems annually but had not determined the business recovery requirements needed to judge timely restoration. Agency-identified inventories and risk-selected organizations limit generalization. [VAGO 2017 f1-f2; v1](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-20/ICT%20Disaster%20Recovery%20Planning.md)

- FIA reports 21 exchanges/clearinghouses and 44 FCMs in its October 2024 disaster-recovery test; market-level script completion ranged from 50% to 100%, a rehearsal endpoint. [2024 FIA Industry-Wide Disaster Recovery Test: Summary Report f1](../sources/AI%20security%20and%20control/2026-10-17/FIA%202024%20disaster%20recovery%20test%20-%20Results%20and%20discovered%20faults.md)

- GAO found five of seven exchanges/clearinghouses reviewed regularly tested business continuity, compared with two of eight other organizations; tests usually avoided real-time operating environments. [Potential Terrorist Attacks: Additional Actions Needed to Better Prepare Critical Financial Market Participants f1](../sources/AI%20security%20and%20control/2026-10-17/GAO%202003%20-%20Financial-market%20continuity%20tests%20and%20discoveries.md)

- A hospital case-report abstract reports evacuation of 947 patients from three hospitals during Hurricane Irene without resulting deaths or serious injuries; the full methods were unavailable. [A Hospital System’s Response To A Hurricane Offers Lessons, Including The Need For Mandatory Interfacility Drills f1](../sources/AI%20security%20and%20control/2026-10-17/Hospital%20evacuation%20after%20rehearsal%20-%20Verni%202012.md)

- Google’s SRE Workbook describes DiRT as a controlled emergency without customer impact; smaller troubleshooting drills and test-environment breakage are distinct exercise forms. [Incident Response (The Site Reliability Workbook, chapter 9) f1](../sources/AI%20security%20and%20control/2026-10-17/Incident%20Response%20-%20Google%20workbook%20drills%20and%20DiRT.md)

- The Maelstrom authors describe a drain-test restoration-order error revealing an unknown dependency. Engineers revised the runbook and monitoring; the selected 2018 operator example places web restoration at minute 55 and backend restoration at minute 375, rather than establishing a general rehearsal effect. [Veeraraghavan et al. 2018 f4](../sources/AI%20security%20and%20control/2026-10-17/Maelstrom%20-%20Repeated%20live%20datacenter%20drain%20tests.md).
- RBI's 2023 IT directions require major drill issues to be resolved and retested before the next cycle, with coordinated tests involving critical interconnected vendors and partners. These are mandatory validation duties in the cited edition, rather than evidence that every institution achieved its recovery objective. [RBI 2023 f4](../sources/AI%20security%20and%20control/2026-10-17/RBI%202023%20IT%20Directions%20-%20Full-working-day%20operational%20failover%20drills.md).
- SEC staff interpret Rule 1004 as allowing weekend and segmented backup testing. The mandatory coordinated testing regime therefore does not itself require interruption of ordinary live customer trading; this staff interpretation describes permitted test scheduling rather than demonstrated continuity under real failure. [SEC staff 2019 f3](../sources/AI%20security%20and%20control/2026-10-17/Reg%20SCI%20Rule%201004%20-%20Mandatory%20coordinated%20backup-system%20tests.md).
- SEBI's March 2021 circular requires two consecutive days of live disaster-recovery trading every six months on normal working days, staffed independently of the primary site. This is a regulatory operational-rehearsal duty in that framework, rather than a reported test outcome or verified current amendment history. [SEBI 2021 f2](../sources/AI%20security%20and%20control/2026-10-17/SEBI%202021%20-%20Required%20live%20trading%20from%20disaster%20recovery%20sites.md).
- SIFMA's 2024 continuity-test report counts problems repaired within the exercise window as successful tests. Its success definition therefore incorporates remedial work during rehearsal, rather than reporting the absence of discovered defects; this qualification matters when interpreting the aggregate success rate [SIFMA n.d. f2](../sources/AI%20security%20and%20control/2026-10-17/SIFMA%202024%20business%20continuity%20test%20-%20Results%20and%20success%20definition.md).

### Corrective-action systems and verification

- GAO’s 2024 HHS review found no department-wide mechanism coordinating resolution of past challenges at its 2023 cutoff; its scope included after-action records from 2005–2022, not action-by-action Crimson Contagion verification. [Public Health Preparedness: Mpox Response Highlights Need for HHS to Address Recurring Challenges f2](../sources/AI%20security%20and%20control/2026-10-17/HHS%20after-action%20programme%20audit%20-%20GAO%202024.md)

## Views

### Claims of action do not establish completed capability

- Fort Knox energy manager R.J. Dyrdek regards small faults as opportunities for adjustment. The Army account supplies his learning claim, without a specific completed correction or later retest establishing recurrence prevention. [Pilgrim 2022 v2](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-28/Fort%20Knox%20touts%20most%20successful%20energy%20resilience%20exercise%20to%20date.md)

- Hancock said in October 2020 that government accepted all 22 Cygnus recommendations and acted on each; this is an acceptance-and-action claim, not a statement that every lesson was closed or capability tested. [Report on Exercise on Pandemic preparedness f2](../sources/AI%20security%20and%20control/2026-10-17/Cygnus%20recommendations%20accepted%20and%20acted%20on%20-%20Hancock%20HCWS526.md)

- Chambers and colleagues describe real-event performance research as underdeveloped and recommend purpose-linked evaluation, clearer indicators and post-exercise action planning. Their rapid review supports these design recommendations without establishing experimentally tested effects on response during subsequent real emergencies. [Chambers et al. 2025 v1](../sources/AI%20security%20and%20control/2026-10-17/Public%20health%20emergency%20exercise%20design%20and%20evaluation%20-%20Chambers%202025.md).

### Earlier exercise findings and later emergency response

- Curd and colleagues infer persistent capability, doctrine, information-management and learning problems across New Zealand search-and-rescue evaluations and recommend accountable follow-through. They distinguish recurring reported observations from direct operational-performance measurement; recurrence does not audit whether each previous recommendation was implemented. [Curd et al. 2026 v1](../sources/AI%20security%20and%20control/2026-10-17/Recurring%20lessons%20in%20New%20Zealand%20search%20and%20rescue%20exercises%20-%20Curd%202026.md).

### Validated corrective work and administrative closure differ

- Skryabina and colleagues argue that most exercise learning should be called lessons identified because implementation evidence is limited. Their scoping review distinguishes immediate knowledge, confidence and perceived preparedness gains from durable organizational change or improved real-event response, while still regarding exercises as valuable [Skryabina et al. 2017 v1](../sources/AI%20security%20and%20control/2026-10-17/What%20is%20the%20value%20of%20health%20emergency%20preparedness%20exercises%20-%20Skryabina%202017.md).

## Contradictions

## Key numbers

## Open questions

## Gaps

Participation, confidence and administrative closure are different endpoints. The reading set does not provide a general causal estimate of exercises’ effect on real incident losses or response time.

## Sources

- [17 CFR § 242.1004 — SCI entity business continuity and disaster recovery plans testing requirements for members or participants](../sources/AI%20security%20and%20control/2026-10-17/Reg%20SCI%20Rule%201004%20-%20Mandatory%20coordinated%20backup-system%20tests.md) · tier 1 · legislation · undated
- [Biodefense: After-Action Findings and COVID-19 Response Revealed Opportunities to Strengthen Preparedness](../sources/AI%20security%20and%20control/2026-10-17/Earlier%20exercise%20findings%20compared%20with%20COVID-19%20response%20-%20GAO%202021.md) · tier 1 · report · 2021
- [Corporate Witness Statement of Professor Dame Jenny Harries (INQ000148429)](../sources/AI%20security%20and%20control/2026-10-17/PHE%20internal%20Cygnus%20action%20status%20-%20Harries%20INQ000148429.md) · tier 1 · report · 2023
- [Critical Infrastructure Protection: DHS Needs to Fully Address Lessons Learned from Its First Cyber Storm Exercise](../sources/AI%20security%20and%20control/2026-10-17/Cyber%20Storm%20corrective%20actions%20and%20verified%20follow-through%20-%20GAO%202008.md) · tier 1 · report · 2008
- [Emergency Preparedness: Opportunities Exist to Strengthen Interagency Assessments and Accountability for Closing Capability Gaps](../sources/AI%20security%20and%20control/2026-10-17/National%20exercise%20corrective-action%20closure%20and%20its%20limits%20-%20GAO%202014.md) · tier 1 · report · 2014
- [Incident Response (The Site Reliability Workbook, chapter 9)](../sources/AI%20security%20and%20control/2026-10-17/Incident%20Response%20-%20Google%20workbook%20drills%20and%20DiRT.md) · tier 1 · book · 2018
- [Ineffective Implementation of Corrective Actions Diminishes DHS' Oversight of Its Pandemic Planning](../sources/AI%20security%20and%20control/2026-10-17/Closed%20pandemic%20recommendations%20rechecked%20-%20DHS%20OIG%202020.md) · tier 1 · report · 2020
- [Lessons identified from Exercise Cygnus and progress made in implementing them](../sources/AI%20security%20and%20control/2026-10-17/Cygnus%20implementation%20analysis%20-%20INQ000057522.md) · tier 1 · report · 2020
- [Maelstrom: Mitigating Datacenter-level Disasters by Draining Interdependent Traffic Safely and Efficiently](../sources/AI%20security%20and%20control/2026-10-17/Maelstrom%20-%20Repeated%20live%20datacenter%20drain%20tests.md) · tier 1 · paper · 2018
- [Pandemic Flu Readiness Board: Minutes, 23 January 2020](../sources/AI%20security%20and%20control/2026-10-17/PFRB%20minutes%20-%2023%20January%202020%20INQ000131543.md) · tier 1 · report · 2020
- [Pandemic Flu Readiness Board: Work programme forward look - second half of year 2](../sources/AI%20security%20and%20control/2026-10-17/PFRB%20work%20programme%20forward%20look%20-%20November%202018.md) · tier 1 · report · 2018
- [Potential Terrorist Attacks: Additional Actions Needed to Better Prepare Critical Financial Market Participants](../sources/AI%20security%20and%20control/2026-10-17/GAO%202003%20-%20Financial-market%20continuity%20tests%20and%20discoveries.md) · tier 1 · report · 2003
- [Public Health Preparedness: Mpox Response Highlights Need for HHS to Address Recurring Challenges](../sources/AI%20security%20and%20control/2026-10-17/HHS%20after-action%20programme%20audit%20-%20GAO%202024.md) · tier 1 · report · 2024
- [Second Witness Statement of Nicola Sturgeon (INQ000182606)](../sources/AI%20security%20and%20control/2026-10-17/Scotland%20Cygnus%20completion%20evidence%20-%20Sturgeon%20INQ000182606.md) · tier 1 · report · 2023
- [The role of emergency preparedness exercises in the response to a mass casualty terrorist incident: A mixed methods study](../sources/AI%20security%20and%20control/2026-10-17/Emergency%20preparedness%20exercises%20and%20the%20Manchester%20Arena%20response%20-%20Skryabina%202020.md) · tier 1 · paper · 2020
- [UK Covid-19 Inquiry: Module 1 — The resilience and preparedness of the United Kingdom](../sources/AI%20security%20and%20control/2026-10-17/Cygnus%20lessons%20and%20pandemic%20preparedness%20-%20UK%20Covid-19%20Inquiry%20Module%201.md) · tier 1 · report · 2024
- [UKHSA Freedom of Information response on actions following Exercise Alice](../sources/AI%20security%20and%20control/2026-10-17/Exercise%20Alice%20action%20follow-up%20-%20UKHSA%20FOI%20February%202022.md) · tier 1 · report · 2022
- [What is the value of health emergency preparedness exercises? A scoping review study](../sources/AI%20security%20and%20control/2026-10-17/What%20is%20the%20value%20of%20health%20emergency%20preparedness%20exercises%20-%20Skryabina%202017.md) · tier 1 · paper · 2017
- [Multiple DOT Operating Administrations Lack Effective Information System Disaster Recovery Plans and Exercises](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-20/DOT%20Disaster%20Recovery%20-%20An%20Expired%20License%20Stopped%20the%20Test.md) · tier 1 · report · 2016
- [ICT Disaster Recovery Planning](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-20/ICT%20Disaster%20Recovery%20Planning.md) · tier 1 · report · 2017
- [INFORMATION TECHNOLOGY: BEP BEPMIS Disaster Recovery Exercise Was Successful](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-21/BEP%20BEPMIS%20Disaster%20Recovery%20Exercise%20Was%20Successful.md) · tier 1 · report · 2008
- [Ohio Emergency Response and Recovery Exercise for the Water and Wastewater Sector: After-Action Report](../sources/Cyber%20and%20infrastructure%20resilience/2026-11-05/Ohio%20Water%20Exercise%20-%20Tabletop%20Gaps%20and%20Unverified%20Improvements.md) · tier 1 · report · 2017
- [2019 Accelerate State of DevOps Report](../sources/AI%20security%20and%20control/2026-10-17/DORA%202019%20-%20Production%20recovery%20tests%20and%20performance%20associations.md) · tier 2 · report · 2019
- [2024 FIA Industry-Wide Disaster Recovery Test: Summary Report](../sources/AI%20security%20and%20control/2026-10-17/FIA%202024%20disaster%20recovery%20test%20-%20Results%20and%20discovered%20faults.md) · tier 2 · report · undated
- [2024 Securities Industry Business Continuity Test: Summary of Results](../sources/AI%20security%20and%20control/2026-10-17/SIFMA%202024%20business%20continuity%20test%20-%20Results%20and%20success%20definition.md) · tier 2 · report · undated
- [A Hospital System’s Response To A Hurricane Offers Lessons, Including The Need For Mandatory Interfacility Drills](../sources/AI%20security%20and%20control/2026-10-17/Hospital%20evacuation%20after%20rehearsal%20-%20Verni%202012.md) · tier 2 · paper · 2012
- [Automating Chaos Experiments in Production](../sources/AI%20security%20and%20control/2026-10-17/Automating%20Chaos%20Experiments%20in%20Production%20-%20Netflix%202019.md) · tier 2 · paper · 2019
- [Chaos Engineering](../sources/AI%20security%20and%20control/2026-10-17/Chaos%20Engineering%20-%20Basiri%20et%20al%202016.md) · tier 2 · paper · 2016
- [Chaos Engineering Upgraded](../sources/AI%20security%20and%20control/2026-10-17/Chaos%20Engineering%20Upgraded%20-%20Netflix%20regional%20failover%20and%20a%20real%20outage.md) · tier 2 · post · 2015
- [Crimson Contagion 2019 Functional Exercise After-Action Report](../sources/AI%20security%20and%20control/2026-10-17/Crimson%20Contagion%20final%20AAR%20-%20January%202020%20release%20record.md) · tier 2 · report · 2020
- [Cyber Europe 2024: after action report.](../sources/AI%20security%20and%20control/2026-10-17/Cyber%20Europe%202024%20after-action%20evidence%20and%20follow-through%20limits.md) · tier 2 · report · 2024
- [Cyber Storm 2020 After-Action Report](../sources/AI%20security%20and%20control/2026-10-17/Cyber%20Storm%202020%20public%20after-action%20evaluation.md) · tier 2 · report · 2020
- [Enhancing the design, conduct and evaluation of public health emergency preparedness exercises: a rapid review](../sources/AI%20security%20and%20control/2026-10-17/Public%20health%20emergency%20exercise%20design%20and%20evaluation%20-%20Chambers%202025.md) · tier 2 · paper · 2025
- [Freedom of Information Act 2000: Decision notice IC-55785-Q0Y1](../sources/AI%20security%20and%20control/2026-10-17/PHE%20Cygnus%20implementation%20records%20withheld%20-%20ICO%20IC-55785-Q0Y1.md) · tier 2 · report · 2021
- [From lessons identified to lessons learnt: systemic patterns in Aotearoa New Zealand's search and rescue exercise evaluations](../sources/AI%20security%20and%20control/2026-10-17/Recurring%20lessons%20in%20New%20Zealand%20search%20and%20rescue%20exercises%20-%20Curd%202026.md) · tier 2 · paper · 2026
- [Guidelines for Business Continuity Plan (BCP) and Disaster Recovery (DR) of Market Infrastructure Institutions (MIIs)](../sources/AI%20security%20and%20control/2026-10-17/SEBI%202021%20-%20Required%20live%20trading%20from%20disaster%20recovery%20sites.md) · tier 2 · standard · 2021
- [Learn from AWS Fault Injection Service team’s approach to Game Days](../sources/AI%20security%20and%20control/2026-10-17/AWS%20FIS%20game%20days%20-%20Preproduction%20training%20and%20confidence%20scores.md) · tier 2 · post · 2025
- [Reserve Bank of India (Information Technology Governance, Risk, Controls and Assurance Practices) Directions, 2023](../sources/AI%20security%20and%20control/2026-10-17/RBI%202023%20IT%20Directions%20-%20Full-working-day%20operational%20failover%20drills.md) · tier 2 · standard · 2023
- [The Role of Military Cyber Exercises: A Case Study of Locked Shields](../sources/AI%20security%20and%20control/2026-10-17/Locked%20Shields%20learning%20opportunities%20and%20limits%20-%20Smeets%202022.md) · tier 2 · paper · 2022
- [UK Covid-19 Inquiry: 28 June 2023, Module 1, Day 11](../sources/AI%20security%20and%20control/2026-10-17/Scotland%20pandemic%20readiness%20workstreams%20-%2028%20June%202023%20hearing.md) · tier 2 · testimony · 2023
- [Arizona COVID-19 Vaccination Plan, 3rd Edition](../sources/AI%20security%20and%20control/2026-10-17/Arizona%20Crimson%20follow-up%20exercise%20-%20vaccination%20plan%20January%202021.md) · tier 3 · report · 2021
- [Exercise Cygnus and care homes: written question 57913](../sources/AI%20security%20and%20control/2026-10-17/Cygnus%20social%20care%20follow-up%20-%20Whately%20answer%2057913.md) · tier 3 · testimony · 2020
- [Impact of Emergency Preparedness Exercise on Performance](../sources/AI%20security%20and%20control/2026-10-17/Prior%20exercises%20and%20observed%20tabletop%20performance%20-%20Agboola%202013.md) · tier 3 · paper · 2013
- [Report on Exercise on Pandemic preparedness](../sources/AI%20security%20and%20control/2026-10-17/Cygnus%20recommendations%20accepted%20and%20acted%20on%20-%20Hancock%20HCWS526.md) · tier 3 · testimony · 2020
- [The Netflix Simian Army](../sources/AI%20security%20and%20control/2026-10-17/The%20Netflix%20Simian%20Army.md) · tier 3 · post · 2011
- [INFORMATION TECHNOLOGY: The TCS Disaster Recovery Exercise Was Not Successful](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-21/Treasury%20TCS%20Disaster%20Recovery%20Exercise%20-%20Aborted%20Failover%20and%20Planned%20Retest%20(2005).md) · tier 2 · report · 2005
- [INFORMATION TECHNOLOGY: Treasury Successfully Demonstrated its TCS Disaster Recovery Capability (REDACTED VERSION)](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-21/Treasury%20TCS%20Disaster%20Recovery%20-%20OIG-07-041.md) · tier 2 · report · 2007
- [2009 Disaster Recovery Process Modernization](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-22/Disaster%20Recovery%20Process%20Modernization%20-%20LASERS%202020.md) · tier 2 · report · 2020
- [Resilience exercise tests base readiness without power](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-27/Resilience%20exercise%20tests%20base%20readiness%20without%20power.md) · tier 2 · webpage · 2024
- [Fort Knox touts most successful energy resilience exercise to date](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-28/Fort%20Knox%20touts%20most%20successful%20energy%20resilience%20exercise%20to%20date.md) · tier 2 · article · 2022
- [The UK Government Resilience Action Plan: 2026 Implementation Report](../sources/Cyber%20and%20infrastructure%20resilience/2026-11-04/UK%20Resilience%20Action%20Plan%20-%20Delivery%20Claims%20and%20Assurance%20Gaps.md) · tier 2 · report · 2026
- [Recovery, proven: a full failover test in 49 minutes](../sources/Cyber%20and%20infrastructure%20resilience/2026-11-05/Recovery%20Proven%20-%20Isolated%20Failover%20Test%20and%20Vendor%20Evidence.md) · tier 3 · article · 2026
- [Disaster Recovery Capabilities of the Enterprise Payment Switch](../sources/Cyber%20and%20infrastructure%20resilience/2026-11-05/USPS%20Payment%20Switch%20-%20Verified%20Recovery%20Test%20and%20Open%20Planning%20Finding.md) · tier 2 · report · 2009
