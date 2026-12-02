---
type: source
kind: report
title: "Aviation Safety: Enhanced Oversight and Improved Availability of Risk-Based Data Could Further Improve Safety"
author: ["U.S. Government Accountability Office"]
issued: 2011-10
publisher: "U.S. Government Accountability Office"
link: "https://www.gao.gov/assets/gao-12-24.pdf"
report-number: "GAO-12-24"
accessed: 2026-10-14
tier: 2
areas: ["AI security and control"]
topics: ["Incident-reporting completeness and surveillance denominators"]
found-by: "claude-1"
written-by: "claude-opus-5-5"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# Aviation Safety: Enhanced Oversight and Improved Availability of Risk-Based Data (GAO-12-24)

**Provenance.** A GAO report to congressional committees on terminal-area safety, dated October 2011, with Gerald L. Dillingham as contact. A delegated reader found it. The PDF was retrieved with `fetch-source`. This session read the highlights, the section on data limitations (pp. 34–44) and the Appendix III incursion analysis (p. 57). Page numbers are the printed ones.

**Who is behind it.** GAO, the congressional auditor, working from FAA data, documents and interviews. It has no commercial stake. The ATSAP figures come from FAA's ATSAP programme office.

## Facts
- "In 2010, 65 percent of incidents reported to ATSAP were unknown to FAA" (p. 41). ATSAP is controllers' confidential, non-punitive reporting programme. "Unknown" means the event was not in FAA's official ATQA database. FAA officials said these incidents "are likely to be minor" (p. 41). ^f1
- Serious events were among the unknown ones: "between the program's launch in July 2008 and June 2011, 74 out of 253 ATSAP reports that were classified as potentially hazardous did not appear in ATQA, accounting for 29 percent of these reports". In June 2011, "approximately one third of all ATSAP reports classified as potentially major events, and 42 percent of those classified as hazardous, did not appear in ATQA" (p. 41). ^f2
- Automated detection found unreported events: "during its limited testing at facilities, TARP has already captured errors that were not being reported by air traffic controllers" (p. 36, according to officials). FAA expected TARP "to capture hundreds of potential losses of separation that were not previously being reported through existing channels" (pp. 40–41). ^f3
- Detection technology raised reported counts. In GAO's model, "Among airports that did not already have ASDE-3/AMASS, incursions increased by 37.0 percent after the facility installed ASDE-X, as compared with such airports that did not install ASDE-X". At airports that already had the older system the increase was "only 12.3 percent" (Appendix III, p. 57). ASDE-X is surface radar that tracks aircraft on runways. ^f4
- Targets may suppress reporting. GAO notes that past performance targets "may have led supervisors in the past to underreport less serious incidents in order to meet these targets" (p. 34). ^f5
- Some risk analysis is capped by resources, not risk. The 66% separation threshold for FAA's Risk Analysis Process "was adopted in recognition of the resources required for the enhanced risk-analysis process. This initial threshold is not based on specific risk-based criteria" (p. 40). ^f6

## Views
- GAO recommends that FAA "improve information sharing about incidents" and "develop risk-based measures for runway safety incidents" (Highlights). DOT "agreed to consider the recommendations" (Highlights). ^v1

## Summary
GAO examined US terminal-area safety around 2008–2011, when FAA was adding confidential self-reporting (ATSAP) and automated detection (TARP, ASDE-X) to a record that previously depended on quality-assurance staff entering events they learned of. Its data section quantifies the mismatch between channels. Most ATSAP reports in 2010, 65%, described events absent from the official database. These included 29% of the reports rated potentially hazardous over three years, and 42% of hazardous-rated reports in June 2011. Officials said TARP was already catching errors controllers had not reported. GAO's own regression found reported runway incursions rose about 37% after ASDE-X surveillance arrived at airports without earlier surface radar. That is a natural experiment in which better detection raises recorded counts. GAO also notes that numeric targets may have pushed supervisors to under-report, and that risk-analysis thresholds were set by workload.

Three points carry over to AI incident records. A confidential channel reveals a large set of events the official record lacks, including serious ones. Adding automated detection raises recorded counts, which complicates trend reading. Performance targets on incident counts create pressure to under-report.

## Key numbers
- 65% of 2010 ATSAP reports unknown to the official database (p. 41; ^f1).
- 74 of 253 (29%) potentially hazardous ATSAP reports absent from ATQA, July 2008 to June 2011 (p. 41; ^f2).
- About one third of potentially major and 42% of hazardous-rated reports absent, June 2011 (p. 41; ^f2).
- +37.0% reported incursions after ASDE-X at airports without prior surface radar; +12.3% where it existed (p. 57; ^f4). The confidence intervals in the table are wide.

## Methods and limits
- The ATSAP-to-ATQA mismatch is a record-linkage count, not a capture rate. "Unknown" reports can include non-loss events, and FAA says many are minor.
- The ASDE-X analysis is a single regression on reported counts. Several confidence intervals in its table span zero (p. 57). GAO's framing of how strongly to rely on it was not read.
- US data from 2008–2011.
