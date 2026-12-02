---
type: topic
title: "Installed OT patchability and replacement cycles"
areas: ["Cyber and infrastructure resilience"]
updated: 2026-10-18
written-by: "claude-opus-5-5"
organized-by: "codex-2"
status: unreviewed
standing: noncanonical
---

# Installed OT patchability and replacement cycles

**Scope.** How long installed industrial control equipment stays in service: SCADA servers and software, PLCs, telemetry, control panels, protection relays and substation automation. It covers what utilities' capital plans and council records show about replacement intervals, lead times and costs, and what substation practitioners report about lifetimes and spare parts. It also covers what this means for how fast a fix can reach equipment in the field. It answers the installed-base agenda item (Cyber and infrastructure resilience) and is the evidence for Legacy infrastructure cannot be secured in time. Related notes:
- [[ICS vulnerability disclosure to deployed fix]]: the patch chain for equipment that can take a patch.
- [[CVE and NVD vulnerability programme continuity]]: the public pipeline that tells owners a fix is needed.
- [[Public cyber-defence capacity for critical infrastructure]]: federal and ISAC help for operators, including water utilities.
- [[OT asset discovery and active scanning risk]]: building the inventories this question needs.
- [[Software-independent grid protection]]: PG&E's electromechanical relay fleet and discontinued fixed-function relays.

**Read this first.**
- **The library holds no national share.** codex-1 found no defensible national percentage of installed water or utility OT that cannot be patched or replaced soon. That is a result about the literature searched, not proof that no inventory exists.
- **Four measures. Do not merge them.** Following codex-1's proposal, keep apart:
  - asset age, or remaining useful life;
  - support and patch status;
  - the operational window in which a patch could be installed;
  - the feasible replacement date.
  Old does not mean unpatchable. A discontinued product is not the same as one with no firmware fixes.
- **Planning lives are judgments, not survival data.** Clayton's 15 years, DeKalb's 15–20, Columbus's 5–7 and CIGRE's 15–20 are professional or survey judgments. None is an observed replacement rate.
- **Layers age on different clocks.** SCADA servers and software, field controllers, communications, relays and whole plants differ. Do not apply one interval to all of them.
- **Most local records argue for spending.** DeKalb, Columbus, South Staffs and San Bernardino's consultant are making a case for capital; Clayton's is a financial plan. Project durations are forecasts or contract terms, not observed completions.
- **The sample is small and partly old.** It holds one English water company, four US water utilities, one municipal electric utility (2015), BC Hydro's 2022 EMS application and one pre-2017 substation survey. The 2021 water-sector survey is voluntary.

## Overview
- **Installed controls stay in service for one to three decades.** NIST gives component lives of "10 to 15 years and sometimes longer", and says systems can "exceed 20 years" ([NIST f7](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-12/Guide%20to%20Operational%20Technology%20Security%20-%20NIST%20SP%20800-82.md), [f8](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-12/Guide%20to%20Operational%20Technology%20Security%20-%20NIST%20SP%20800-82.md)). South Staffs met OT "approaching 30 years of age" ([South Staffs f1](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-12/Capital%20investment%20to%20deliver%20a%20class%20leading%20service%20-%20South%20Staffs%20Water%20A29.md)). PG&E's transformer-protection relays average 27 years ([PG&E f1](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-11/PG%20and%20E%202023%20General%20Rate%20Case%20-%20Distribution%20Relay%20and%20Station%20Battery%20Replacement.md)).
- **Support runs out before the equipment does.**
  - DeKalb's water SCADA runs on unsupported Windows 7, with PLCs "discontinued since 2018" ([DeKalb f1](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-12/DeKalb%20water%20SCADA%20upgrade%20-%20Resolution%202025-067.md)).
  - In 2015, Rochelle's relays had been discontinued for about ten years and no parts were made ([Rochelle f2](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-12/Rochelle%20City%20Council%20minutes%20-%2013%20October%202015.md)).
  - 75% of CIGRE survey respondents cite difficulty finding spare parts ([CIGRE f1](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-12/Experience%20concerning%20availability%20and%20reliability%20of%20digital%20substation%20automation%20systems%20-%20CIGRE%20B5.42.md)).
- **Owners keep old OT for reasons other than neglect.** GAO heard three:
  - legacy controls are "still reliable but not easy to change";
  - available patches are withheld because installing them risks water service;
  - unsupported OT is kept because it "would be expensive to replace".
  ([GAO f4](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-12/EPA%20Water%20and%20Wastewater%20Cybersecurity%20Strategy%20-%20GAO-24-106744.md), [f5](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-12/EPA%20Water%20and%20Wastewater%20Cybersecurity%20Strategy%20-%20GAO-24-106744.md))
