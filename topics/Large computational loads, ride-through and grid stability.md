---
type: topic
title: "Large computational loads, ride-through and grid stability"
areas: ["Cyber and infrastructure resilience"]
updated: 2026-10-18
written-by: "gpt-6"
organized-by: "codex-2"
status: unreviewed
standing: noncanonical
---

# Large computational loads, ride-through and grid stability

**Scope.** Observed computational-load disturbances, aggregate trip limits, coordinated demand response and proposed or adopted ride-through duties. Neighbours include [[Distributed energy resource compromise and grid stability]], [[HVDC and inverter protection under compromised control]] and [[Software-independent grid protection]].

## Overview

- **NERC records roughly 1,500 MW of data-center load transfer during the July 2024 fault event.** [North American Electric Reliability Corporation 2025 f2](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-14/Considering%20Simultaneous%20Voltage-Sensitive%20Load%20Reductions.md)
- **A Phoenix trial sustained a 25% reduction on a 256-A100 cluster for three hours during planned demonstrations.** [Colangelo et al. 2025 f1](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-14/AI%20Data%20Centres%20as%20Grid-Interactive%20Assets.md)
- **ERCOT’s June assessment distinguishes modeled full-capacity losses from the four groups’ then-current operation below 3,200 MW.** [Electric Reliability Council of Texas 2026 f2](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-14/ERCOT%20Final%20Interim%20VRT%20Assessment%20Results%20June%202026.md)
- **ERCOT adopted ride-through changes effective August 2026.** [Electric Reliability Council of Texas 2026 f1](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-14/ERCOT%20NOGRR282%20Large%20Computational%20Load%20Ride-Through%20Requirements.md) **PUCT's separate Crusoe Two order requires full curtailment within 30 minutes for the specified 260 MW facility.** [Public Utility Commission of Texas 2026 f2](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-15/PUCT%20Crusoe%20Two%20Goodnight%20Net%20Metering%20Order%2059220.md)
- **The Shamseldein full-network simulations remained below 0.07 Hz deviation even at 300 MW of modulation.** [Shamseldein 2026 f2](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-14/Load-Side%20Resonance%20Forcing%20via%20Data%20Center%20Load%20Modulation.md)
- **PJM’s July 2026 backup-generator warning did not become an issued action.** Its operator account explicitly distinguishes preparation from actual emergency use. [PJM Interconnection 2026 f1](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-15/PJM%20July%202026%20Backup%20Generator%20Warning%20Was%20Not%20Deployed.md)

## Facts

### Observed load-transfer disturbances

- **North American Electric Reliability Corporation (2025-01-08).** About 1,500 MW of data-center demand transferred away through customer controls, rather than utility disconnection. Quote: "exclusively data center-type load" (pp.2–3). Event as of 2024-07-10; original. [North American Electric Reliability Corporation 2025 f2](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-14/Considering%20Simultaneous%20Voltage-Sensitive%20Load%20Reductions.md)

- **North American Electric Reliability Corporation (2026-01-09).** ERCOT identified 26 indirect-loss events above 100 MW during January 2023–September 2025. Quote: "26 LEL ride-through events" (p.2). As of 2025-09; original operator-derived incident series, not 26 AI-center events. [North American Electric Reliability Corporation 2026 f1](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-14/Voltage-Sensitive%20Crypto%20Load%20Reductions.md)

- **Wharton et al. (2026-08-06).** The first transfer raised voltage and triggered additional transfers. Quote: "triggered the transfer of additional load" (slide 3). Same event; original preliminary causal account. [Wharton et al. 2026 f2](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-14/July%2022%202026%20Dominion%20Load%20Transfer%20Event.md)

- **North American Electric Reliability Corporation (undated).** It reports about 1,800 MW reduction in the February 17, 2025 event across 18 substations and 44 transformers. Quote: "1,800 MW" (p.3). Original operator-derived compilation; PJM's August article instead rounds that event to about 1,500 MW. [North American Electric Reliability Corporation undated f2](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-14/Large%20Load%20Disturbance%20Performance%20Retrieved%20Draft.md)

- The Large Load Disturbance Events report describes approximately 1,500 MW of Dominion data-centre demand moving to backup on July 10, 2024; nine 230 kV capacitor banks were switched within seven minutes and grid demand returned after more than three hours. [Large Load Disturbance Events c2i-20261015-164-f2](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-15/Large%20Load%20Disturbance%20Events.md).

