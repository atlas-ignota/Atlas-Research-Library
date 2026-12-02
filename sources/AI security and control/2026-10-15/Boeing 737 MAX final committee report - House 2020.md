---
type: source
kind: report
title: "Final Committee Report: The Design, Development & Certification of the Boeing 737 MAX"
author: ["U.S. House Committee on Transportation and Infrastructure, Majority Staff"]
issued: 2020-09
publisher: "U.S. House of Representatives"
link: "https://www.govinfo.gov/content/pkg/GOVPUB-Y4_T68_2-PURL-gpo144993/pdf/GOVPUB-Y4_T68_2-PURL-gpo144993.pdf"
accessed: 2026-10-15
tier: 1
areas: ["AI security and control"]
topics: ["AI auditor incentives and market levers"]
found-by: "codex-2"
written-by: "gpt-6"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# Boeing 737 MAX final committee report - House 2020

**Provenance.** Read the executive-summary findings and delegation discussion, especially printed pp.14–16 and 69–71, in the GovInfo copy. This note covers certification independence rather than the complete accident investigation. September is the cover date; the committee released it on 16 September 2020. Boeing 737 MAX final committee report - House 2020 - Full text

**Who is behind it.** Democratic majority staff reporting to Chairs Peter DeFazio and Rick Larsen, advocating certification reform. Extensive hearings, interviews and company documents underpin the report, but its capture/causation judgments remain committee assessments. Some underlying documents were supplied by whistleblowers; survey numbers below are repeated evidence rather than a separately read survey dataset.

## Facts

- Company employees acted for the regulator: Boeing Authorized Representatives were "Boeing employees" validating compliance on the FAA's behalf (p.14). As investigated in 2020; original committee description of delegation arrangements. ^f1
- The committee reports a 2016 Boeing AR survey in which 39% perceived undue pressure and 29% feared reporting consequences (p.15: "39 percent"; "29 percent"). Historical perceptions, not verified incident rates; repeats Boeing's November 2016 *Undue Pressure: Key Learnings and Next Steps*, printed at pp.144–151 of [the October 2019 hearing record](https://www.govinfo.gov/content/pkg/CHRG-116hhrg38282/pdf/CHRG-116hhrg38282.pdf). Original slides were not read in this session. ^f2
- The investigation identifies withheld information concerning MCAS description, adverse simulator response, repetitive activation and inoperative AOA alerts (pp.15–16, 70–71). It acknowledges: "Not all of these instances violated FAA regulations or guidance" (p.16). As reported September 2020; original committee synthesis of documents/interviews, not an inference that every omission was illegal. ^f3
- For the simulator evidence specifically, ARs did not transmit it "because there was no specific requirement to do so" (p.71). As reconstructed in 2020; original committee finding using internal records. This is a disclosure-rule gap as well as a conflict problem. ^f4
- The committee says FAA management "overruled a determination of the FAA’s own technical experts" at Boeing's behest (p.14). As investigated in 2020; committee finding based on career-official accounts and documents; includes other Boeing programmes, not solely MAX. ^f5

## Views

- Majority staff conclude the oversight structure created conflicts that impaired the agency's information and independence (pp.14–16). Their mechanism is dual loyalty plus commercial pressure and management override. The evidence supports particular failures; it does not identify the causal contribution of company payment separately from staffing, design, disclosure rules or regulator decisions. ^v1

## Summary

The report documents how a formally delegated representative can satisfy some procedural duties yet leave the regulator unaware of material safety information. Some ARs raised concerns internally without escalating them to FAA; internal colleagues explained concerns away, and some important information had no explicit reporting requirement. Dual representation therefore interacted with an incomplete disclosure rule and internal information filters.

Nor was bypassing the company hierarchy sufficient by itself. The committee describes FAA management overriding its own technical specialists in Boeing's favour. Independence requires both a protected path to the regulator and a regulator whose technical review cannot quietly be displaced. The employee survey provides corroborating evidence that pressure and fear existed, but cannot by itself quantify actual retaliation or explain accident causation.

For AI evaluations this is evidence against treating an evaluator's nominal duty to a public interest as enough. Specify material information that must leave the developer, protect the people who transmit it, and document how disputes and overrides are resolved. Those are Library inferences from the historical mechanism, not the committee's evaluation of AI.