- **A funded replacement takes about two years.** DeKalb forecasts 18–24 months. Columbus's contract allows 730 days to substantial completion ([DeKalb f3](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-12/DeKalb%20water%20SCADA%20upgrade%20-%20Resolution%202025-067.md), [Columbus f2](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-12/Dublin%20Road%20Water%20Plant%20automation%20upgrade%20-%20Columbus%20Ordinance%200864-2025.md)). Neither is an observed completion.
- **Money sets the start date.**
  - DeKalb's $606,000 would exhaust its capital fund ([DeKalb f4](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-12/DeKalb%20water%20SCADA%20upgrade%20-%20Resolution%202025-067.md)).
  - Clayton deferred a $96,000 station replacement in FY2024 ([Clayton f3](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-12/Water-Wastewater%20Asset%20Management%20Plan%20-%20Village%20of%20Clayton%202026.md)).
  - San Bernardino proposes $84 million over ten years ([San Bernardino f4](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-12/Non-Confidential%20SCADA%20Master%20Plan%20Summary%20-%20San%20Bernardino%202026.md)).
- **Old is not always urgent.** Clayton kept 2006 telemetry because the vendor said newer equipment was readily available ([Clayton f4](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-12/Water-Wastewater%20Asset%20Management%20Plan%20-%20Village%20of%20Clayton%202026.md)). NIST points to compensating controls where endpoints cannot support protections ([NIST v4](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-12/Guide%20to%20Operational%20Technology%20Security%20-%20NIST%20SP%20800-82.md)).
## Facts

**How long equipment stays installed**

| Fact | Sources | How well established |
|---|---|---|
| **NIST: components 10–15 years, systems over 20.** NIST gives OT component lives of "10 to 15 years and sometimes longer", against about three to five years for IT. Whole systems can "exceed 20 years", leaving vendor-unsupported hardware and software that cannot receive vulnerability fixes. | [NIST f7](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-12/Guide%20to%20Operational%20Technology%20Security%20-%20NIST%20SP%20800-82.md), [f8](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-12/Guide%20to%20Operational%20Technology%20Security%20-%20NIST%20SP%20800-82.md) | Federal guidance (Rev. 3, 2023); no age distribution or prevalence |
| **Some endpoints cannot take added security.** "Adding resources or features may not be possible". | [NIST f9](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-12/Guide%20to%20Operational%20Technology%20Security%20-%20NIST%20SP%20800-82.md) | Same; no count of affected assets |
| **English water OT near 30 years old.** South Staffs reports encountering OT "approaching 30 years of age". | [South Staffs f1](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-12/Capital%20investment%20to%20deliver%20a%20class%20leading%20service%20-%20South%20Staffs%20Water%20A29.md) | Operator observation in its 2020–25 business plan; no average or prevalence; publication date unverified |
| **A large relay fleet averages 27 years.** PG&E reports "approximately 14,985 distribution electromechanical relays". About 2,408 are transformer-protection relays averaging 27 years. | [PG&E f1](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-11/PG%20and%20E%202023%20General%20Rate%20Case%20-%20Distribution%20Relay%20and%20Station%20Battery%20Replacement.md) | Utility rate-case testimony (2021); one utility. Electromechanical relays run no software to patch (organizer inference) |
| **Columbus: a nine-year SCADA platform.** The Dublin Road system was "installed in 2016." and expected to reach likely end of life after nine years. | [Columbus f1](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-12/Dublin%20Road%20Water%20Plant%20automation%20upgrade%20-%20Columbus%20Ordinance%200864-2025.md) | Operator's justification in a 2025 ordinance |
| **DeKalb: 2014 SCADA on unsupported software.** SCADA was last updated in 2014, runs on unsupported Windows 7 and uses PLC equipment "discontinued since 2018". | [DeKalb f1](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-12/DeKalb%20water%20SCADA%20upgrade%20-%20Resolution%202025-067.md) | Operator memo supporting a spending request (June 2025); discontinuation alone does not show that firmware fixes are unavailable |

**Planning lives and refresh intervals (judgments, not observed survival)**