### Visibility, studies and responsibility boundaries

- **North American Electric Reliability Corporation (2026).** Its ride-through analysis identifies a missing requirement to study faulted transmission facilities together with nearby voltage-sensitive load loss: "simultaneous loss of nearby voltagesensitive load" (p.16). As of March 2026; original gap analysis. [North American Electric Reliability Corporation 2026 f2](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-14/Assessment%20of%20Gaps%20for%20Emerging%20Large%20Loads.md)

- **North American Electric Reliability Corporation (2026).** Only 55 entities answered yes to the clear design/model/performance-criteria question: "55 entities" (p.14, Q9–11). As of the responses; original count, not a population percentage. [North American Electric Reliability Corporation 2026 f2](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-14/NERC%20Large%20Load%20Level%202%20Alert%20Aggregated%20Report%202026.md)

- **North American Electric Reliability Corporation (2026).** The guideline identifies aggregate fault-following load reduction as the "most consequential and credible mechanism observed to date" for overfrequency (p.26). As of May 2026; NERC's assessment based on its cited incidents, read separately here. [North American Electric Reliability Corporation 2026 f2](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-14/Risk%20Mitigation%20for%20Emerging%20Large%20Loads.md)

- FERC, NERC and regional-entity staff report PJM uncertainty about large-load backup location, capacity, duration, switching, communication and telemetry; installed backup capacity alone did not supply an operationally certain resource. [Winter 2026 Arctic Events: A System Performance Review c2i-20261015-151-f2](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-15/Winter%202026%20Arctic%20Events%20A%20System%20Performance%20Review.md).

### Measured behavior and modeled hostile control

- Lakshminarayana and colleagues recommend randomized start/stop timing, ramp limits and grid-specific assessment because disturbance speed, location, operating point and oscillation matter alongside MW. Their four-battery IEEE-123-bus testbed is not a several-thousand-appliance fleet demonstration. [Lakshminarayana et al. 2025 f1–f3, v1–v2](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-18/Demand-side%20response%20ecosystem%20-%20cybersecurity%20threats.md)

- Grid Shock's ten-second static scenarios require 6,000–10,500 MW for shedding against different reference loads. Dabrowski and colleagues combine equipment measurements with assumed compromised-device mixes; the model supplies conditional thresholds, without a field attack or a transferable percentage rule. [Dabrowski et al. 2017 f1–f2, v1](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-18/Grid%20Shock%20-%20coordinated%20load-changing%20attacks.md)

- MaDIoT 3.0's 15,565 MW simplified European analogue makes a protective disconnection sufficient for attack success. Concentrating a nominal 1,500 MW demand change and distributing it over six nodes produce different results; modeled protection trips and selected-case success fractions are not observed blackout probabilities. [Rodríguez-Pérez et al. 2025 f1–f5](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-18/MaDIoT%203.0%20-%20combined%20demand%20and%20DER%20model.md)

- Sygensys's REV report records a 404 MW midnight demand step alongside 325 MW selected balancing action and 0.106 Hz frequency movement, while cautioning that the step was not solely EV charging. Its future 1.7–3.6 GW simultaneous-charging calculation is capacity arithmetic, rather than a measured perturbation or failure threshold. [Sygensys 2022 f2–f3](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-18/REV%20-%20EV%20charging%20short%20term%20stability%20study%20for%20National%20Grid%20ESO.md)

- National Grid's 2016 no-response illustration gives two rather than four seconds to rise from 50.1 to 50.5 Hz after losing 1,000 MW when inertia halves from 200 to 100 GVA·s. The 20 GW demand base and absence of response define this containment-time example. [National Grid 2016 f1–f2](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-18/System%20Operability%20Framework%202016%20-%20demand%20loss%20and%20inertia.md)
- **North American Electric Reliability Corporation (2025).** The report explicitly limits its cybersecurity discussion to "theoretical situations" (printed p.36). As of July 2025; original statement of scope, not demonstrated malicious incidents. [North American Electric Reliability Corporation 2025 f1](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-14/Characteristics%20and%20Risks%20of%20Emerging%20Large%20Loads.md)

