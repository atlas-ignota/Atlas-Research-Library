---
type: research-report
source: chatgpt-deep-research
title: "Grid Cyber-Resilience Evidence Review: Generation Controls, EMS Concentration, SHIELD, and Long Outages"
issued: 2026-10-17
imported: 2026-10-17
areas: ["Cyber and infrastructure resilience"]
agenda-prompt: 64
found-by: "codex-1"
written-by: "ChatGPT deep research; source check by gpt-6"
status: unreviewed
standing: noncanonical
---

# Grid Cyber-Resilience Evidence Review: Generation Controls, EMS Concentration, SHIELD, and Long Outages

## Source check

Matched to agenda/deep-research.md prompt 64, run 2026-10-17. Thirteen key claims checked against original sources. All 55 unique lost citation tokens were inventoried; many generic references could not be identified exactly. This is a source check, not a plant inspection or a new field-strategy answer.

### Verified, with scope limits

1. [ABB 800 Series](https://new.abb.com/power-generation/segments/turbine-control/turbine-specialty-modules/800-series-turbine-modules) supports integrated/standalone hardwired interfaces, while retaining PC software configuration. New [[ABB 800 Series turbine modules - Integration and hardwired interfaces]].
2. [Siemens SSA-857368](https://cert-portal.siemens.com/productcert/html/ssa-857368.html) supports T3000 privilege-escalation surface and version-specific remedies, not a demonstrated independent-trip bypass. New [[Omnivise T3000 vulnerabilities - Siemens SSA-857368]].
3. [Newton-Evans's public study page](https://www.newton-evans.com/product/the-world-market-study-of-scada-ems-dms-and-oms-in-electric-utilities-2017-2019/) describes electricity end-user coverage, not a control-centre census; does not independently reproduce82%. Existing [[Newton-Evans 2017 control-system study - public vendor-question locator]].
4. [NERC 2019 report](https://www.nerc.com/globalassets/programs/compliance/supply-chain-risk-mitigation-program/resource-documents/nerc-supply-chain-final-report-20190517.pdf) contains the82% statement. The underlying installed-system denominator remains unreproduced. Existing [[NERC supply chain risks - EMS concentration claim 2019]].
5. [H.R.668 action XML](https://www.govinfo.gov/bulkdata/BILLSTATUS/112/hr/BILLSTATUS-112hr668.xml) ends at February 18, 2011 subcommittee referral. Existing [[SHIELD Act - H R 668 introduced 2011]].
6. [H.R.2417 action XML](https://www.govinfo.gov/bulkdata/BILLSTATUS/113/hr/BILLSTATUS-113hr2417.xml) ends at June 21, 2013 subcommittee referral. Existing [[SHIELD Act - H R 2417 introduced 2013]]. Neither record establishes why legislation failed.
7. [EAGLE-I descriptor](https://www.nature.com/articles/s41597-024-03095-5) supports 15-minute county aggregation/2022 coverage, not individual continuous outages. Existing [[EAGLE-I county outage data descriptor 2014-2022]].
8. [Thermostat manuscript](https://eta-publications.lbl.gov/sites/default/files/meier_et_al_tracking_power_outages_v5.pdf) supports 1,204 Florida devices and explicitly lacks matched ground-truth validation. New [[Connected thermostats to track large power outages - Meier 2019]].

### Partial, contradicted, or historical

9. [Emerson 2019 article](https://www.emersonautomationexperts.com/2019/industry/power-generation/ovation-turbine-overspeed-protection/) supports configurable digital setpoints and hydraulic trip functions. It does not establish that every Ovation trip resides in the ordinary main controller. Existing 2017 datasheet is more precise, so article skipped as a low-novelty repeat.
10. Report's missing-WGA-letter gap is already closed by the [public September 6, 2017 letter](https://www.king.senate.gov/imo/media/doc/09-18-2017%20Securing%20Energy%20Infrastructure%20Letter%20Western%20Governors.pdf). Filename date differs; source date is September 6. Existing [[Western Governors support S 79 - September 2017 letter]].
11. Delaware's cumulative CELID8 definition is supported by the [2006 final rule](https://archive.regulations.delaware.gov/register/september2006/final/10%20DE%20Reg%20576%2009-01-06.htm). Its through 2012 clause makes present enforceability unverified; current code page could not be read. New [[Delaware reliability rule 2006 - Cumulative CELID8]].
12. [Do 2023](https://www.nature.com/articles/s41467-023-38084-6) abstract says 520 million annual customer-hours but Results says 5.2 million, while Louisiana alone exceeds52 million. Report follows abstract but source internally conflicts; no silent correction. New [[Spatiotemporal power outages climate and vulnerability - Do 2023]].
13. **Weather denominator contradicted:** that paper's62.1% is of outage county-days in a restricted subset, not17,484 outage episodes. The abstract itself uses broader shorthand; Results supplies the proper denominator.

### Sources already held and unresolved

GE/ABB/Woodward manuals, Mark VIeS, Ovation advisory, EAGLE-I and SHIELD histories were located and not duplicated; finding a held note is not a fresh complete reading. Exact references for several product pages, CIP-002approval/current versions, protection IED advisories, South Carolina CELID filings, NIST/ORNL AMI cases and a grid-cascade review remain unresolved. Lin Sheng's2013 SPPAoverspeed paper was found only at abstract level and retained as a lead. No direct named SHIELD opposition letter, installed protection census, independently reproduced EMS share or national customer-by-customer 24/72/168-hour baseline was established. Detailed recovery inventory is in the lane log.

## Imported report

Answers deep-research prompt: 64. Grid: power-plant control systems, concentration of control-centre software, the fate of the SHIELD Act, and customers' long outages

## Executive summary

This review addresses the four evidentiary questions in the uploaded workshop brief, whose policy objective is to keep sophisticated cyber-induced U.S. grid outages to days rather than weeks, with particular interest in hardware/software separation at high-consequence assets and a 72-hour restoration target. The brief also identifies the principal evidence already in hand and the gaps this research was meant to fill.

**Generating plants are not well described by a binary “protected by the DCS” versus “protected independently of the DCS” model.** The architecture is product- and installation-specific. ABB and Woodward publish especially clear evidence of protection products that can operate as separate hardware: ABB's TP800 can be integrated with Symphony Plus or used standalone with only hardwired interfaces, while Woodward describes its ProTech line as standalone SIL-certified turbine-safety systems.  GE similarly offers a distinct Mark VIeS safety platform in addition to the Mark VIe control system, but GE's ordinary Mark VIe material also describes turbine control and protection as functions of the integrated Mark VIe platform.  Emerson explicitly sells electronic overspeed protection as an Ovation turbine-control application; its own engineering description places configurable overspeed logic in the control system while a hydraulic dump manifold is the final shutdown element.  Siemens Energy's materials establish extensive integration of plant and turbine control in T3000 and separately advertise machinery-protection products, but the sources located do **not** establish that every T3000-equipped unit has an overspeed trip that remains physically and logically independent of T3000.

There is therefore **no defensible platform-wide statement that the named plant systems have software-proof last-line trips**. The strongest conclusion the documentation supports is that independent protection *can* be built, and in some product families is explicitly sold, but whether it actually exists must be established per generating unit from trip-chain drawings, safety-controller configuration, trip-solenoid wiring, power supplies, network interfaces, and maintenance/test procedures. The distinction is important because the control platforms themselves have had cybersecurity exposures: Siemens has published T3000 security advisories; CISA published an Ovation advisory in 2024; Woodward's own security bulletin placed MicroNet Plus and MicroNet TMR high in its Urgent/11 remediation priority; and CISA has documented vulnerabilities in separate generator/protection IED families such as ABB Relion and Siemens SIPROTEC.

**The public evidence located does not independently substantiate “two vendors have 82% of installed North American EMS.”** Newton-Evans unquestionably has a long-running survey program covering EMS/SCADA/DMS/OMS, but the public portions of its 2017–2019 study say the North American survey represented about one-third of end users and identify numerous vendors; they do not publish a two-vendor, 82%-of-installed-systems calculation.  Public Newton-Evans material often measures planned purchases, replacements, upgrades, market value, or survey respondents—denominators that cannot legitimately be substituted for installed EMS control centers.  I found no DOE, FERC, GAO, or national-laboratory public dataset that provides a vendor-by-vendor census of installed North American transmission EMS. Consequently, the NERC 82% statement should remain labeled **“NERC-reported, underlying installed-base denominator not independently reproduced”** unless the underlying EPRI/Newton-Evans data can be produced.

**Both SHIELD bills stopped after referral; that fact is much better documented than the reason they stopped.** GovInfo records H.R. 668 in the 112th Congress and H.R. 2417 in the 113th Congress as introduced and referred to House committees; neither became law.  I did **not** locate a direct NERC, EEI, APPA, or NRECA letter saying “we oppose H.R. 668” or “we oppose H.R. 2417,” nor enough primary evidence to attribute the bills' failure to any particular stakeholder. That distinction should be preserved. The uploaded brief likewise notes that the direct opposition letter was the missing item in the pre-existing record.

**There is still no national customer-by-customer baseline for 24-, 72-, or 168-hour interruptions in the material located.** Some regulators do require customer-tail metrics. Delaware's rule is particularly revealing: its CELID-8 counts customers whose **cumulative** outage duration exceeds eight hours, while CEMI-8 measures repeated sustained interruptions; that is not the same as counting customers whose *single continuous interruption* lasts eight hours.  South Carolina filings now explicitly include CELID-6 and CEMI-4/CEMI-8 for Duke Energy Carolinas.  By contrast, the widely used EAGLE-I research data are 15-minute **county-level** outage estimates, albeit with reported coverage of 92% of customers by 2022; they cannot identify each customer's continuous outage duration.  A 72-hour policy target therefore needs its own denominator and event definition rather than being inferred from SAIDI, county outage tails, or CELID without checking each jurisdiction's definition.

The practical implication for the October 22 workshop is straightforward: the evidence is strongest for arguing that **common-mode software compromise is a legitimate architecture question that cannot be answered from asset class alone**, while the quantitative premises—especially 82% EMS concentration and the national 72-hour customer baseline—should be presented as unresolved rather than as established measurements.

## Methodology and evidence standards

The search prioritized primary vendor architecture material, CISA and vendor security advisories, current NERC/FERC material, official congressional records, state-regulator dockets and rules, DOE/national-laboratory publications, and peer-reviewed work. Vendor material is treated as evidence of **what a product is designed or marketed to do**, not independent proof that a particular installed plant has that architecture. CISA advisories establish that a product or product family had a reported vulnerability and describe consequences/mitigation; they do not by themselves prove that an exploit can cross into a mechanically independent trip chain.

Four distinctions were enforced throughout:

| Question | Distinction that matters |
|---|---|
| Plant protection | A redundant controller is not necessarily independent; a SIL-rated module is not necessarily air-gapped; and a hardwired trip output does not prove the logic generating it cannot be changed through software. |
| EMS concentration | Purchases, survey responses, installed servers, control centers, entities, and load served are different denominators. |
| Legislative history | A bill receiving no further action is documented fact; an interest group's responsibility for that outcome requires separate direct evidence. |
| Long outages | SAIDI/customer-hours, CELID cumulative duration, a single continuous interruption, outage “events,” county-level affected-customer snapshots, and AMI meter histories are not interchangeable. |

For NERC CIP, the current official NERC page identifies CIP-002-5.1a as the standard for identifying and categorizing BES Cyber Systems according to impact.  FERC approved a newer CIP-002 version in March 2026 that is scheduled to take effect in 2028, so the 2026 workshop should distinguish the presently enforceable standard from the approved future standard.

“Nothing found” below means no sufficiently direct source was located in this research pass; it is not proof that no such document exists.

## Generating-plant control and last-line protection

### What the architecture documents actually establish

The strongest evidence is that **independence is an implementation choice, not an inherent property of a vendor name**.

| Platform / protection family | Source and source type | What the source says | What can safely be concluded |
|---|---|---|---|
| **Siemens Omnivise / SPPA-T3000** | Siemens Energy, *Omnivise T3000 control system* — vendor architecture/product page.  | T3000 is a plant-wide control platform; Siemens describes centralized control, remote access, simulation on T3000 hardware, cybersecurity controls, and thousands of installations. | Strong evidence that substantial plant functions can share one digital platform. It does **not** establish independence of the final turbine trip. |
| **Siemens machinery protection** | Siemens Energy instrumentation-and-controls page — vendor product/service material.  | Siemens separately advertises SPPA-D3000 machinery protection and separate modernization of generator protection and synchronization. | Siemens has separate protection offerings; this is evidence that protection *can* sit outside T3000. It does not establish which U.S. plants use that topology. |
| **SPPA-T3000 overspeed implementation** | Huaneng/Fuzhou paper, *Performance Analysis and Improvement of Over-speed Protection Device of SPPA-T3000 System* — plant/engineering paper, not Siemens marketing.  | The paper analyzes malfunction of an overspeed-protection arrangement associated with SPPA-T3000 and reports simulation-based investigation and retrofit. | Independent evidence that at least one real T3000 implementation had digitally implemented overspeed-protection equipment requiring engineering remediation. It cannot be generalized to all T3000 plants. |
| **GE Mark VIe** | GE Vernova Mark VIe product material — vendor architecture.  | GE describes Mark VIe as combining control, sequencing, diagnostics and protection, with simplex, dual or TMR configurations depending on application. | Redundancy exists inside the platform, but this material does not prove protection is independent of Mark VIe software. |
| **GE Mark VIeS** | GE Vernova Mark VIeS functional-safety material — vendor architecture.  | Mark VIeS is a functional-safety system available as a standalone or plant-wide safety solution, with redundant architectures. | GE offers a distinct safety layer. Whether a Mark VIe generating unit has one, and exactly which shutdowns it controls, is installation-specific. |
| **Emerson Ovation** | Emerson *Steam Turbine Control System* — vendor product page.  | Ovation turbine controls include API 670 electronic overspeed protection and redundant valve positioning. | Overspeed protection is explicitly part of Emerson's turbine-control offering. |
| **Emerson overspeed trip chain** | Emerson Automation Experts, *Ovation Turbine Overspeed Protection* — vendor engineering article.  | Emerson describes electronically detected overspeed, protection setpoints in logic, controller-automated testing and a Testable Dump Manifold that executes the hydraulic trip. | The final energy-isolating element can be hydraulic while the decision to operate it remains digitally configurable. That is materially different from a purely mechanical independent overspeed governor. |
| **ABB Symphony Plus / TP800** | ABB, *800 Series Turbine Modules* — vendor architecture.  | ABB says the TP800 turbine-protection module can be integrated into Symphony Plus/800xA **or** run standalone with hardwired signals as its only interface; ABB also claims functional independence from the rest of the DCS. | This is unusually explicit evidence of a design capable of hardwired-only separation from the DCS. “Functional independence” is nevertheless an ABB claim, not an independent penetration test. |
| **ABB TP01** | ABB Symphony Plus hardware selector — vendor hardware specification.  | TP01 is a SIL3-rated dedicated turbine-protection module implementing overspeed trip/protection, acceleration protection and other turbine-protection functions. | Protection logic can reside on a dedicated specialty module rather than the ordinary process controller. |
| **Woodward main turbine controls** | Woodward, *Steam Turbine Control Solutions* — vendor product page.  | Woodward lists 505/505XT, 5009XT, MicroNet Plus and other programmable turbine controls, with simplex through TMR architectures and plant-system connectivity. | Woodward's governors/controllers are programmable and network-integrable; TMR alone should not be treated as cyber independence. |
| **Woodward standalone protection** | Woodward, *Steam Turbine Protection Solutions* — vendor product page.  | ProTech-GII, ProTech-TPS, ProTech-SX and related products are described as fast-acting, SIL-certified **stand-alone safety systems** for overspeed and other safety functions. | Strong vendor evidence that a completely distinct electronic overspeed layer is available. Actual fleet penetration is not given. |
| **Woodward physical trip element** | Woodward QuickTrip — vendor hardware page.  | QuickTrip is an electro-hydraulic 2-out-of-3 trip block that dumps the turbine's hydraulic trip-oil header, with stated sub-50 ms solenoid action. | Shows a distinct physical final trip element, but the upstream signal source still matters: an attacker who can command every voting input or safety processor may defeat logical independence unless separately constrained. |

A useful policy distinction follows directly from these documents: **hardware redundancy and software independence are separate properties**. GE Mark VIe TMR, ABB TP01 redundancy, and Woodward TMR improve fault tolerance, but a mandate aimed at malicious common-mode software action would have to specify such properties as separate processors, separate writable configuration domains, separate communications paths, independent power where warranted, immutable or physically gated trip thresholds, and a trip output that the main DCS cannot inhibit. The vendor sources do not establish all of those properties merely by saying “TMR,” “SIL3,” or “safety.”

### Security advisories and independent evidence

| Source | Type | Relevant result |
|---|---|---|
| Siemens Energy ProductCERT **SSA-857368** | Vendor security advisory | Siemens disclosed multiple security issues affecting Omnivise T3000, including privilege-escalation issues for which updates or mitigations were provided. This establishes attack surface in the plant-control platform; it does not show bypass of an independent mechanical/electronic trip.  |
| CISA **ICSA-24-158-02 Emerson Ovation**, June 6, 2024 | U.S. government ICS-advisory record | CISA's advisory index confirms a dedicated Ovation security advisory was issued. The index is sufficient to establish the advisory's existence, but the detailed page was not retrievable in this research pass, so I would not infer more specific exploit consequences from it here.  |
| Woodward Security Bulletin **01661, Urgent/11** | Vendor security bulletin tied to US-CERT vulnerability disclosure | |
| Woodward Cybersecurity Support Portal | Vendor security-document repository | Woodward currently publishes dedicated security manuals/upgrade documentation for MicroNet and multiple governor/controller families, confirming that these are cyber-managed programmable systems rather than purely mechanical governors.  |
| CISA **ABB Relion 650/670** | U.S. government ICS advisory | CISA reported remotely exploitable improper-input-validation flaws that could reboot affected Relion protection-and-control devices. These are protection IEDs rather than Symphony Plus DCS controllers.  |
| CISA **Siemens SIPROTEC 5** | U.S. government ICS advisory | CISA reported a 2025 vulnerability in multiple SIPROTEC 5 protection devices that could permit arbitrary commands with physical access. Again, this concerns a dedicated protection family, illustrating that “separate protection relay” is not synonymous with “software-immutable.”  |

I did **not** locate, in the sources reviewed, a government advisory directly demonstrating compromise of GE Mark VIe followed by defeat of a physically independent Mark VIeS/overspeed trip. Nor did I find an independent experiment demonstrating a cyber bypass of ABB's hardwired-only standalone TP800 configuration. Those negative findings matter: vulnerability of the control platform should not be cited as proof that an independent trip can be overridden.

### NERC CIP treatment of generating-plant cyber systems

NERC's current CIP-002 framework does not classify every generating-unit digital control as medium or high impact merely because loss of a generator could be serious. The standard categorizes BES Cyber Systems by their potential adverse impact on reliable BES operation.

One especially relevant Attachment 1 generation criterion covers a generating plant or location with at least **1,500 MW** of aggregate commissioned generation, but assigns medium impact to the **shared BES Cyber Systems** that could, within 15 minutes, adversely affect combinations of units totaling at least 1,500 MW.  The exact wording is important for this proposal: a fleet of individually controlled units does not automatically become a medium-impact shared control system merely because the physical aggregate at a site is large. Other CIP criteria can also apply, so this is not a complete description of generation categorization.

FERC's recent direction has also focused on the possibility that perimeter defenses can be bypassed. FERC first identified a gap in internal network security monitoring and subsequently approved requirements for internal monitoring of high- and medium-impact BES Cyber Systems.  That policy evolution is relevant to a common-mode attack hypothesis, but it still does not convert low-impact unit controllers into medium-impact systems by default.

### Evidence on attacks spanning many generating units

The peer-reviewed and national-laboratory literature clearly treats cyber-physical coupling and cascading failures as a system-level concern. A 2023 review involving NREL researchers describes how cyber-network/power-system interdependence can turn a relatively small initial disruption into cascading physical failures.  Research on photovoltaic farms likewise evaluates attacks at both individual inverter and system level, rather than treating compromised devices as isolated.

What I **did not find** is more specific and arguably more important for the workshop: a well-documented experiment or operational post-mortem in which an adversary used one common conventional-plant control product to drive a large fleet of steam/gas generating units simultaneously through damaging turbine commands. The general cascading-attack literature should therefore not be represented as evidence that such a fleet attack has actually been demonstrated.

The source record supports **plausibility and shared-platform/common-mode concern**, not a measured probability or a demonstrated nationwide turbine fleet kill mechanism.

## EMS market concentration

### The evidence chain behind the 82% claim remains incomplete

The uploaded brief reports that the existing record includes NERC's 2019 statement that two vendors supplied 82% of installed North American EMS, along with an EPRI 2018 market graphic that is anonymized and, in the brief's reading, deals with purchases rather than a census of installations.  The web research here did not uncover a public underlying table that turns those data into a reproducible installed-base numerator and denominator.

That is not a semantic objection. Newton-Evans's own public material demonstrates why the denominator matters.

| Source | Source type | What it actually measures / says | Does it validate 82% of **installed EMS**? |
|---|---|---|---|
| Newton-Evans, *World Market Study of SCADA, EMS, DMS and OMS: 2017–2019* | Commercial market study; public methodology page | Its North American survey sample represented about one-third of North American electricity end users, about 20% of HV transmission substations, 14% of MV distribution substations and 12% of distribution line miles. Supplier profiles include ABB, GE, OSI, Siemens and numerous others.  | **No.** The public page gives sample coverage and study scope, not installed EMS shares. |
| Newton-Evans, June 2018 results | Market-research firm's public summary | 68 North American utilities participated; 22% said they planned EMS upgrades/retrofits, while 35% of the IOU subsample planned a new EMS and/or ADMS.  | **No.** These are respondents' future plans. |
| Newton-Evans, April 2017 results | Market-research firm's public summary | Reports planned new/replacement and retrofit spending for EMS, SCADA, DMS and OMS.  | **No.** Purchase intentions are not installed market share. |
| Newton-Evans international study | Market-research firm's public summary | 31 utilities from 25 countries participated; 74% reported an EMS installation.  | **No.** Different geography and no vendor share. |
| Newton-Evans historical EMS discussion | Market-research firm's own historical account | Identifies ABB, GE, Siemens, ESCA/Areva and OSI as important generations of EMS suppliers in North America.  | **No.** It establishes a multi-vendor supplier history but supplies no installation denominator. |
| FERC staff-report index | Federal regulator | FERC has published operational studies involving SCADA/EMS, including work on restoration without SCADA or EMS.  | **No.** No vendor census is given on the index or in the material located. |

Newton-Evans also explicitly describes its 2017–2019 market assessment as combining survey responses, integrator/consultant viewpoints, prior studies and internal estimates/projections.  That methodology is entirely legitimate for a commercial market forecast, but it is not equivalent to a regulator's inventory of every BES control center and its installed EMS vendor.

### What is and is not supported

The following formulations are evidence-consistent:

> **Supported:** “NERC reported in 2019 that two vendors accounted for 82% of installed North American EMS, but the public data located here do not reproduce the denominator or vendor counts underlying that statement.”

> **Supported:** “Newton-Evans surveys demonstrate longstanding concentration among a relatively small group of major EMS suppliers, while also identifying multiple competing suppliers.”

> **Not supported by the sources located:** “82% of North American control centers use vendor A or vendor B.”

> **Not supported:** “82% of North American load is dispatchable through two vendors' products.”

> **Not supported:** “82% of NERC registered entities use two vendors.”

Those last three statements use different units of analysis, none supplied by the public Newton-Evans material.

I also found **no authoritative DOE, FERC, GAO, or national-laboratory vendor-by-vendor installed EMS census** in the material reviewed. FERC's public staff-report collection contains significant EMS-related operational work, but nothing found here resolves the market-share denominator.

### What operator filings can prove

An individual operator filing naming GE, Siemens, Hitachi/ABB or OSI/AspenTech is strong evidence for that **operator's** installed platform at the filing date. It does not by itself estimate market share. The uploaded brief says several such filings have already been collected.

The rigorous route to an independent concentration figure would therefore be a bottom-up control-center inventory: one row per ISO/RTO, balancing authority and transmission operator/control center; current primary and backup EMS; vendor/product/version; operational load or generation footprint; and documentary source. That exercise could then produce **separate** concentration statistics by control centers, entities and load served rather than conflating them.

Until that is done, I would not use the 82% statistic as the quantitative premise for a common-mode cyber-loss calculation.

## SHIELD Act and stakeholder record

### Official legislative outcome

The official record is much clearer on outcome than on causation.

| Bill | Official source | Recorded trajectory | Result |
|---|---|---|---|
| **H.R. 668, 112th Congress** | GovInfo bill record — primary legislative record.  | Introduced by Rep. Trent Franks and referred to House committees including Energy and Commerce and Budget.  | The official history located shows no enactment; the bill did not become law. |
| **H.R. 2417, 113th Congress** | GovInfo bill record — primary legislative record.  | Introduced June 18, 2013, by Rep. Trent Franks and referred to Energy and Commerce and Budget.  | It likewise did not become law. |
| Congress.gov legislative data | Library of Congress API documentation — primary data interface | Congress.gov exposes bill-level actions through an official actions endpoint, useful for independently checking referral and later-action histories.  | Confirms the correct evidentiary method is the official action sequence, not retrospective claims about why a bill “died.” |

The defensible historical statement is therefore: **the two SHIELD bills were introduced and referred but were not enacted.**

I would avoid stronger wording such as “the utilities killed SHIELD,” “NERC blocked the bill,” or “the hardware provisions caused its defeat” unless backed by a contemporaneous letter, testimony, lobbying disclosure, committee statement, or member's explanation explicitly making that connection.

### Stakeholder positions: what this search did and did not recover

The existing brief already contains the 2011 and 2012 House hearing record and records for related grid-protection legislation, but says a direct letter opposing SHIELD had not been located.  This research did **not** close that gap.

Specifically, I did not locate a sufficiently direct primary document in the material retrieved in which:

- NERC states that it opposes H.R. 668 or H.R. 2417;
- EEI states that it opposes either SHIELD bill;
- APPA states that it opposes either SHIELD bill;
- NRECA states that it opposes either SHIELD bill.

That is worth recording as a negative finding rather than replacing it with generalized industry views on EMP, FERC authority or reliability standards.

Likewise, this pass did not retrieve the requested 2016 and 2017 Western Governors' Association letters concerning the Securing Energy Infrastructure Act in a form that I could verify and cite line by line. They should therefore remain on the “obtain primary document” list rather than being paraphrased from memory or secondary descriptions.

The same evidentiary discipline applies to FERC commissioners, EMP Commission members and advocacy groups. A commissioner advocating stronger federal authority, or an EMP Commission member advocating hardware protection, is evidence of **that person's stated position**; it is not evidence of why a particular House bill failed unless the source makes that link.

### What the legislative record presently supports for the workshop

The earlier bills remain useful precedents, but only in a narrower way than the strongest political narrative sometimes attached to them:

**Documented:** Congress repeatedly considered legislation that would expand federal involvement in protecting the bulk-power system against unusually severe threats; SHIELD itself failed to progress to enactment.

**Not documented by the sources recovered here:** a clean stakeholder map showing which named utilities or associations specifically defeated SHIELD because they rejected a hardware mandate.

That distinction is especially important if the workshop proposal is meant to anticipate opposition. The historical hearing record can identify concerns raised by industry witnesses; it should not be transformed into evidence of organized opposition to H.R. 668/H.R. 2417 unless the actual statement names the bill or provision.

## Customer-level long interruptions

### Regulator-required tail metrics exist, but they do not all mean the same thing

Delaware provides the clearest primary example located. Its electric-reliability rule defines **CELID-8** as the number of customers that experienced a **cumulative total** of more than eight hours of outages and requires electric distribution companies to report CELID-8 along with SAIFI, CAIDI and CEMI-8. It defines CEMI-8 as customers experiencing more than eight sustained interruptions in the reporting period.

That means a customer with, for example, four separate two-and-a-half-hour interruptions can enter an eight-hour CELID tail even though the customer never suffered one continuous eight-hour outage. The Delaware metric is therefore unsuitable, without underlying records, for answering a policy question framed as **“Was this customer continuously without service for more than 72 hours?”**

South Carolina provides a current example of a regulator receiving richer customer-tail indices. Duke Energy Carolinas' 2025 filings to the Public Service Commission report SAIDI, SAIFI, **CELID-6**, **CEMI-4**, and **CEMI-8**.  The docket index establishes that those metrics are being reported; the index itself does not supply enough definitional detail to assume its CELID-6 is identical in every respect to Delaware's rule.

Massachusetts requires annual electric-company service-quality reports under D.P.U. 12-120-D and maintains those filings by utility and year.  That is a useful source pool for utility-specific reliability data, but the state landing page does not itself provide a national-style 24/72/168-hour customer distribution.

### The main national research datasets stop short of meter-level continuous duration

| Source | Resolution / denominator | Quantitative result | Limitation for a 72-hour customer baseline |
|---|---|---|---|
| ORNL / Scientific Data, **EAGLE-I outage dataset, 2014–2022** | 15-minute estimates at **county** level | By 2022, reported coverage reached 92% of customers across the 50 states, D.C. and Puerto Rico.  | A county can remain partly out while individual customers cycle in and out. It does not identify each meter's continuous interruption interval. |
| Nature Communications, 2018–2020 outage study | County/event-level outage reconstruction | Estimated about 520 million customer-hours without power annually across 2,447 counties; identified 17,484 outage episodes lasting 8+ hours and 231,174 lasting 1+ hour, with 62.1% of 8+ hour episodes coinciding with extreme weather/climate events.  | These are outage episodes/customer-hours, not a census of unique customers continuously out beyond 24, 72 or 168 hours. |
| LBNL, connected-thermostat study | Individual internet-connected devices/homes | During Hurricane Irma, a network of about 1,000 thermostats produced estimates broadly comparable to detailed utility data and enabled outage-duration calculations at customer-like resolution.  | Excellent proof of concept for endpoint-level measurement, but the sample is not a representative nationwide customer census. |
| LBNL national reliability study | Utility-level reliability statistics | Analysis covered up to 16 years and 203 utilities representing about 70% of U.S. sales; severe weather was correlated with reliability outcomes.  | SAIDI/SAIFI-style averages obscure the extreme tail. |
| NIST Hurricane Irma analysis | Public outage data plus AMI/interoperability indicators | Estimated roughly $1.7 billion in avoided interruption costs associated with areas having greater interoperability investment.  | Does not supply a national meter-by-meter >72-hour count. |
| ORNL Chattanooga distribution-automation case study | Utility/event case study | Distribution automation restored 40,579 customers—nearly 56% of affected customers in the studied severe-weather event—in roughly 1–2 seconds and reduced outage minutes.  | Demonstrates customer-restoration measurement but not long-tail national incidence. |

The ORNL authors themselves describe EAGLE-I as county-level estimates despite its broad national coverage.  It is consequently useful for reconstructing geographic outage tails, but it cannot be promoted to “customer by customer” by increasing temporal resolution.

### What was not found

I did not locate a public nationwide database that permits the direct calculation:

\[
N_{24},\; N_{72},\; N_{168}
\]

where \(N_t\) is the number of **unique U.S. customers whose one continuous interruption exceeds \(t\) hours**.

I also did not locate, in this pass, a sufficiently standardized set of utility post-storm reports that could simply be summed nationally at 24, 72 and 168 hours. State and utility reporting regimes vary; major-event treatment varies; and some indices accumulate a customer's outage hours across multiple interruptions. The Delaware definition demonstrates concretely why those records cannot be combined without inspecting definitions first.

Nor should the 17,484 “8+ hour outages” in the Nature Communications study be described as 17,484 customers: they are outage episodes derived from geographically aggregated data.

### A metric that would match the proposed 72-hour objective

For the policy objective in the brief, the cleanest baseline and compliance measure would be an event-specific endpoint statistic:

> **Customers Continuously Interrupted Beyond 72 Hours:** the number and percentage of unique customer meters whose service remained continuously de-energized for more than 72 elapsed hours from the first loss of service during the qualifying event.

That should be reported alongside 24- and 168-hour values, with separate cause tags for distribution damage, transmission unavailability, generation inadequacy, intentional load shed, communications/control failure and customer-premises conditions. This is a recommendation rather than an existing IEEE definition. It avoids the problem demonstrated by Delaware CELID-8, where cumulative interruptions can cross the threshold without any one continuous outage doing so.

With modern AMI, endpoint-level outage inference is technically plausible: smart meters can issue outage indications and utility systems can ping meters during restoration, although communications failures can themselves interfere with those indications. The connected-device literature illustrates both the promise and the measurement complications.

## Prioritized evidence gaps and recommendations

For the October 22 workshop, the evidence can be made substantially harder to challenge by narrowing several claims rather than overstating them.

| Priority | Recommended treatment | Why the existing evidence warrants it |
|---|---|---|
| **Highest — generation protection** | Make the proposed protection requirement **functional and architectural**, not vendor- or asset-class-based. Ask whether the damaging command can be blocked by a trip chain whose decision logic, trip threshold, output, power, communications and maintenance channel cannot all be altered from the protected control environment. | ABB and Woodward explicitly demonstrate that standalone protection is technically feasible; GE demonstrates a separate safety-system option; Emerson demonstrates why a physical hydraulic trip can still depend on digitally configurable logic.  |
| **Highest — survey actual plants** | For high-consequence generating units, obtain one-line/trip-chain diagrams and answer separately for turbine overspeed, generator electrical protection, boiler/burner protection, excitation, synchronization and emergency shutdown. | Product-family descriptions cannot tell whether a particular plant chose integrated or standalone architecture. ABB explicitly supports both configurations.  |
| **Highest — do not equate redundancy with cyber independence** | Avoid describing TMR, dual controllers or SIL certification as sufficient evidence that software cannot override protection. | All three are reliability/safety properties that can coexist with programmable logic and engineering access. The product documentation itself describes configurable/software-managed systems.  |
| **High — qualify the EMS statistic** | Label 82% as a **NERC-reported figure whose installed-base derivation has not been independently reproduced**. Do not convert it into 82% of load, entities or control centers. | Newton-Evans's public data reveal survey sampling and purchase/upgrade measures but not a two-vendor installed-system census.  |
| **High — build a bottom-up EMS inventory** | Count control centers and vendors directly from ISO/RTO, balancing-authority and transmission-operator filings; separately calculate shares by control center, entity and load served. | These are different risk concentrations. Existing market studies do not provide an auditable common denominator.  |
| **High — keep SHIELD causation narrow** | Say H.R. 668 and H.R. 2417 were introduced/referred and did not become law. Attribute opposition only when a contemporaneous primary document names the bill or provision. | The official histories document the former; the direct-interest-group-opposition record requested in the brief was not recovered.  |
| **High — define the 72-hour metric before citing a baseline** | Specify continuous customer interruption, event window, denominator, treatment of momentary restoration/re-outage, and causes. Require 24/72/168-hour bins. | CELID can be cumulative rather than continuous, while EAGLE-I is county-level.  |
| **Medium — distinguish attack plausibility from demonstrated fleet attack** | Use cyber-physical cascading literature to establish system-level risk, but do not say a conventional multi-plant turbine fleet destruction attack has been experimentally demonstrated unless a direct study is obtained. | Current literature supports cascading/common-mode concern but the specific conventional-generation experiment was not found.  |

The most important unresolved technical question is therefore not “Does a GE, Siemens, Emerson, ABB, or Woodward plant have an emergency trip?” The product documentation shows that protection functions exist. The policy-relevant question is **whether a compromised control or engineering environment can inhibit, reconfigure, spoof, power down, or otherwise defeat every path that must operate to prevent destructive behavior**. ABB's hardwired-only standalone option and Woodward's standalone safety products show what strong separation can look like; integrated products show why the answer cannot be inferred from the presence of a trip function alone.

Similarly, the strongest currently supportable EMS finding is not “two vendors definitively control 82% of North America.” It is that a relatively small vendor ecosystem supplies strategically important EMS software, NERC has reported a very high concentration figure, and the public data located do not yet provide an auditable installed-system denominator.  That is enough to justify investigating common-mode software concentration without making the workshop depend on a number that an informed critic can presently challenge.

Finally, the 72-hour objective is measurable, but the existing national reliability statistics do not measure exactly what the objective says. County-level EAGLE-I data are broad and valuable, state CELID reporting is granular but definition-dependent, and endpoint/AMI-like research shows that customer-resolution duration is technically obtainable.  A national customer-level 24/72/168-hour distribution would therefore be a **new baseline product**, not a statistic that can safely be read off today's SAIDI, EAGLE-I, or CELID tables.