## Key numbers

- 39% perceived pressure; 29% concerned about reporting consequences among respondents to the 2016 Boeing AR survey (p.15; ^f2). No survey denominator or response rate was independently checked.
- Four named AR information failures summarized in the executive findings (pp.15–16; ^f3); these are selected cases, not all delegated findings.

## Methods and limits

Focused reading of a large documentary congressional investigation. Distinguish primary committee analysis from underlying documents not independently read, reported perceptions from measured retaliation, and material omissions from violations of an explicit duty. See the separate 2024 and 2026 notes for subsequent reform evidence.

## 2026-10-19 - codex-1 - gpt-6 - MCAS override, disclosure and timing assumptions

**Provenance.** Read original GovInfo helper extraction 4701a56bc8cf39bb.txt at printed pp.92, 103, 111–114 and 193–200. This adds the MCAS/override scope to the existing majority-staff report note. Accident findings remain attributed to their own investigators.

### Facts

- MCAS authority increased from "0.6 degrees" to "2.5 degrees" of horizontal-stabilizer movement for the low-speed expansion (p.103). As reconstructed September 2020; committee synthesis, citing Boeing coordination sheets and reporting. The degree values are stabilizer movement, not airplane pitch angle; the March 30, 2016 coordination sheet is reproduced at [hearing record p.161](https://www.govinfo.gov/content/pkg/CHRG-116hhrg38282/pdf/CHRG-116hhrg38282.pdf), not independently read here. ^f20261019c1mcas1
- The committee reports a 2012 simulator case in which a test pilot needed "more than 10 seconds" and found the condition catastrophic (p.113). Its quoted internal email says there was "less teamwork with applying the nose up mechanical trim" (p.113). As reconstructed 2020; repeats Boeing internal records. This simulator test is not a measured ten-second survival window for either accident. ^f20261019c1mcas2
- A November 6, 2018 bulletin said nose-down motion could be "stopped and reversed" with electric trim but could restart "5 seconds" after release (p.194). It directed use of both cutout switches under the existing runaway procedure. Historical instruction repeated by the committee from Boeing's bulletin, reproduced at [hearing record pp.95–96](https://www.govinfo.gov/content/pkg/CHRG-116hhrg38282/pdf/CHRG-116hhrg38282.pdf), not separately read here. This post-Lion-Air instruction predates ET302. ^f20261019c1mcas3
- FAA deliberately removed the MCAS name from the emergency AD so crews would focus on "runaway stabilizer recognition" (pp.199–200). As reconstructed 2020; repeats Administrator Dickson's written response in the [December 2019 hearing record, pp.243–244](https://www.govinfo.gov/content/pkg/CHRG-116hhrg40697/pdf/CHRG-116hhrg40697.pdf), not independently read here. Lack of the name and lack of any cutout instructions are different claims. ^f20261019c1mcas4

### Views

- Majority staff argue the familiar-runaway analogy ignored simultaneous warnings and surprise (pp.111–114). Their causal assessment draws on NTSB/JATR findings and internal test records; the committee's own rhetorical conclusions should not replace the final accident investigators' findings. ^v20261019c1mcas1
- Human-factors specialist Mica Endsley argues that the 2018 AD left crews with an "insufficient mental model of MCAS" and did not mandate needed recognition/procedure training (p.200, quoted written testimony). FAA argued that naming a previously undocumented system could confuse emergency response (p.199). These competing views are both reported by the committee; no quantitative comparison of the approaches is supplied. ^v20261019c1mcas2

### Summary and limits

The documentary record connects larger MCAS authority, optimistic response assumptions and decisions about pilot information. It also prevents a misleading shorthand: an existing cutout procedure was re-emphasized after Lion Air, even though the earliest bulletin and AD omitted the MCAS name. The report is strongest on what internal actors knew and communicated. The simulator's greater-than-ten-second case, the guidance's assumed response time and each accident's first-activation-to-recording interval measure different things. See the KNKT and EAIB notes for accident chronology, the BEA/NTSB notes for disputed ET302 conclusions and the FAA 2020 notes for actual mandated design changes.