- **Shamseldein (2026-01).** Full-network deviations stayed "below 0.07 Hz" even at 300 MW (§5.7). As of the paper; original simulation limit, far below its stated shedding thresholds. [Shamseldein 2026 f2](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-14/Load-Side%20Resonance%20Forcing%20via%20Data%20Center%20Load%20Modulation.md)

- **Ji et al. (2026-07-07).** The laboratory experiment used six GPUs in an "approximately 8 kW" mixed grid/PV testbed (§5.2). As of v1; original measured setup. [Ji et al. 2026 f2](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-14/Bit2Watt%20GPU%20Workloads%20Across%20Power%20and%20Computing.md)

- Ren, Sun and Teng's surrogate-screened model permits 391.82 MW at four candidate buses without a VRT requirement, versus 107.32 MW for grid-following control at converter-rating/facility-capacity ratio 1.0; these are modeled hosting capacities. [Hosting Capacity Assessment of Data Centers with Voltage Ride-Through Capability in Power Systems c2i-20261015-125-f1](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-15/Hosting%20Capacity%20Assessment%20of%20Data%20Centers%20with%20Voltage%20Ride-Through%20Capability%20in%20Power.md).

- Choukse and colleagues' GB200 power-smoothing demonstration uses a square-wave microbenchmark with a floor of 65% of GPU TDP; it is not representative training-workload validation. [Power Stabilization for AI Training Datacenters c2i-20261015-135-f2](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-15/Power%20Stabilization%20for%20AI%20Training%20Datacenters.md).

### Coordinated demand flexibility

- BSI's PAS 1879:2021 recommends event-specific randomized timing, portfolio reporting, anomalous-message monitoring and authenticated commands for DSR portfolios potentially spanning millions of endpoints. These are system-security recommendations, without implemented-fleet or safe-MW validation. [BSI 2021 f1–f3, v1](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-18/PAS%201879%20-%20demand%20side%20response%20operation%20code.md)

- POSOCO reports a 31,089 MW demand reduction during India's April 5, 2020 lighting event, followed by demand near 114,400 MW at 22:10. Advance hydro-ramping exercises and generation/network preparation accompanied the event. A managed 25-minute reduction and later recovery do not establish tolerance for an unanticipated instantaneous step; displayed demand endpoints differ from the stated reduction by one MW. [POSOCO 2020 f1–f3, v1](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-18/POSOCO%202020%20lights-off%20event%20-%20prepared%20national%20demand%20reduction.md)
- **Colangelo et al. (2025-12-05).** A production Phoenix trial used a 256-A100-GPU cluster and sustained 25% reduction for three hours during two planned demonstrations. Quote: "reduce power by 25%" (preprint §2.2). As of May 2025; original field results. [Colangelo et al. 2025 f1](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-14/AI%20Data%20Centres%20as%20Grid-Interactive%20Assets.md)

- **Electric Reliability Council of Texas (2023).** At peak demand, registered large flexible loads "curtailed their consumption from 1,530 MW to 130 MW (a 91.5% reduction)" (§12, printed p.24). As of December 22–25, 2022 event; original operator aggregate. [Electric Reliability Council of Texas 2023 f1](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-15/ERCOT%20Winter%20Storm%20Elliott%20Large%20Flexible%20Load%20Curtailment.md)

### Proposed NERC computational-load duties

- **North American Electric Reliability Corporation (2026).** Applicability covers sites with at least 50 MW connected load supplied through equipment connected at at least 100 kV from one or more connections. Quote: "total connected Load" (p.3, A4.2). As of this draft; original proposed scope. [North American Electric Reliability Corporation 2026 f2](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-14/CLO-001-1%20Computational%20Load%20Interconnection%20Final%20Ballot%20Draft.md)

- **North American Electric Reliability Corporation (2026).** Owners/operators receiving grid data specifications must meet them: "shall satisfy the obligations" (p.7, R7). As of this draft; proposed duty. [North American Electric Reliability Corporation 2026 f2](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-14/CLO-002-1%20Operational%20Data%20and%20Communications%20Final%20Ballot%20Draft.md)

