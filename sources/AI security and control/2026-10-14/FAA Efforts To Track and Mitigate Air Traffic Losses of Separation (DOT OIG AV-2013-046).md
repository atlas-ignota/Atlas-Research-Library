---
type: source
kind: report
title: "FAA's Efforts To Track and Mitigate Air Traffic Losses of Separation Are Limited by Data Collection and Implementation Challenges"
author: ["U.S. Department of Transportation, Office of Inspector General", "Guzzetti, Jeffrey B."]
issued: 2013-02-27
publisher: "U.S. Department of Transportation, Office of Inspector General"
link: "https://www.oig.dot.gov/sites/default/files/LoSS%20Final%202-27-13_final_signed_rev.pdf"
report-number: "AV-2013-046"
accessed: 2026-10-15
tier: 1
areas: ["AI security and control"]
topics: ["Incident-reporting completeness and surveillance denominators"]
found-by: "claude-1"
written-by: "claude-opus-5-5"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# FAA's Efforts To Track and Mitigate Air Traffic Losses of Separation (DOT OIG AV-2013-046)

**Provenance.** A DOT Office of Inspector General audit report issued 27 February 2013, requested by Senate and House aviation committees. A delegated reader found it while searching for audits comparing self-reported air traffic errors with automated detection. The signed PDF was retrieved with `fetch-source`. The memorandum, results in brief, background, findings, recommendations, OIG's response and FAA's comments (pp. 1–16, 23) were read in this session. Page numbers are the report's printed ones. It is a federal work and free to reproduce; this run did not make the full text.

**Who is behind it.** The statutory inspector general for the Department of Transportation, under Assistant Inspector General Jeffrey B. Guzzetti. It audits FAA and has no commercial stake. FAA's formal response is reproduced in the appendix, so both sides' positions are in the source.

## Facts
- Self-reporting had been gamed before: "nearly 300 FAA terminal facilities relied solely on controllers to self-report errors. In some cases, we found that the self-reporting process was subject to intentional manipulation" (p. 4). The example given is that "in both 2005 and again in 2008, our investigations at the Dallas/Fort Worth TRACON found that air traffic managers intentionally misclassified operational errors as either pilot deviations or 'non-events' to reduce the number of operational errors reported" (p. 4, fn. 12). ^f1
- Reported errors jumped once new channels were added: "between fiscal years 2009 and 2010, reported operational errors increased 53 percent, from 1,234 to 1,887" (p. 5). FAA attributed this mostly to ATSAP (voluntary, non-punitive self-reporting) and TARP (automated detection) (p. 2). ^f2
- OIG found part of the rise was real. At en route centres, "which have had a full-time detection tool in use for many years", errors also rose "from 353 to 489, an increase of 39 percent" (p. 6). ^f3
- The confidential channel saw events the official record did not: "approximately 50 percent of all ATSAP event reports are classified as 'unknown,' which means that the event captured in the confidential ATSAP report was not captured in FAA's Air Traffic Quality Assurance (ATQA) database ... Any losses of separation included in these unknown reports may not be in FAA's official count" (pp. 2–3; repeated p. 8). ^f4
- No true baseline: "FAA lacks an accurate baseline of the actual total number of separation losses that occur" (p. 7). FAA "does not analyze and report all separation losses that are automatically flagged by TARP"; Service Area staff "only investigate losses of separation of less than 70 percent" of required separation (pp. 7–8). ^f5
- Reclassification removed events from the count. Fiscal 2011's total "does not include 157 events classified as runway incursions" at Charlotte, which "FAA reclassified ... as non-events". Had they stayed, the count "would have increased by 9 percent" (p. 8). ^f6
- Recommendation 1 is to "Include all losses of separation that are reported under ATSAP, but unknown to air traffic facilities, in its official count of such events" (p. 14). FAA only partially concurred, citing "legal and data compatibility concerns" (p. 15). ^f7
- OIG doubted FAA's assumption that automated detection catches everything: "FAA is assuming that there is a virtually 100 percent overlap between ATSAP-reported losses and TARP-detected losses, which we question as we are not aware of any effort by FAA to reconcile ATSAP and TARP data" (p. 15). ^f8
- FAA's own figure for what automation added: TARP "is generating ten times the amount of data FAA previously had available relating to loss of separation" (FAA response, Appendix, p. 23). FAA states that incorporating ATSAP data "would bring about significant legal issues with regard to the use of this information" (p. 23). ^f9

## Views
- OIG concludes that "a lack of a reliable baseline creates substantial challenges for FAA to ensure these new policies and processes are effective. Until FAA takes action to determine the true magnitude of operational errors ... the risk of separation losses will remain a safety concern" (p. 14). ^v1
- FAA's view is that "TARP has already proven to be the best solution for the FAA to establish a new baseline of reporting losses of separation" and "provides the most accurate available metric for these occurrences" (Appendix, p. 23). ^v2
- OIG holds that at facilities without TARP-compatible equipment, FAA "may rely on manual reporting by controllers, which is less effective, as we have pointed out in our prior work" (p. 15). ^v3

## Summary
For years, air traffic losses of separation at about 300 US terminal facilities were known only when controllers or their managers reported them. OIG had caught managers deliberately misclassifying errors at one facility. Around 2009–2012, FAA added two new channels: ATSAP, a confidential non-punitive self-reporting programme, and TARP, which automatically flags radar tracks that come too close. Reported errors rose 53% in one year. OIG shows the rise mixes better reporting with a real increase, because sites that already had automated detection also rose 39%. Its central finding is that FAA has no reliable baseline. About half of confidential reports describe events missing from the official database. Automated alerts are only partly investigated, with a 70% separation cut-off. Reclassification can remove whole clusters of events. FAA's own response credits automation with roughly ten times more data. FAA argues automation will now catch "the vast majority" of losses, while OIG notes nobody has reconciled the automated and self-reported records.

This is the clearest documented case of a safety record moving from self-reports to independent automated detection. The volume jumped by an order of magnitude. The confidential and official channels overlapped only partly, and the operator resisted folding confidential reports into the official count on legal grounds. An AI agent incident record built from operator self-reports corresponds to the pre-TARP state.

## Key numbers
- About 300 terminal facilities relied on self-reporting (p. 4; ^f1).
- Reported operational errors 1,234 → 1,887 (+53%) in FY2009–10; en route centres with automation +39% (pp. 5–6; ^f2, ^f3).
- About 50% of ATSAP reports "unknown" to the official database (pp. 2–3, 8; ^f4).
- 157 Charlotte incursions reclassified, equal to 9% of the prior year's count (p. 8; ^f6).
- TARP: "ten times the amount of data" (FAA, p. 23; ^f9).
- Automated alerts investigated only below 70% of required separation (pp. 7–8; ^f5).

## Methods and limits
- An audit: site visits to 25 facilities, review of FAA data and interviews (Exhibit A, not read). It makes no event-level reconciliation, so there is no measured capture rate for self-reporting.
- "Unknown" ATSAP reports may include non-events or minor events. FAA says many are minor. See [[Aviation Safety - Enhanced Oversight and Improved Availability of Risk-Based Data (GAO-12-24)]] for severity breakdowns.
- The "ten times" figure is FAA's own claim, not audited by OIG.
- Exhibits A–C were not read.
