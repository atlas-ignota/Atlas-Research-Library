---
type: "source"
kind: "legislation"
title: "Consolidated Audit Trail"
author: ["U.S. Securities and Exchange Commission"]
issued: 2012-07-18
publisher: "U.S. Securities and Exchange Commission"
link: "https://www.sec.gov/rules/final/2012/34-67457.pdf"
accessed: 2026-10-17
tier: 1
areas: ["AI security and control"]
topics: ["Consolidated audit trails and financial incident reconstruction"]
found-by: "codex-1"
written-by: "gpt-6"
bib: "page"
retracted: false
report-number: "Release No. 34-67457; File No. S7-11-10"
status: "unreviewed"
standing: "noncanonical"
---

# Consolidated Audit Trail

**Provenance.** Original 351-page adopting release for Rule 613, retrieved with fetch-source. Read the introduction, prior-data-system limitations, cost-estimation discussion and final rule text. Release date July 18, 2012; the open meeting was July 11. These differ from effectiveness and any operating milestone.

**Who is behind it.** SEC rule and economic analysis, incorporating industry comments. It states enforceable plan requirements and agency expectations; comments summarized within it remain the named commenters' views. The original rule is preserved as adopted, not presented as the current post-exemption CAT specification.

## Facts
- **Legal step and effective date:** the release requires SROs "to submit a national market system" plan to create and operate CAT; "EFFECTIVE DATE: October 1, 2012" (p.1). Original legal text, issued July 18, 2012. This mandated a plan; it did not put a working trail into service. ^f1
- **Old records could not reconstruct books:** SEC staff found it was not possible "to accurately or comprehensively reconstruct exchange and ATS equity limit order books for NMS securities" from existing audit trails for May 6 (pp.31–32). Original agency account. The release also describes absent customer identities, inconsistent cross-venue formats and incomplete exchange/principal-order/options coverage (pp.28–33). ^f2
- **Matched-record quality limit:** "approximately 2% of reportable OATS data related to exchange orders could not be linked with matching exchange data" (p.29 n.64, November 28, 2011–February 24, 2012). SEC repeats FINRA's representation to staff; the underlying staff memorandum was not separately read. This is not a measured error rate for May 6 or for CAT. ^f3
- **Capture and delivery are separate:** reportable events must be recorded "contemporaneously with the reportable event" but delivered "by 8:00 a.m. Eastern Time on the trading day following" recording (Rule 613(c)(3), p.334). Original rule; next-day reporting replaced the proposal's real-time transmission. ^f4
- **Identity, linkage and clock duties:** the repository must link "all events pertaining to the same originating order"; timestamps must be "at least to the millisecond" and clocks synchronized to NIST time (Rules 613(d), (e)(1), pp.339–340). Original legal baseline, 2012. ^f5
- **Retention/access and audit of access:** retain directly searchable information "for a period of not less than five years"; the processor must "Maintain a record of all instances where such persons access the data" (Rules 613(e)(8), (e)(4)(i)(C)(3), pp.344,342). Original requirement. These duties distinguish incident records from records of investigators' access. ^f6
- **Old cost estimate was not a final CAT invoice:** the release describes the proposal's "approximately $4 billion cost estimate for the creation and implementation" and says its methodology "may be no longer suitable" after design changes (pp.16–17). This is a 2010-proposal estimate discussed in 2012, not realized expenditure or the 2016 approved plan estimate; the SEC deferred detailed implementation economics until plan approval. ^f7
- **Timelines begin after plan effectiveness:** SRO data within one year, large member reporting within two and small member reporting within three (Rule 613(a)(3)(iii), (v)–(vi), pp.331–332: "Within one year", "Within two years", "Within three years"). Original rule; these are relative legal deadlines, not actual completion dates. ^f8

## Views
- The SEC reasons that customer identities, consistent timestamps and lifecycle linkage will improve market surveillance and reconstruction, reduce false signals and allow earlier identification of coordinated activity (§II.A.2). The asserted benefit is prospective; the release does not measure a delivered system. ^v1
- It treats plan design and economic assessment as a multistage process rather than committing to the original proposal's cost assumptions (§I, pp.16–17). This is important when later litigants compare original estimates with actual spending. ^v2

## Summary
Rule 613 required exchanges and FINRA to develop a common market audit trail through a separately approved NMS plan. Its baseline is contemporaneous capture with next-morning delivery, customer and reporter identification, linked lifecycle records, synchronized clocks, searchable retention and regulator access. Security includes restricted use, designated access, identity checks, access records and error-correction requirements. It is a mandate to build an evidence system, with implementation left to further design and approval.

The adopting analysis explains why merely requesting existing data was insufficient. Prior systems covered different entities and products, used incompatible conventions, lacked common customers and could leave unmatched routes permanently unresolved. Staff could not fully reconstruct May 6 exchange and ATS limit books from existing audit trails. Collecting more data and collecting linkable evidence are thus distinct improvements.

Cost comparisons require special care. The roughly $4 billion figure belongs to the earlier real-time/new-build proposal; in 2012 the Commission explicitly said changed technical requirements undermined that methodology. Later 2016 plan estimates and 2022/2023 costs should be recorded separately. Likewise, rule adoption and effectiveness precede plan approval and reporting phases by years. See [[Statement on Status of the Consolidated Audit Trail - 2018]] and [[CAT Quarterly Progress Report - Q2 and Q3 2024]].

## Key numbers
- October 1, 2012 effectiveness; 8 a.m. next trading day delivery; millisecond-or-finer timestamps; at least five years retention (f1, f4–f6).
- Roughly $4 billion is a superseded proposal estimate, not actual cost (f7).

## Methods and limits
Historical legal text plus agency economic reasoning. Later exemptions amend implementation; consult [[CAT Customer Identity Exemptive Relief - February 2025]] before describing natural-person fields. The 2% OATS figure repeats FINRA and has its own 2011–2012 observation window. Final rule clauses, rather than proposed-rule summaries, support the obligations above.