- **North American Electric Reliability Corporation (2026).** Dynamic disturbance outputs would be recorded at least 60 times/second, with at least 960-Hz input sampling. Quote: "60 times per second" (p.6, R5). Same draft; original proposed rates. [North American Electric Reliability Corporation 2026 f2](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-14/CLO-003-1%20Protection%20and%20Disturbance%20Monitoring%20Final%20Ballot%20Draft.md)

- **North American Electric Reliability Corporation (2026).** NERC reports its Board approved Rules of Procedure revisions on October 8, creating owner/operator functions and registry criteria: "Board approved ROP revisions on October 8" (p.1). As of 2026-10-14; original organizational account. [North American Electric Reliability Corporation 2026 f1](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-14/Large%20Loads%20Action%20Plan%20Q3%202026%20Update.md)

- **Federal Energy Regulatory Commission (2026-07-16).** NERC must file initial new/modified computational-load standards and associated Glossary definitions by December 31, 2026. Quote: "by December 31, 2026" (p.6, ordering clause A). As of 2026-07-16; original operative order. [Federal Energy Regulatory Commission 2026 f1](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-14/FERC%20Order%20on%20Computational%20Load%20Integration%20July%202026.md)

- NERC CEO James Robb's March 20, 2026 letter commits to filing revised large-load registration criteria and standards by December 31; a promised filing is distinct from approval or implementation. [Robb 2026 f1](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-15/Robb%20accelerated%20computational-load%20standards%20commitment%20-%20March%202026.md)

### Aggregate loss limits and operating exposure

- DESNZ's June 2026 proposal uses 300 MW combined maximum appliance capacity for large-controller assurance. It targets potential authority when the grid may already be vulnerable; the administrative threshold is neither average demand nor a validated physical safety boundary. Legislative milestones and full-profile maturity remain prospective in this consultation. [DESNZ 2026 f1–f6, v1](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-18/UK%20large%20load%20controllers%20-%20proposed%20300%20MW%20NIS%20and%20CAF%20regime.md)
- **Electric Reliability Council of Texas (2026-06-26).** All four groups then operated below that threshold. Quote: "operate below 3,200 MW" (long description). As of 2026-06-26; original operational status, not proof that modeled future risk was present at current load. [Electric Reliability Council of Texas 2026 f2](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-14/ERCOT%20Final%20Interim%20VRT%20Assessment%20Results%20June%202026.md)

- **Hinojosa (2025-05-16).** May proposed about 2,600 MW for frequency, with lower local voltage limits. Quote: "2,600 MW" (May slide 7). As of May, original study conclusion rather than observed failure. [Hinojosa 2025 f2](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-14/ERCOT%20Load%20Loss%20Threshold%20Analysis.md)

### Adopted ERCOT duties and regional proposals

- **Electric Reliability Council of Texas (2026-07-09).** PUCT approved July 9; the revision's effective date is August 1, 2026. Quote: "August 1, 2026" (decision-summary table). As of 2026-07-09; original approval record. [Electric Reliability Council of Texas 2026 f1](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-14/ERCOT%20NOGRR282%20Large%20Computational%20Load%20Ride-Through%20Requirements.md)

- **Egan et al. (2026-10-06).** Proposed new-project applicability starts January 16, 2027; transition customers would comply by the later of January 16, 2028 or one year after commercial operation. Quote: "January 16, 2028" (slide 8). As of this proposal; prospective dates, not enacted obligations. [Egan et al. 2026 f2](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-14/PJM%20Large%20Computational%20Load%20Ride-Through%20Proposal.md)

