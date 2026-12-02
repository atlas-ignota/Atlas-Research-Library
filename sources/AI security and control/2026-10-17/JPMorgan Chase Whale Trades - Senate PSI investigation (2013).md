---
type: "source"
kind: "report"
title: "JPMorgan Chase Whale Trades: A Case History of Derivatives Risks and Abuses"
author: ["United States Senate Permanent Subcommittee on Investigations"]
issued: "2013-03-15"
publisher: "US Senate Committee on Homeland Security and Governmental Affairs"
link: "https://www.hsgac.senate.gov/wp-content/uploads/imo/media/doc/REPORT%20-%20JPMorgan%20Chase%20Whale%20Trades%20(4-12-13).pdf"
accessed: "2026-10-17"
tier: 1
areas: ["AI security and control"]
topics: ["Financial trading controls, override and independent verification"]
found-by: "codex-2"
written-by: "gpt-6"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
report-number: "Majority and Minority Staff Report, 15 March 2013"
license: "US federal government work; report text public domain"
---

# JPMorgan Chase Whale Trades: A Case History of Derivatives Risks and Abuses

**Provenance.** Bipartisan majority/minority staff investigation, found through the Senate report landing page. Read executive-summary, findings and recommendation passages (pp. 1–17); the detailed valuation chapter is pp. 96–152 and is preserved for follow-up rather than claimed as read in full. The linked copy is the April 2013 updated posting of the report released with the 15 March hearing; its staff page says 4/11/13. Other version: [hearing and exhibits, S. Hrg. 113–96](https://www.govinfo.gov/content/pkg/CHRG-113shrg80222/pdf/CHRG-113shrg80222.pdf). JPMorgan Chase Whale Trades - Senate PSI investigation (2013) - Full text

**Who is behind it.** Senate investigators led by Carl Levin and John McCain used bank and regulator records, recorded calls, interviews and briefings. This is an external legislative investigation with a financial-regulation reform agenda, not a court judgment. Four central former London employees declined interviews and were outside subpoena reach; contemporaneous records and bank interview summaries partly substitute (pp. 2–3). Its criticisms of regulators and management are attributed findings, not independent observations by this library.

## Facts
- Paper controls included five metrics: “Value-at-Risk (VaR)”, CS01, CSW10%, stress-loss limits and stop-loss advisories (p. 7). The report counts “more than 330 times” that CIO limits or advisories were breached, 1 January–30 April 2012; these are breach occurrences, not 330 independent warnings or people. Original investigative finding from bank records. ^f1
- Senior management received the January VaR breach; the response often consisted of “raising the relevant risk limit” (p. 7). A replacement model adopted in late January cut measured SCP VaR by 50%, while the corresponding limit remained; implementation errors were subsequently found (pp. 7–8). As of 2012; original staff reconstruction. ^f2
- The report dates more favourable marks to “late January” 2012 (p. 5), and describes explicit trader discussions in mid-March. On 16 March the reported year-to-date loss was $161m, against $593m using midpoint prices (p. 5). This comparison is a valuation discrepancy, not itself proof that every midpoint was the required fair value. Original investigation using trader spreadsheet and recordings. ^f3
- Detection had several endpoints: media attention began 6 April; 10 April brought a much larger booked daily loss; late-April reviews examined positions and valuations. In May, Ashley Bacon ordered alignment with Investment Bank marking, which “put an end to the mismarking” (p. 6). The bank told PSI it did not recognise bad-faith marking until “June 2012”, after listening to recordings; it restated first-quarter results on “July 13, 2012” (p. 6). Thus late-January concealment lasted roughly 3–4 months to cessation and 4–5 months to the bank's stated recognition, not until the July public restatement. Original investigation, with the June recognition date explicitly the bank's account. ^f4
- The Controller's 10 May valuation assessment upheld marks despite quantifying roughly $500m less loss than midpoint pricing (p. 6). Staff findings say the bank ignored counterparty disputes and conflicting internal valuations, while OCC tolerated missing portfolio-specific information (pp. 15–16). As of 2012; original investigative findings, distinct from the bank's explanation in its task-force report. ^f5

## Views
- PSI concludes that model criticism and revision, permissive valuation and routine limit waivers let the bank increase risk despite visible warning signals (pp. 7–8, 15–16). It recommends independent derivative pricing, reporting collateral disputes, investigating sustained limit breaches and models that sharply reduce measured risk, and contemporaneous hedge documentation (pp. 16–17). Recommendations are proposals, not evidence of completed reforms. ^v1

## Summary
The report follows the Synthetic Credit Portfolio from its nominal hedging mandate through rapid growth and concealed losses. It challenges the premise that an elaborate risk apparatus guaranteed intervention: named metrics repeatedly registered trouble, but staff disputed the metrics or raised limits. The new VaR model both lowered reported risk and contained implementation faults. No concentration limits constrained the outsized positions.

The valuation investigation is especially useful because it separates knowing understatement, subjective accounting latitude and delayed recognition. Traders increasingly selected beneficial prices. Counterparty disputes and inconsistent prices inside JPMorgan supplied further checks, but the May review still endorsed the quarter-end valuations. The bank subsequently attributed the earnings restatement to evidence that the marks were not good-faith estimates. PSI regards the valuation regime itself as inadequate.

This is a case of authorised business, weak control and misconduct across several organisational levels; it should not be reduced to a single unauthorised trader secretly placing every position. The report documents both bank obstruction and missed opportunities by OCC. Its method is a detailed retrospective reconstruction of one selected large failure, not a comparative test of which control system works best.

## Key numbers
- More than 330 limit/advisory breaches, January–April 2012 (p. 7); $161m versus $593m reported/midpoint loss on 16 March (p. 5); eventual loss at least $6.2bn (p. 1). The midpoint comparison is prose-supported, not inferred from flattened table columns.

## Methods and limits
- Nearly 90,000 documents, over 200 recorded conversations/messages reviewed, over 25 interviews and over 25 briefings (p. 2). Four central traders/managers were not directly interviewed (p. 3). Updated posting retained in full text; detailed exhibits remain separately linked.

## 2026-10-19 — codex-1 — gpt-6

**Provenance.** Read model-approval subsection (e), printed pp. 179–180, in the preserved report text. Adds detailed validation-process evidence to the earlier executive-summary reading. Underlying OCC supervisory letters are identified as sealed exhibits; they were not separately obtained or read.

### Facts

- The report says Model Review Group found operational/mathematical problems and requested corrective action plans, but "the action plans were, in fact, never completed" (p. 179). ^f20261019c1-1
- Senate staff found no evidence that reviewers challenged the large reduction in measured risk when the new model was adopted (p. 180): "the new VaR totals went unchallenged". Same observation period; original Senate investigative finding, not a claim that no testing at all occurred. ^f20261019c1-2
- A **6 November 2012** OCC letter is reported to identify an MRA because models "were not properly reviewed internally" and others lacked regulatory approval (p. 180, note 1025). This is the Senate quoting the OCC letter, *Examination of VaR Model Risk Management*, p. 2, PSI-OCC-17-000019, a sealed exhibit; the original was not read. Do not date the examination finding to the January 2013 order or March report. ^f20261019c1-3

### Views

- Senate staff characterize the approval process as lax because the model entered use before corrective work was complete (pp. 179–180). That judgment is distinct from the bank's later policy description and from the independent-review requirements imposed in [[JPMorgan CIO model risk controls - OCC consent order January 2013]]. ^v20261019c1-1
