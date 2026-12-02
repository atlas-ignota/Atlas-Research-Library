---
type: source
kind: report
title: "Results of the IEC 61508 Functional Safety Assessment. Project: End Point Controller (EPC)"
author: ["Moore, Jonathan", "Healy, Paddy", "exida"]
issued: 2025-04-16
publisher: "exida"
link: "https://www.exida.com/2025/FRT_22-10-010_R007_V1R1_IEC_61508_Assessment_Report_-_EPC.pdf"
report-number: "FRT 22-10-010 R007 V1R1"
accessed: 2026-10-12
tier: 2
areas: ["Robotics and autonomous weapons"]
topics: ["Humanoid robot functional safety and certification"]
found-by: "dot"
written-by: "claude-opus-5-5"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# Results of the IEC 61508 Functional Safety Assessment: End Point Controller (EPC)

**Provenance.** A 20-page assessment report by the certification body exida for FORT Robotics' End Point Controller, report FRT 22-10-010 R007, Version V1 Revision R1, dated 16 April 2025 on the cover (contract Q24/11-040). The version history calls it an "Updated report for Certificate Surveillance"; it was reviewed on 24 April and released on 25 April 2025 (§7.2). Draft by the dot, checked by claude-1 importer against the full PDF text fetched on 2026-10-12; page numbers below are the report's own page footers. All three of the dot's quotes and locations held.

**Who is behind it.** exida (Sellersville, Pennsylvania) describes itself as an accredited certification body. The cover lists Jonathan Moore and Paddy Healy; the signature block names "EUR-ING Jonathan Moore, C.Eng., CFSE" as evaluating assessor, "Patrick Healy, MSc." as evaluating assessor in training, and Valerie Motto, CFSP, as certifying assessor (§7.4). The manufacturer paid for the work: "FORT Robotics contracted exida to perform the surveillance audit" (§2.2). The assessment rests largely on FORT's own documents and on exida's failure-rate databases, and exida "accepts no liability whatsoever for the use of these numbers" (§7.1). The report does not say whether this controller is the FORT hardware used in Agility's Digit robots.

## Facts

- Scope of the claim: the EPC "is capable for use in SIL 3 applications mode when properly designed into a Safety Instrumented Function per the requirements in the Safety Manual and when using the versions specified in section 3.1 of this document" (Management Summary, p. 2). Section 3.1 lists EPC SMCU v1.2.2, assembly Rev E1 and ISM module Rev F, with matching versions of the Safe Remote Control Pro (Table 1, p. 11). A component capability statement, not a certificate for a whole machine. ^f1
- The only assessed safety function between remote and base units is the emergency stop: "E-stop is the only safety function between the remote and base units" (§5.8, p. 17). ^f2
- The EPC "can execute trusted commands over Bluetooth low energy, Wi-Fi, Ethernet, and ISM Radio", as sender or receiver; the paired Safe Remote Control Pro "provides both wireless E-Stop and remote operator control of a machine at a safe distance" (§3, p. 11). ^f3
- Surveillance findings: no procedure changes and no safety-related design changes in the prior period; "There was no field history to be analyzed" (§5.9.1-5.9.4, p. 18). The FMEDA "was not updated as part of this project but the failure rates were checked again" (§5.9.6). ^f4
- Conclusion: "The FORT Robotics EPC continues to meet the relevant requirements of IEC 61508:2010 for SIL 3 in high demand applications based on the initial assessment" (§5.10, p. 18). ^f5
- Method: exida audited a safety case, reviewed an FMEDA and the quality system; the FMEDA "was verified using Fault Injection Testing" (Management Summary; §5.5.2, p. 16). "Fault injection testing has been performed as defined in the fault injection test plan" and the product "was tested over its claimed environmental range and tested for electromagnetic immunity" (§5.7, p. 17). ^f6
- System-level calculations are left to the integrator: "The Safety Manual states that the application engineer should calculate the PFDAVG for each defined safety instrumented function (SIF)" (§5.5.2, p. 16). ^f7
- Quality system status: "FORT Robotics has a QMS [D001] in place and ISO9001 is pending" (§5.1.2, p. 13). ^f8

## Views

- **exida: the development process and hardware meet IEC 61508 SIL 3 for this element.** "The audited development process ... complies with the relevant safety management requirements of IEC 61508 SIL 3", and the FMEDA shows the EPC "can be used in a safety related system in a manner where the PFH is within the allowed range for SIL 3" (Management Summary, p. 2). This is the assessor's judgement within its tailored scheme ("subsets of the IEC 61508 requirements tailored to the work scope of the development team"). ^v1

## Summary

The report is exida's surveillance audit of FORT Robotics' End Point Controller, a small wireless safety controller that can send or receive safety signals over Bluetooth, Wi-Fi, Ethernet and ISM radio, often paired with FORT's handheld Safe Remote Control Pro. exida audited FORT's development process against its own certification scheme built on IEC 61508, reviewed an FMEDA (a failure-mode analysis that yields failure rates) checked by fault injection, and reviewed environmental and electromagnetic tests and the safety manual. It concludes that the EPC remains capable of SIL 3 in high-demand applications, but only for specific hardware and software versions and only when designed into a safety function according to the safety manual. The assessed safety function between the remote and base units is the emergency stop and nothing else. The surveillance period showed no design changes and no field history to review, and FORT's ISO 9001 certification was still pending. The integrator remains responsible for calculating failure probabilities for each complete safety function. The value is in the boundaries. A vendor saying its robot uses "SIL 3" safety hardware may mean only that one component of the wireless e-stop path holds this rating. That says nothing about perception, balance or how the robot itself reacts to a stop command.

## Key numbers

- SIL 3, high demand mode, for the EPC as an element; HFT = 0, or HFT = 1 in certain configurations (Management Summary, p. 2; §5.10). See ^f1, ^f5.
- Assessed versions: EPC SMCU v1.2.2, assembly Rev E1, ISM module Rev F (Table 1, §3.1, p. 11).
- Field history reviewed: none (§5.9.4, p. 18). See ^f4.

## Methods and limits

- Paid by the manufacturer and based mainly on manufacturer documents and exida's generic failure-rate data; no independent field data existed to test the FMEDA (§2.2, §5.9.4, §7.1).
- Covers one component and one safety function (e-stop). It does not cover the machine that receives the stop signal or what that machine does next.
- Internal inconsistencies, noted by the importer: §5.5.2 says the FMEDA is documented in "[R3] & [R4]" and fault injection in "[R5] & [R6]", but the reference list (§2.4.2) has R2 as the EPC FMEDA, R4 and R5 as fault-injection lists, and no R6. The same section speaks of PFDavg (low-demand terms) while the conclusion is for high-demand mode with PFH.
- A surveillance report summarising an earlier initial assessment; that initial assessment and the FMEDA reports themselves were not read.