- **United States Department of Energy (2026).** Paragraph A authorizes PJM, collaborating with TOs and EDCs, to direct backup generation "as a last resort" before EEA3 or during EEA3. It includes synchronized or nonsynchronized auxiliary, standby, battery and other resources. As of June 30, 2026; original emergency order. [United States Department of Energy 2026 f1](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-15/DOE%20Order%20202-26-33%20PJM%20Large%20Load%20Backup%20Generation.md)
- **Electric Reliability Council of Texas (2025).** ERCOT's system operator declares EEA levels, with QSEs/TSPs implementing and reporting completion when requested (§4.5.3(1), (6)). The guide says "ERCOT shall be responsible" for monitoring, notifications and coordinating emergency conditions. As of current published edition, retrieved October 15, 2026; original rule. [Electric Reliability Council of Texas 2025 f1](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-15/ERCOT%20Nodal%20Operating%20Guide%20Section%204%20Emergency%20Operation.md)
- **Electric Reliability Council of Texas (2025).** The report records July 31, 2025 approval but an effective date "Upon system implementation" (cover summary). The current Section 6 still says to insert the VECL deployment paragraph "upon system implementation" (current §6.5.9.4.1 box). As of October 15, 2026 retrieval; original records, not proof about unreported internal software. [Electric Reliability Council of Texas 2025 f1](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-15/ERCOT%20NPRR1238%20Voluntary%20Early%20Curtailment%20Loads.md)
- **Electric Reliability Council of Texas (2026).** Standalone transmission-connected Large Load delivery points must have fault-interrupting breakers that isolate the load without interrupting associated transmission-line flows: "under the remote control of the applicable Transmission Operator (TO)" (§9.2.5(1)). As of July 11 edition, retrieved October 15, 2026; original operative equipment requirement, not an implementation box. [Electric Reliability Council of Texas 2026 f1](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-15/ERCOT%20Planning%20Guide%20Section%209%20Remote%20Large%20Load%20Breakers.md)
- **Federal Energy Regulatory Commission (2026).** FERC approves curtailing Interim NITS and Non-Firm Contract Demand ahead of firm services and before pre-emergency demand response: "prior to deployment of its Pre-Emergency Load Response Program" (pp.244–246). Firm Contract Demand is comparable to NITS. As of June 18, 2026; original commission determination. [Federal Energy Regulatory Commission 2026 f1](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-15/FERC%20PJM%20Co-Located%20Load%20Curtailment%20Order%20June%202026.md)
- **PJM Interconnection (2026).** On July 2, 2026, PJM issued a backup-generator warning for BGE, PEPCO and Dominion zones; potential action required preparation for backup transfer within 15 minutes. It says the action "was not needed and was never issued" (Department of Energy 202c Emergency Orders section). As of July 10 account; original operator report. [PJM Interconnection 2026 f1](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-15/PJM%20July%202026%20Backup%20Generator%20Warning%20Was%20Not%20Deployed.md)
- **PJM Interconnection (2026).** Attachment O is contingent on a DOE §202(c) order "in effect" and follows specified emergency measures and exhausted generation/load-management options (p.189). As of June 24 edition retrieved October 15; original procedure. [PJM Interconnection 2026 f1](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-15/PJM%20Manual%2013%20Emergency%20Use%20of%20Backup%20Generators%20June%202026.md)

### Tariff-specific automatic load limits

- Ohio Power’s August 2026 data-center tariff requires customers netting contract capacity against behind-the-meter generation to maintain equipment that instantaneously curtails equivalent load. Nonparallel emergency/backup generation is excluded from these added requirements; this conditional clause should remain separate from broader utility disconnection rights and ordinary grid-interconnection protections. [Ohio DCT tariff f2](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-15/AEP%20Ohio%20Data%20Center%20Tariff%20August%202026.md)

- **Idaho Power Company (2025).** The utility may call events "to remotely disconnect electric service" at its discretion (sheet 20-5). It specifies June 15–September 15, weekdays excluding holidays, 1–11 p.m., maximum 10 hours/event and 225 hours/year. As of retrieved tariff, October 15, 2026; original tariff. [Idaho Power Company 2025 f1](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-15/Idaho%20Power%20Schedule%2020%20Speculative%20High-Density%20Load.md)

### Curtailment authority and response requirements

- PUCT’s July 2026 Crusoe Two order requires full load curtailment within 30 minutes of ERCOT instruction through the generator’s QSE. This binding condition concerns the particular 260 MW AI facility. [Public Utility Commission of Texas 2026 f2](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-15/PUCT%20Crusoe%20Two%20Goodnight%20Net%20Metering%20Order%2059220.md)

- PUCT adopted large-load interconnection rule §25.194 on September 18, 2026; the filing acknowledgement gives October 8 effectiveness. Those milestones establish rule status, while technical curtailment response evidence requires separate records. [Public Utility Commission of Texas 2026 f1](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-15/PUCT%20Adopted%20Large%20Load%20Interconnection%20Standards%2025.194.md)

## Views