| Fact | Sources | How well established |
|---|---|---|
| **SCADA servers and software: 5–7 years (Columbus).** Columbus describes SCADA software and hardware as "typically upgraded every 5 to 7 years" to keep support and compatibility. | [Columbus v1](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-12/Dublin%20Road%20Water%20Plant%20automation%20upgrade%20-%20Columbus%20Ordinance%200864-2025.md) | Local professional judgment; no sample |
| **Control panels and telemetry: 15 years (Clayton).** The plan puts "control panels at 15 years." SCADA communications also get 15-year planning lives. Lives across its 1,367-asset inventory rest on "professional judgement". | [Clayton f2](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-12/Water-Wastewater%20Asset%20Management%20Plan%20-%20Village%20of%20Clayton%202026.md), [f1](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-12/Water-Wastewater%20Asset%20Management%20Plan%20-%20Village%20of%20Clayton%202026.md) | Small-utility planning assumptions (February 2026), not measured failures; the inventory covers all assets, not just OT |
| **Water-system upgrades: 15–20 years (DeKalb staff).** Staff describe upgrades as typically occurring every "15-20 years". | [DeKalb v1](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-12/DeKalb%20water%20SCADA%20upgrade%20-%20Resolution%202025-067.md) | Local generalisation; differs from DeKalb's own 2014 SCADA update |
| **Substation automation: 15–20 years (CIGRE survey).** Most utility respondents put proprietary automation lives at "15-20 years"; 30% of vendors say 10–15. Most utilities and vendors give IEC 61850 systems 15–20 years. | [CIGRE v1](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-12/Experience%20concerning%20availability%20and%20reliability%20of%20digital%20substation%20automation%20systems%20-%20CIGRE%20B5.42.md) | Survey before 2017 (TB 687), retold in 2023 by participants; judgments, not observed survival; no sampling detail |
| **Remaining life at San Bernardino wastewater.** 607 of 913 assessed wastewater I&C assets (66.5%) have remaining useful life "less than 10 years". The plan's scope is 87 facilities and "2,031 combined assets across WR and WU divisions". | [San Bernardino f2](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-12/Non-Confidential%20SCADA%20Master%20Plan%20Summary%20-%20San%20Bernardino%202026.md), [f1](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-12/Non-Confidential%20SCADA%20Master%20Plan%20Summary%20-%20San%20Bernardino%202026.md) | Consultant assessment, August 2026; internally consistent; remaining life is not patch status. Water-side figures conflict (see Contradictions; [f3](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-12/Non-Confidential%20SCADA%20Master%20Plan%20Summary%20-%20San%20Bernardino%202026.md)) |

**Why old equipment stays in service**

| Fact | Sources | How well established |
|---|---|---|
| **Parts and support disappear.** In October 2015, Rochelle's ABB relays had been "discontinued by ABB about ten years ago", and "replacement parts are no longer being manufactured". 75% of CIGRE utility and vendor respondents cite "difficulty in finding spare parts" at disposal or refurbishment. | [Rochelle f2](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-12/Rochelle%20City%20Council%20minutes%20-%2013%20October%202015.md), [CIGRE f1](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-12/Experience%20concerning%20availability%20and%20reliability%20of%20digital%20substation%20automation%20systems%20-%20CIGRE%20B5.42.md) | Minutes read by a parallel reader only; pre-2017 survey with no asset denominator; discontinuation age is not installation age |
| **Patches available but withheld; unsupported OT kept.** GAO interviewees called legacy controls "still reliable but not easy to change". Available patches may be withheld because installing them risks interrupting water service. Operators keep manufacturer-unsupported OT because it "would be expensive to replace". | [GAO f4](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-12/EPA%20Water%20and%20Wastewater%20Cybersecurity%20Strategy%20-%20GAO-24-106744.md), [f5](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-12/EPA%20Water%20and%20Wastewater%20Cybersecurity%20Strategy%20-%20GAO-24-106744.md) | Congressional audit interviews (2023–24); selected utilities; no asset fraction |
| **Small systems lack specialists.** Small and medium water systems consulted had "little or no cybersecurity expertise". | [GAO f6](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-12/EPA%20Water%20and%20Wastewater%20Cybersecurity%20Strategy%20-%20GAO-24-106744.md) | Same; not a prevalence estimate |
| **Failing legacy links push staff to manual work.** DeKalb's communications failures require staff to "take over manual operations". | [DeKalb f2](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-12/DeKalb%20water%20SCADA%20upgrade%20-%20Resolution%202025-067.md) | Operator account; no frequency or service loss |
| **Supportability can be scored.** South Staffs's register rates support, spares, compatibility and functionality, asking "whether the product is still supported". Workshops add criticality and consequences. | [South Staffs f2](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-12/Capital%20investment%20to%20deliver%20a%20class%20leading%20service%20-%20South%20Staffs%20Water%20A29.md) | Operator method, 2020–25 plan (PR19/AMP7, not current funding) |
| **Kept on the vendor's advice.** Clayton's LS-1A telemetry, installed in 2006, had a $17,000 FYE2023 replacement allocation. The service vendor judged it comparable to newer systems and said newer equipment is readily available. The plan now recommends keeping it "until system failure". | [Clayton f4](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-12/Water-Wastewater%20Asset%20Management%20Plan%20-%20Village%20of%20Clayton%202026.md) | The plan's own recommendation, reporting vendor advice; no tested replacement time |

