---
type: source
kind: report
title: "Summary of the NCSC analysis of May 2020 US sanction"
author: ["National Cyber Security Centre"]
issued: 2020-07-14
publisher: "National Cyber Security Centre"
link: "https://www.ncsc.gov.uk/report/summary-of-ncsc-analysis-of-us-may-2020-sanction"
accessed: 2026-10-17
license: "Open Government Licence v3.0, except where otherwise stated; Crown copyright"
tier: 1
areas: ["AI infrastructure security"]
topics: ["Telecom supplier assurance and source-to-binary correspondence"]
found-by: "codex-2"
written-by: "gpt-6 (Codex)"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# Summary of the NCSC analysis of May 2020 US sanction

**Provenance.** Primary NCSC technical analysis published 14 July 2020; substantive numbered analysis and footnotes read from the original page. Found through official policy links. Full text: NCSC analysis of May 2020 US sanctions on Huawei - Full text.

**Who is behind it.** NCSC supplies the government's technical cyber-security advice. Its analysis combines observed supplier/evaluation constraints, interpretations of US controls and forecasts about redesign and future sanctions. Its legal interpretation and forecasts are attributed assessments, not independently established legal conclusions or realised outcomes.

## Facts

- HCSEC had started analysing modified post-Entity-List products: "By December 2019, HCSEC had begun to analyse the modifications to Huawei products" (§8). Original account, as of July 2020. NCSC initially regarded the resulting changes as manageable. ^f1
- The trigger for the new assessment was separate: "On 15th May 2020, the US government updated the sanctions against Huawei" (§9). As of the July analysis; NCSC repeats the US action and links the [Federal Register rule](https://www.federalregister.gov/documents/2020/05/19/2020-10856/export-administration-regulations-amendments-to-general-prohibition-three-foreign-produced-direct). The underlying rule was not independently analysed in this run. ^f2
- The analysis identified an immediate evaluation-access problem: "the US action prevents the effective operation of HCSEC" (§19), because NCSC understood controlled equipment/design/binary transfers into HCSEC to be barred while it remained in Huawei UK on the Entity List. As of 2020-07-14; original NCSC assessment of the mechanism, not an independently verified US-law ruling. ^f3
- A remedy was being sought: "actively working with Huawei to move HCSEC into a separate legal entity" (§19). As of the July analysis; original report of work underway, not proof the restructure was already complete. The 2021 Board report later names CSEL as HCSEC's owner. ^f4
- The updated strategy still covered "Existing equipment, including existing 5G equipment" (§36(a)) and pre-FDPRA equipment (§36(b)), but excluded "Post-FDPRA 5G access equipment" (§37(a)). As of July 2020; original equipment-scope decision. ^f5

## Views

- NCSC considered that products made with replacement technology might be "built with unknown and untested tools, created under extreme time pressures" (§24(a)). It expected increased defects, harder remediation and a substantially larger evaluation task. This is a forecast conditional on the redesign route, not evidence that such tools had already been tested and failed. ^v1
- Even with enough resources, it "may not be feasible for HCSEC to gain confidence" in the new tools and equipment (§24(c)). NCSC judged the assurance task could become impossible and current evaluation throughput could not be maintained (§25). ^v2
- NCSC concluded that, for post-sanction 5G access, deployment risks exceeded the resilience/security costs of exclusion (§34). For fibre access, initially having only one scale alternative reversed that balance during a short transition (§§35, 40). These are technology-specific risk judgments. ^v3
- Rapid removal from all fixed/mobile networks would create substantial security and resilience risks (§§41–42). This was an assessment of immediate broad removal, not opposition to the government's separate 2027 5G timetable. ^v4

## Summary

This is the primary explanation for the July 2020 change in NCSC's advice. It distinguishes the 2019 Entity Listing, whose initial product modifications appeared manageable, from the wider May 2020 Foreign-Produced Direct Product Rule Amendment. The new restrictions threatened both Huawei's ability to obtain key components and the evaluation programme's access to equipment, designs and binaries.

One immediate problem was institutional: HCSEC was within an entity on the US list, and NCSC understood that transfers required for analysis could be blocked. It was seeking a separate legal structure. A second, deeper problem would remain even if that were solved. Huawei might have to redesign products around generic processors or newly developed tools and components. Historical engineering weaknesses undermined confidence in rushed redesign; evaluation would have to expand to unfamiliar underlying tools as well as resulting products. NCSC regarded the resulting capacity and confidence problem as potentially insoluble.

The response was a narrowed mitigation scope rather than a declaration that all existing Huawei equipment had suddenly become unassurable. Existing and remaining pre-sanction equipment stayed within the strategy. Post-sanction 5G access equipment was excluded, while fibre access received transitional treatment because of a different supplier-resilience balance. NCSC also warned against rapid wholesale replacement of all fixed and mobile equipment.

This source should remain separate from the annual Board's 2020 report, which covers 2019 technical work and expressly excludes the 2020 policy decisions. It documents a change in the future object and feasibility of assurance; it does not demonstrate that the earlier source-to-binary gap had comprehensively closed or that a malicious replacement had been found.

## Key numbers

- May 2019 Entity Listing versus 15 May 2020 FDPRA: different actions and different assessed effects (§§5–13; f1–f2).
- The report lists three scale mobile-access suppliers and two fixed-access suppliers, with a footnote on ADTRAN entering Openreach (§33 and note 11). These historical market counts are used in the risk balance, not as present-day market claims.

## Methods and limits

Public summary, not the complete underlying technical evidence. Forecasts depend on US licensing/enforcement, Huawei stockpiles and design choices. The source supplies no trial of the hypothetical new toolchains. Its discussion of US law is not independently adjudicated here. Government decision: [[Dowden telecoms statement - Huawei removal pace and service disruption]].