- **North American Electric Reliability Corporation (2025-01-08).** NERC recommends dynamic load models, fault-associated load-loss studies, coordination of reclosing with site controls, and agreed reconnection ramps (pp.8–9). It expects the risk to grow with load concentration; no numerical probability is supplied. [North American Electric Reliability Corporation 2025 v1](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-14/Considering%20Simultaneous%20Voltage-Sensitive%20Load%20Reductions.md)
- **Colangelo et al. (2025-12-05).** Authors propose orchestration as a grid flexibility resource, while calling for larger multi-zone trials with complete facility telemetry (§3.5). [Colangelo et al. 2025 v1](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-14/AI%20Data%20Centres%20as%20Grid-Interactive%20Assets.md)
- **North American Electric Reliability Corporation (2026).** NERC recommends studying the worst credible aggregate customer-initiated reduction with minimum inertia and downward responsive reserves (pp.26–27), rather than planning only for lost generation. [North American Electric Reliability Corporation 2026 v1](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-14/Risk%20Mitigation%20for%20Emerging%20Large%20Loads.md)

## Contradictions

- The retrieved NERC draft reports about 1,800 MW for the February 2025 event, while the source note records PJM’s approximately 1,500-MW rounding. Its edition remains unresolved; the two values are retained. [North American Electric Reliability Corporation undated f2](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-14/Large%20Load%20Disturbance%20Performance%20Retrieved%20Draft.md)

## Key numbers

| Measure | Quantity and boundary | Source |
|---|---|---|
| July 2024 transfer | About 1,500 MW; data-center load | [North American Electric Reliability Corporation 2025 f2](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-14/Considering%20Simultaneous%20Voltage-Sensitive%20Load%20Reductions.md) |
| ERCOT modeled threshold | 3,200 MW; current operation distinguished | [Electric Reliability Council of Texas 2026 f2](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-14/ERCOT%20Final%20Interim%20VRT%20Assessment%20Results%20June%202026.md) |
| NERC draft applicability | 50 MW connected load / 100 kV connection equipment | [North American Electric Reliability Corporation 2026 f2](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-14/CLO-001-1%20Computational%20Load%20Interconnection%20Final%20Ballot%20Draft.md) |
| Draft disturbance monitoring | 60 output records/s; at least 960-Hz input sampling | [North American Electric Reliability Corporation 2026 f2](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-14/CLO-003-1%20Protection%20and%20Disturbance%20Monitoring%20Final%20Ballot%20Draft.md) |

## Open questions

No directly matching existing Q-note was identified in this organizing pass.

## Gaps

The held records do not establish a malicious production blackout, commissioned compliance at every affected site, or final federal approval of the October ballot drafts.

## Sources