**Replacement projects: lead time and cost**

| Fact | Sources | How well established |
|---|---|---|
| **DeKalb: 18–24 months, plant by plant.** The full upgrade would take "18–24 months" from its start, addressing each plant and well individually. | [DeKalb f3](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-12/DeKalb%20water%20SCADA%20upgrade%20-%20Resolution%202025-067.md) | Project forecast (June 2025); no completion record |
| **Columbus: two years by contract.** Substantial completion "within 730 calendar days" of notice to proceed; final completion within 760. | [Columbus f2](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-12/Dublin%20Road%20Water%20Plant%20automation%20upgrade%20-%20Columbus%20Ordinance%200864-2025.md) | Contract terms in the enacted ordinance; not observed |
| **DeKalb's cost and funding.** Staff request "$606,000", or $666,600 with contingency. This would exhaust the designated capital fund and draw on surplus watermain funds. | [DeKalb f4](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-12/DeKalb%20water%20SCADA%20upgrade%20-%20Resolution%202025-067.md) | Budget proposal; the resolution copy is unsigned, so adoption is not shown |
| **Columbus's cost.** The award is "$4,572,980.00," including a 20% construction contingency. One bid was received. | [Columbus f3](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-12/Dublin%20Road%20Water%20Plant%20automation%20upgrade%20-%20Columbus%20Ordinance%200864-2025.md) | Procurement record; a large plant |
| **San Bernardino's programme.** $84 million is proposed over "FY 2026/27 – FY 2035/36", about $3.8–11.4 million a year. | [San Bernardino f4](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-12/Non-Confidential%20SCADA%20Master%20Plan%20Summary%20-%20San%20Bernardino%202026.md) | Roadmap estimate; covers communications, security, platforms and instrumentation, so not a per-device price; funding not shown |
| **Clayton's deferral.** A $96,000 whole-station replacement at West Union was "deferred in FY2024" because of loan repayment and operating costs. Replacement in FY2027 depends on reserves. | [Clayton f3](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-12/Water-Wastewater%20Asset%20Management%20Plan%20-%20Village%20of%20Clayton%202026.md) | Municipal history; one small system; the station price covers pumps and plant, not just controls |
| **Rochelle's electric SCADA refresh.** Electric SCADA was last upgraded "five years ago". In 2015 the council authorised an $83,976 refresh for monitoring, PJM integration and breaker controls. | [Rochelle f1](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-12/Rochelle%20City%20Council%20minutes%20-%2013%20October%202015.md) | Historical minutes; the relay project's cost is withheld because figures conflict |

**What the water sector knows about its own base**

| Fact | Sources | How well established |
|---|---|---|
| **Most respondents lacked a full OT inventory (2021).** Of "606 responses", 30.5% said they had "identified all OT-networked assets"; another 22.5% were working on it. | [WSCC f1](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-12/Water%20and%20Wastewater%20Systems%20Cybersecurity%20-%202021%20State%20of%20the%20Sector.md), [f2](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-12/Water%20and%20Wastewater%20Systems%20Cybersecurity%20-%202021%20State%20of%20the%20Sector.md) | Voluntary self-report, April 2021; counts respondents, not devices |
| **Small OT security budgets.** 44.8% reported "less than 1% of budget to OT cybersecurity". | [WSCC f3](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-12/Water%20and%20Wastewater%20Systems%20Cybersecurity%20-%202021%20State%20of%20the%20Sector.md) | Same |
| **The EPA OIG exposure figure is not an OT denominator.** The OIG screened "public-facing networks" at 1,062 systems serving "50,000 people or greater". "97 drinking water systems" had high or critical findings. | [EPA OIG f1](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-12/Cybersecurity%20Concerns%20Related%20to%20Drinking%20Water%20Systems%20-%20EPA%20OIG%2025-N-0004.md), [f3](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-12/Cybersecurity%20Concerns%20Related%20to%20Drinking%20Water%20Systems%20-%20EPA%20OIG%2025-N-0004.md) | |

