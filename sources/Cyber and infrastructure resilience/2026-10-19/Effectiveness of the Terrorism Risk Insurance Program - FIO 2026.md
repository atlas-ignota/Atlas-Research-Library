---
type: source
kind: report
title: "Report on the Effectiveness of the Terrorism Risk Insurance Program"
author: ["U.S. Department of the Treasury, Federal Insurance Office"]
issued: 2026-06-30
publisher: "U.S. Department of the Treasury"
link: "https://home.treasury.gov/system/files/311/2026ProgramEffectivenessReportFINAL.pdf"
accessed: 2026-10-19
tier: 1
areas: ["Cyber and infrastructure resilience"]
topics: ["Catastrophic cyber insurance exclusions and public backstops"]
found-by: "codex-2"
written-by: "gpt-6"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# Report on the Effectiveness of the Terrorism Risk Insurance Program

**Provenance.** Read the June 2026 report's TRIP rules (pp. 4–6), cyber policy discussion (pp. 63–64), and synthetic-portfolio modelling (pp. 85–91). Publication day June 30 is stated in FIO's September 2026 annual report p. 4; the title page gives June 2026. Found through Treasury's reports index and the later backstop-work trail. Full text: Effectiveness of the Terrorism Risk Insurance Program - FIO 2026 - Full text.

**Who is behind it.** FIO administers TRIP and reports to Congress using mandatory insurer data calls and stakeholder comments. It is primary for programme operation and its own analysis. Models combine anonymized insurer data with a modelling tool's Industry Exposure Database and estimated policy conditions; they are not observed catastrophe claims or proof that a particular claim would be covered.

## Facts
- Existing TRIP has a statutory certification gate: "only for losses resulting from “acts of terrorism.”" (p. 5). As of June 2026; original agency explanation of TRIA. Certification excludes acts in a congressionally declared war, except workers' compensation; it does not automatically cover every hostile state cyber event. ^f1
- Later cyber work remained assessment: "FIO is continuing to monitor the cyber insurance market and the major categories of cyber risk." (p. 63). As of report date; FIO distinguishes certified terrorism, attritional incidents and catastrophic/tail cyber incidents, and reports conflicting views on a separate response (pp. 63–64). ^f2
- The synthetic exercise used "10,000 simulations" (p. 86), with this crucial qualification: "No potentially applicable exclusions or responsive reinsurance were applied as part of the analysis." (p. 86). As of June 2026; original model specification, not actual net insurer/federal exposure. ^f3
- For the email-service ransomware scenario, a 2024 portfolio of 23 small insurers contains 297,566 policies; its "total portfolio AAL was $20.5 million" (pp. 86–87). Narrative AEP loss runs from $51.6m at a 1-in-20-year return period to over $1.7bn at 1-in-1,000 years (p. 87). As of report; modelled portfolio results, not US economic loss. ^f4
- For mass revocation by a compromised certificate authority, 13 non-small insurers' 299,092 policies generate modelled AAL $117.8m; the narrative gives "no losses in the 20-year return period" and $1.6bn/$13.9bn at 50/1,000 years (pp. 88–89). As of report; original synthetic-portfolio estimates. ^f5
- For the self-propagating endpoint-OS ransomware scenario, the portfolio contains "61 insurers with 2,045,732 policies" (p. 90), $4.17bn direct earned premiums and $1.84tn aggregate limits. Narrative AAL is $238.9m and AEP loss $3.29bn at 100 years / $49.21bn at 1,000 years, with no loss at 20/50 years. As of report; original model results for this portfolio, not a forecast of annual insured claims or total national harm. ^f6
- Reimbursement is still conditional: "assuming certification of the event" and subject to insurer TRIP deductibles (p. 91). As of report; even some very large losses may leave individual insurers below their own deductible. ^f7
- Existing TRIP also requires the insurer's own deductible, "20 percent of the insurer’s direct earned premiums" in eligible lines for the prior calendar year, and an industry trigger that "will remain at $200 million through 2027" (p. 6). As of June 2026; these are separate insurer/industry gates, not a proposed cyber-backstop attachment point. ^f8
- The 2025 federal share was "80 percent of an insurer’s losses above its deductible", retained through 2027, while combined insurer/federal aggregate coverage is capped at "$100 billion during any calendar year" (p. 7). As of report; public payments can also be recouped through eligible-policy surcharges. These are existing TRIP terms, not the sum of its cyber scenarios. ^f9

## Views
- FIO reports disagreement: NAIC/NAMIC/APCIA comments frame broad market-gap concerns as premature or addressable through developing private solutions; AEGIS, BOMA and FDD comments favor a separate non-TRIA cyber framework (pp. 63–64, notes 160–162). Those are named stakeholder positions repeated by FIO, not new official policy or independently reread comment letters. ^v1

## Summary
This report connects the existing terrorism backstop to cyber risk while preserving their different scopes. TRIP requires an eligible insured loss and statutory terrorism certification. FIO continues evaluating the potentially much broader gap for catastrophic cyber events and records arguments for and against a separate framework; it announces no selected general cyber backstop here.

Its modelling uses 2024 insurer exposures collected in 2025 and sample policy information to create synthetic portfolios. Three scenarios illustrate distinct concentration mechanisms: compromised email accounts leading to ransomware; certificate-authority revocation disrupting authentication; and an endpoint-system worm. The corresponding portfolio annual average losses are $20.5m, $117.8m and $238.9m. Their tail estimates are much larger, but they apply to different insurer/policy populations and cannot be summed as alternative components of one event. AEP is annual aggregate exceedance probability across simulated events, not a claim that a specific attack occurs once on a fixed timetable.

Most importantly, the exercise omits applicable exclusions and responsive reinsurance. It therefore cannot answer how much insurers or Treasury would actually pay under newer war/state exclusions. Federal reimbursement also depends on certification, individual deductibles and other programme conditions. These are scenario-specific modelled insurance exposures, distinct from Lloyd's economic-loss scenarios and from realised NotPetya losses.

## Key numbers
- Email: 23 insurers / 297,566 policies / $20.5m AAL; f4.
- Certificates: 13 insurers / 299,092 policies / $117.8m AAL; f5.
- Endpoint worm: 61 insurers / 2,045,732 policies / $238.9m AAL; AEP $3.29bn (100 years), $49.21bn (1,000 years); f6.
- All estimates above are in the report's narrative; no values were assigned to flattened chart rows.

## Methods and limits
Read the specified relevant sections, not the complete 109-page report. Model anonymity and estimated limits/deductibles constrain reproducibility. The text calls the base approximately 60 insurers before specifying a total of 61; use the expressly stated scenario populations. No war exclusions or reinsurance are applied. Included types of modelled loss are not all necessarily TRIP eligible even after certification (p. 85 note 206). Full-text extraction preserves figure captions but does not reconstruct graphic data.