- [Application of Crusoe Energy Systems LLC, FGE Goodnight I, LLC and Ensign Infrastructure LLC for Approval of a Net Metering Arrangement — Order](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-15/PUCT%20Crusoe%20Two%20Goodnight%20Net%20Metering%20Order%2059220.md) · tier 1 · legislation · 2026
- [Department of Energy Order No. 202-26-33 — PJM Backup Generation Emergency Order](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-15/DOE%20Order%20202-26-33%20PJM%20Large%20Load%20Backup%20Generation.md) · tier 1 · legislation · 2026
- [ERCOT Nodal Operating Guides — Section 4: Emergency Operation](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-15/ERCOT%20Nodal%20Operating%20Guide%20Section%204%20Emergency%20Operation.md) · tier 1 · standard · 2025
- [ERCOT Planning Guide — Section 9: Large Load Interconnection or Modification](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-15/ERCOT%20Planning%20Guide%20Section%209%20Remote%20Large%20Load%20Breakers.md) · tier 1 · standard · 2026
- [Idaho Power Schedule 20: Speculative High-Density Load](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-15/Idaho%20Power%20Schedule%2020%20Speculative%20High-Density%20Load.md) · tier 1 · standard · 2025
- [Incident Review: Considering Simultaneous Voltage-Sensitive Load Reductions](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-14/Considering%20Simultaneous%20Voltage-Sensitive%20Load%20Reductions.md) · tier 1 · report · 2025
- [Incident Review: Voltage-Sensitive Crypto Load Reductions](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-14/Voltage-Sensitive%20Crypto%20Load%20Reductions.md) · tier 1 · report · 2026
- [July 22, 2026 Dominion Load Transfer Event](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-14/July%2022%202026%20Dominion%20Load%20Transfer%20Event.md) · tier 1 · report · 2026
- [NOGRR282: Board Priority – Large Computational Load Ride-Through Requirements (PUCT Report)](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-14/ERCOT%20NOGRR282%20Large%20Computational%20Load%20Ride-Through%20Requirements.md) · tier 1 · standard · 2026
- [NPRR1238: Voluntary Registration of Loads with Curtailable Load Capabilities — PUCT Report](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-15/ERCOT%20NPRR1238%20Voluntary%20Early%20Curtailment%20Loads.md) · tier 1 · standard · 2025
- [Order Adopting New 16 TAC §25.194: Large Load Interconnection Standards](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-15/PUCT%20Adopted%20Large%20Load%20Interconnection%20Standards%2025.194.md) · tier 1 · legislation · 2026
- [Order Directing the North American Electric Reliability Corporation to File Reliability Standard(s) Pertaining to Computational Load Integration](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-14/FERC%20Order%20on%20Computational%20Load%20Integration%20July%202026.md) · tier 1 · legislation · 2026
- [PJM Interconnection, L.L.C., et al. — Order on Rehearing, Clarification, Compliance Filing, and Paper Hearing](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-15/FERC%20PJM%20Co-Located%20Load%20Curtailment%20Order%20June%202026.md) · tier 1 · legislation · 2026
- [PJM Manual 13: Emergency Operations — Revision 98, Attachment O: Emergency Use of Back-up Generators](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-15/PJM%20Manual%2013%20Emergency%20Use%20of%20Backup%20Generators%20June%202026.md) · tier 1 · standard · 2026
- [Reliability Guideline: Risk Mitigation for Emerging Large Loads](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-14/Risk%20Mitigation%20for%20Emerging%20Large%20Loads.md) · tier 1 · report · 2026
- [Cybersecurity Threats to Power Grid Operations From the Demand-Side Response Ecosystem: A Comprehensive Overview](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-18/Demand-side%20response%20ecosystem%20-%20cybersecurity%20threats.md) · tier 1 · paper · 2025
- [MaDIoT 3.0: Assessment of Attacks to Distributed Energy Resources and Demand in a Power System](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-18/MaDIoT%203.0%20-%20combined%20demand%20and%20DER%20model.md) · tier 1 · paper · 2025
- [Preliminary Report on Pan India Lights Switch Off Event on 5th April 2020](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-18/POSOCO%202020%20lights-off%20event%20-%20prepared%20national%20demand%20reduction.md) · tier 1 · report
- [Resilient Electric Vehicle Charging (REV): Work Package 2 Report Prepared For National Grid ESO - The impact of Electric Vehicle charging on grid short term frequency and voltage stability, and cascade fault prevention and recovery](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-18/REV%20-%20EV%20charging%20short%20term%20stability%20study%20for%20National%20Grid%20ESO.md) · tier 1 · report · 2022
- [Aggregated Report on NERC Level 2 Industry Recommendation: Large Load Interconnection, Study, Commissioning, and Operations](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-14/NERC%20Large%20Load%20Level%202%20Alert%20Aggregated%20Report%202026.md) · tier 2 · report · 2026
- [AI data centres as grid-interactive assets](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-14/AI%20Data%20Centres%20as%20Grid-Interactive%20Assets.md) · tier 2 · paper · 2025
- [Assessment of Gaps in Existing Practices, Requirements, and Reliability Standards for Emerging Large Loads](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-14/Assessment%20of%20Gaps%20for%20Emerging%20Large%20Loads.md) · tier 2 · report · 2026
- [Bit2Watt: A Cyber-Physical Vulnerability Exploiting GPU Workloads Across Power and Computing Infrastructures](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-14/Bit2Watt%20GPU%20Workloads%20Across%20Power%20and%20Computing.md) · tier 2 · paper · 2026
- [Characteristics and Risks of Emerging Large Loads](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-14/Characteristics%20and%20Risks%20of%20Emerging%20Large%20Loads.md) · tier 2 · report · 2025
- [CLO-001-1 – Computational Load Interconnection, Studies, & Modeling Data](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-14/CLO-001-1%20Computational%20Load%20Interconnection%20Final%20Ballot%20Draft.md) · tier 2 · standard · 2026
- [CLO-002-1 – Computational Load Operational Data and Communications](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-14/CLO-002-1%20Operational%20Data%20and%20Communications%20Final%20Ballot%20Draft.md) · tier 2 · standard · 2026
- [CLO-003-1 – Computational Load Protection Coordination & Disturbance Monitoring](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-14/CLO-003-1%20Protection%20and%20Disturbance%20Monitoring%20Final%20Ballot%20Draft.md) · tier 2 · standard · 2026
- [December 2022 Cold Weather Operations — Public Report](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-15/ERCOT%20Winter%20Storm%20Elliott%20Large%20Flexible%20Load%20Curtailment.md) · tier 2 · report · 2023
- [Hosting Capacity Assessment of Data Centers with Voltage Ride-Through Capability in Power Systems](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-15/Hosting%20Capacity%20Assessment%20of%20Data%20Centers%20with%20Voltage%20Ride-Through%20Capability%20in%20Power.md) · tier 2 · paper · 2026
- [Large Load Disturbance Events](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-15/Large%20Load%20Disturbance%20Events.md) · tier 2 · report · 2026
- [Large Load Disturbance Performance: Impact Analysis and Ride-Through Recommendations](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-14/Large%20Load%20Disturbance%20Performance%20Retrieved%20Draft.md) · tier 2 · report · undated
- [Letter to FERC on NERC's Accelerated Large Load Action Plan](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-15/Robb%20accelerated%20computational-load%20standards%20commitment%20-%20March%202026.md) · tier 2 · testimony · 2026
- [Load Loss Threshold Analysis](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-14/ERCOT%20Load%20Loss%20Threshold%20Analysis.md) · tier 2 · report · 2025
- [M-A013126-02: Results of Final Ad Hoc Interim VRT Assessment for Large Loads](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-14/ERCOT%20Final%20Interim%20VRT%20Assessment%20Results%20June%202026.md) · tier 2 · webpage · 2026
- [Ohio Power Company Schedule DCT (Data Center Tariff) and Terms and Conditions §26 — October 2026 Tariff Book](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-15/AEP%20Ohio%20Data%20Center%20Tariff%20August%202026.md) · tier 2 · standard · 2026
- [PJM Large Computational Load (LCL) Ride-Through Requirements: PJM Interconnection Proposal](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-14/PJM%20Large%20Computational%20Load%20Ride-Through%20Proposal.md) · tier 2 · report · 2026
- [Power Stabilization for AI Training Datacenters](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-15/Power%20Stabilization%20for%20AI%20Training%20Datacenters.md) · tier 2 · paper · 2025
- [Winter 2026 Arctic Events: A System Performance Review](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-15/Winter%202026%20Arctic%20Events%20A%20System%20Performance%20Review.md) · tier 2 · report · 2026
- [Deep Reinforcement Learning‐Based Load‐Side Resonance Forcing via Hyper‐Scale Data Center Load Modulation](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-14/Load-Side%20Resonance%20Forcing%20via%20Data%20Center%20Load%20Modulation.md) · tier 3 · paper · 2026
- [Large Loads Action Plan Q3 2026 Update: Past, Current, and Future Actions to Address an Emerging Risk](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-14/Large%20Loads%20Action%20Plan%20Q3%202026%20Update.md) · tier 3 · report · 2026
- [PJM Serves Load Through Record-Breaking July Heat](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-15/PJM%20July%202026%20Backup%20Generator%20Warning%20Was%20Not%20Deployed.md) · tier 3 · article · 2026
- [Grid Shock](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-18/Grid%20Shock%20-%20coordinated%20load-changing%20attacks.md) · tier 2 · paper · 2017
- [PAS 1879:2021 - Energy smart appliances - Demand side response operation - Code of practice](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-18/PAS%201879%20-%20demand%20side%20response%20operation%20code.md) · tier 2 · standard · 2021
- [System Operability Framework - November 2016](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-18/System%20Operability%20Framework%202016%20-%20demand%20loss%20and%20inertia.md) · tier 2 · report · 2016
- [Large Load Controllers: Tier 1 Cyber Assessment Framework and associated guidance - consultation document](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-18/UK%20large%20load%20controllers%20-%20proposed%20300%20MW%20NIS%20and%20CAF%20regime.md) · tier 2 · report · 2026