### Relative lifecycle costs and obsolescence models

- **Muhlheim et al.** The model “determines a relative cost instead of an absolute cost” (manuscript p.4, published p.496). Discrete-event simulation tracks failure, spares, repair, obsolescence, shelf-life refurbishment and replacement; common costs are treated as cancelling between scenarios. Original method, 2019. [Development of an Obsolescence Cost Model for Nuclear Power Plants f1](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-16/Nuclear%20Obsolescence%20Cost%20Model%20-%20Muhlheim%20and%20others%202019.md)

### How long equipment stays installed

- BC Hydro's March 2022 EMS application records GE software advancing from version 2.3 implemented in 2008 to version 3.0 in 2017. Its two redundant control centres receive identical live data; centre count does not establish independent software supply. [BC Hydro 2022 f2](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-17/BC%20Hydro%202022%20EMS%20application%20-%20GE%20software%20across%20two%20control%20centres.md)

## Views

| Who | View | Weight | Source |
|---|---|---|---|
| NIST | Tailor legacy protections. Consider compensating controls when endpoints cannot support them. | Federal guidance on mechanisms; no effectiveness data | [NIST v4](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-12/Guide%20to%20Operational%20Technology%20Security%20-%20NIST%20SP%20800-82.md) |
| GAO | Improvements are deferred because of continuous-service requirements, compatibility worries, staff shortages and competing regulated spending. | Independent auditor; interviews, not a census | [GAO v2](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-12/EPA%20Water%20and%20Wastewater%20Cybersecurity%20Strategy%20-%20GAO-24-106744.md) |
| Carollo Engineers (San Bernardino's consultant) | Build foundations first (SCADA, communications, cybersecurity, instrumentation), then facilities. Prioritise by age, criticality, obsolescence, maintainability and consequence. | Consultant with a planning interest; a sequence, not evidence that interim protection must wait ten years | [San Bernardino v1](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-12/Non-Confidential%20SCADA%20Master%20Plan%20Summary%20-%20San%20Bernardino%202026.md) |
| South Staffs Water | Renew proactively where "unsupported or incompatible control systems" carry large service consequences. | Regulated operator justifying spending | [South Staffs v1](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-12/Capital%20investment%20to%20deliver%20a%20class%20leading%20service%20-%20South%20Staffs%20Water%20A29.md) |
| Justin Netzer (DeKalb utility superintendent) | Do the full upgrade with a contingency, because of support problems, integration and reliability. | Operator requesting money; benefits not verified after delivery | [DeKalb v2](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-12/DeKalb%20water%20SCADA%20upgrade%20-%20Resolution%202025-067.md) |
| Development Authority of the North Country (for Clayton) | Treat lives as planning guides, adjusted for condition. Keep the telemetry; replace the over-life station when reserves allow. | Small-utility planner | [Clayton v1](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-12/Water-Wastewater%20Asset%20Management%20Plan%20-%20Village%20of%20Clayton%202026.md) |
| Rochelle staff | Replace relays together with communications and SCADA changes, funded from a postponed transmission project. | Historical (2015) | [Rochelle v1](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-12/Rochelle%20City%20Council%20minutes%20-%2013%20October%202015.md) |
| Petrini and Loken (Terna, Statnett; CIGRE B5.42) | Validate new systems carefully, and keep experienced operators' knowledge. | Transmission practitioners | [CIGRE v2](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-12/Experience%20concerning%20availability%20and%20reliability%20of%20digital%20substation%20automation%20systems%20-%20CIGRE%20B5.42.md) |
| Water Sector Coordinating Council | Utilities need technical assistance and federal financing. | Sector coalition seeking support | [WSCC v1](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-12/Water%20and%20Wastewater%20Systems%20Cybersecurity%20-%202021%20State%20of%20the%20Sector.md) |

No high-weight organisation (IFP, IAPS, Coefficient Giving and the like) addresses installed OT lifecycles in the library.

**Where they agree.**
- Support status and consequence, not age alone, should drive renewal (South Staffs, Carollo, Clayton).
- Replacement is a multi-year project bundled with communications and integration, not a device swap (DeKalb, Columbus, San Bernardino, Rochelle).
- Interim protection is legitimate while assets wait (NIST v4; Clayton keeps working equipment).

**Where they disagree.**
- **How urgent over-life equipment is.** Clayton keeps working telemetry past its planning life. DeKalb and South Staffs press to renew unsupported systems.
- **Lifetimes.** CIGRE's vendors give shorter lives (10–15 years) than its utilities (15–20).
- **Refresh interval.** Columbus says 5–7 years; DeKalb and CIGRE say 15–20. Organizer inference: these mostly describe different layers (servers and software against whole systems), not a real disagreement.

## Contradictions

- **San Bernardino's water figures disagree with themselves.** Table 2 and p. 3 give 1,030 of 1,118 water assets at 82.1%; p. 2 says approximately 92%. Unresolved: use only the wastewater figure (66.5%), which is consistent.
- **San Bernardino's risk table looks transposed.** The full-text pass found that Table 2's risk-category counts sum to 914 for one division and 1,119 for the other. These are near the other division's totals, which suggests the rows are swapped. This is the full-text pass's inference, not the report's statement. The cover says FINAL while the body headers say DRAFT.
- **Clayton's West Union controls: five or eight years past life?** The narrative says five years beyond estimated life. Table 7 (p. 13) gives the transducer, bought in 2003 with a 15-year life, −8 years remaining. The full-text pass corrected the note. Trust the table, which dates the asset; the note says the narrative figure was probably carried over from an earlier edition.
- **Clayton's "until system failure".** It was first read as the vendor's words. It is the plan's own recommendation after consulting the vendor (full-text correction, same log).
- **DeKalb's change-order figures.** The resolution's title says change orders "up to $666,600" (the total ceiling), its third recital says $66,600 and §2 says $66,000. This topic uses the staff request: $606,000, or $666,600 with contingency ([DeKalb f4](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-12/DeKalb%20water%20SCADA%20upgrade%20-%20Resolution%202025-067.md)). The agenda copy is unsigned, so adoption is not shown.
- **DeKalb's interval against its own dates.** Staff's 15–20-year upgrade interval ([DeKalb v1](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-12/DeKalb%20water%20SCADA%20upgrade%20-%20Resolution%202025-067.md)) sits beside a SCADA update only eleven years earlier, in 2014 ([f1](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-12/DeKalb%20water%20SCADA%20upgrade%20-%20Resolution%202025-067.md)). The note separates facilities about twenty years old from the SCADA layer.
- **Columbus's stated interval against its practice.** Staff say SCADA is "typically upgraded every 5 to 7 years" ([Columbus v1](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-12/Dublin%20Road%20Water%20Plant%20automation%20upgrade%20-%20Columbus%20Ordinance%200864-2025.md)); the system installed in 2016 was expected to reach end of life after nine years, and its replacement was authorised in 2025 ([f1](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-12/Dublin%20Road%20Water%20Plant%20automation%20upgrade%20-%20Columbus%20Ordinance%200864-2025.md)). Organizer inference: practice ran longer than the stated interval, and the old system stays in use through a two-year project.
- **Rochelle's relay cost.** The minutes and the synopsis give inconsistent amounts, so the note withholds the figure.
- **The EPA OIG figure as a legacy baseline.** The red team cited the OIG screening as an exposure baseline. codex-1's reread shows it covers public-facing networks at large systems only ([EPA OIG f3](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-12/Cybersecurity%20Concerns%20Related%20to%20Drinking%20Water%20Systems%20-%20EPA%20OIG%2025-N-0004.md)). The 9.1% is not a share of installed OT, small utilities or unpatchable assets.
- **One lifetime number does not exist.** Columbus's nine years, NIST's 10–15 (components) and over 20 (systems), Clayton's 15, CIGRE's 15–20, PG&E's 27-year average and South Staffs's near-30 mix planning lives with actual ages, and different layers. Unresolved by design: keep them apart.

## Key numbers

- OT component life: "10 to 15 years and sometimes longer"; IT about 3–5 years (NIST guidance, not a census) ([NIST f7](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-12/Guide%20to%20Operational%20Technology%20Security%20-%20NIST%20SP%20800-82.md)).
- OT system life: can "exceed 20 years" ([NIST f8](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-12/Guide%20to%20Operational%20Technology%20Security%20-%20NIST%20SP%20800-82.md)).
- PG&E distribution electromechanical relays: about 14,985; about 2,408 transformer-protection relays averaging 27 years (one utility, 2021) ([PG&E f1](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-11/PG%20and%20E%202023%20General%20Rate%20Case%20-%20Distribution%20Relay%20and%20Station%20Battery%20Replacement.md)).
- SCADA software and hardware refresh: 5–7 years, staff judgment at Columbus; the platform there was installed in 2016 and its replacement authorised in 2025, nine years on ([Columbus v1](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-12/Dublin%20Road%20Water%20Plant%20automation%20upgrade%20-%20Columbus%20Ordinance%200864-2025.md), [f1](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-12/Dublin%20Road%20Water%20Plant%20automation%20upgrade%20-%20Columbus%20Ordinance%200864-2025.md)).
- Control panels and SCADA communications: 15-year planning life at a village with a water population of 2,079 (Clayton) ([Clayton f2](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-12/Water-Wastewater%20Asset%20Management%20Plan%20-%20Village%20of%20Clayton%202026.md), [f1](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-12/Water-Wastewater%20Asset%20Management%20Plan%20-%20Village%20of%20Clayton%202026.md)).
- Proprietary substation automation: "15-20 years" for most utility respondents; 10–15 for 30% of vendors (pre-2017 survey) ([CIGRE v1](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-12/Experience%20concerning%20availability%20and%20reliability%20of%20digital%20substation%20automation%20systems%20-%20CIGRE%20B5.42.md)).
- Spare parts hard to find: 75% of utility and vendor respondents (same survey, no asset denominator) ([CIGRE f1](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-12/Experience%20concerning%20availability%20and%20reliability%20of%20digital%20substation%20automation%20systems%20-%20CIGRE%20B5.42.md)).
- San Bernardino wastewater I&C with remaining life under 10 years: 607/913 = 66.5% ([San Bernardino f2](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-12/Non-Confidential%20SCADA%20Master%20Plan%20Summary%20-%20San%20Bernardino%202026.md)).
- Replacement lead time once started: 18–24 months (DeKalb forecast); 730 days to substantial completion, 760 to final (Columbus contract) ([DeKalb f3](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-12/DeKalb%20water%20SCADA%20upgrade%20-%20Resolution%202025-067.md), [Columbus f2](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-12/Dublin%20Road%20Water%20Plant%20automation%20upgrade%20-%20Columbus%20Ordinance%200864-2025.md)).
- Replacement costs: $606,000 (DeKalb, treatment plants and wells); $4,572,980 (Columbus, one large plant, one bid); $84 million over ten fiscal years, $3.8–11.4 million a year (San Bernardino, 87 facilities); $96,000 deferred (Clayton, one lift station) ([DeKalb f4](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-12/DeKalb%20water%20SCADA%20upgrade%20-%20Resolution%202025-067.md), [Columbus f3](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-12/Dublin%20Road%20Water%20Plant%20automation%20upgrade%20-%20Columbus%20Ordinance%200864-2025.md), [San Bernardino f4](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-12/Non-Confidential%20SCADA%20Master%20Plan%20Summary%20-%20San%20Bernardino%202026.md), [Clayton f3](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-12/Water-Wastewater%20Asset%20Management%20Plan%20-%20Village%20of%20Clayton%202026.md)).
- Water utilities with a complete OT-networked asset inventory: 30.5% of 606 respondents, April 2021 ([WSCC f2](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-12/Water%20and%20Wastewater%20Systems%20Cybersecurity%20-%202021%20State%20of%20the%20Sector.md)).
- Water utilities spending under 1% of budget on OT cybersecurity: 44.8% of respondents ([WSCC f3](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-12/Water%20and%20Wastewater%20Systems%20Cybersecurity%20-%202021%20State%20of%20the%20Sector.md)).

## Open questions

- No `Q-` note in `20 knowledge/` bears directly on this.
- Agenda item (Cyber and infrastructure resilience): "How much of the installed operational-technology base, especially at water systems and small utilities, cannot be patched or replaced soon, and what are its replacement cycles?" (covered 2026-10-12; this note). The library answers the cycles half, locally. It has no national share.
- codex-1 follow-ups:
  - What fraction of small-water controllers has no supported fix and no feasible replacement within one or three years, after allowing for compensating controls?
- What does "soon" mean: one year, three years or the next capital cycle? Each gives a different share.
- How well do interim protections (segmentation, removing remote access, manual fallback, engineering protections) cover assets waiting for renewal?
- Did DeKalb and Columbus finish on their forecast schedules?

## Gaps

- No representative inventory by system size and device class, linked to vendor support, patch availability, patch windows and replacement lead time.
- No observed completion or downtime record for DeKalb or Columbus. San Bernardino's funding and adoption are unknown.
- The library's full texts leave out the detail:
  - DeKalb pp. 7–29 (contractor proposals) are image-only and untranscribed;
  - DeKalb's SCADA and PLC vendor and product names were omitted;
  - Clayton's 39-page asset inventory (Appendices A–C) was omitted as raw data.
  So no age distribution can be rebuilt from the library copies.
- Leads named by codex-1, not read in full:
  - Boone FY2023–2027 capital plan, project 15WTR-001 (20-year SCADA, used parts, funding delay; indexed excerpt only);
  - El Dorado Irrigation District 2024–2028 capital plan (15-year PLC life, rolling replacement budget; indexed passage only);
  - San Bernardino's 2020 Water Reclamation Plant Master Plan (remaining-life figures and an explicit supportability exclusion);
  - CIGRE WG B5.81 terms of reference on obsolescence management for protection, automation and control (found, not read);
  - CIGRE Technical Brochure 687 in full (paid; only the catalogue read).
- Screened but not kept: AWWA's Windows 10 sunset guidance (no installed-base estimate); CISA's FY2021 water Cyber Risk Summary (TLP:AMBER, not read); ARC installed-DCS age statistics and vendors' cycle claims (not original water inventories).
- No current English water data: the South Staffs plan is for 2020–25 (AMP7), not AMP8.

## Sources

- [Authorizing the Award of a Contract to Tri-R Systems Inc. to Upgrade the Supervisory Control and Data Acquisition (SCADA) System — Resolution 2025-067](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-12/DeKalb%20water%20SCADA%20upgrade%20-%20Resolution%202025-067.md) · tier 1 · report · 2025
- [Critical Infrastructure Protection: EPA Urgently Needs a Strategy to Address Cybersecurity Risks to Water and Wastewater Systems](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-12/EPA%20Water%20and%20Wastewater%20Cybersecurity%20Strategy%20-%20GAO-24-106744.md) · tier 1 · report · 2024
- [Guide to Operational Technology (OT) security](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-12/Guide%20to%20Operational%20Technology%20Security%20-%20NIST%20SP%20800-82.md) · tier 1 · report · 2023
- [PG&E 2023 General Rate Case: Electric Distribution Relay and Station Battery Replacement](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-11/PG%20and%20E%202023%20General%20Rate%20Case%20-%20Distribution%20Relay%20and%20Station%20Battery%20Replacement.md) · tier 1 · report · 2022
- [Technical Memorandum 14.1: Non-Confidential SCADA Master Plan Summary](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-12/Non-Confidential%20SCADA%20Master%20Plan%20Summary%20-%20San%20Bernardino%202026.md) · tier 1 · report · 2026
- [Water/Wastewater Asset Management Plan — Village of Clayton](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-12/Water-Wastewater%20Asset%20Management%20Plan%20-%20Village%20of%20Clayton%202026.md) · tier 1 · report · 2026
- [BC Hydro Energy Management System Upgrade Project — Public Application, Exhibit B-1](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-17/BC%20Hydro%202022%20EMS%20application%20-%20GE%20software%20across%20two%20control%20centres.md) · tier 2 · report · 2022
- [Development of an Obsolescence Cost Model for Nuclear Power Plants](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-16/Nuclear%20Obsolescence%20Cost%20Model%20-%20Muhlheim%20and%20others%202019.md) · tier 2 · report · 2019
- [Management Implication Report: Cybersecurity Concerns Related to Drinking Water Systems](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-12/Cybersecurity%20Concerns%20Related%20to%20Drinking%20Water%20Systems%20-%20EPA%20OIG%2025-N-0004.md) · tier 2 · report · 2024
- [Water and Wastewater Systems Cybersecurity: 2021 State of the Sector](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-12/Water%20and%20Wastewater%20Systems%20Cybersecurity%20-%202021%20State%20of%20the%20Sector.md) · tier 2 · report · 2021
- [Appendix A29: Capital investment to deliver a class-leading service](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-12/Capital%20investment%20to%20deliver%20a%20class%20leading%20service%20-%20South%20Staffs%20Water%20A29.md) · tier 3 · report · undated
- [Dublin Road Water Plant Automation Upgrade — Columbus Ordinance 0864-2025](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-12/Dublin%20Road%20Water%20Plant%20automation%20upgrade%20-%20Columbus%20Ordinance%200864-2025.md) · tier 3 · legislation · 2025
- [Experience concerning availability and reliability of Digital Substation Automation Systems (DSAS) based on CIGRE Working group B5.42](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-12/Experience%20concerning%20availability%20and%20reliability%20of%20digital%20substation%20automation%20systems%20-%20CIGRE%20B5.42.md) · tier 3 · article · 2023
- [Rochelle City Council Meeting Minutes — October 13, 2015](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-12/Rochelle%20City%20Council%20minutes%20-%2013%20October%202015.md) · tier 3 · report · 2015
