---
type: source
kind: report
title: "Hospital Incident Reporting Systems Do Not Capture Most Patient Harm"
author: ["U.S. Department of Health and Human Services, Office of Inspector General", "Levinson, Daniel R."]
issued: 2012-01
publisher: "U.S. Department of Health and Human Services, Office of Inspector General"
link: "https://oig.hhs.gov/oei/reports/oei-06-09-00091.pdf"
report-number: "OEI-06-09-00091"
accessed: 2026-10-15
tier: 1
areas: ["AI security and control"]
topics: ["AI incident reporting regimes and precedents","Incident-reporting completeness and surveillance denominators"]
found-by: "claude-1"
written-by: "claude-opus-5-5"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# Hospital Incident Reporting Systems Do Not Capture Most Patient Harm

**Provenance.** An HHS Office of Inspector General evaluation report (January 2012, OEI-06-09-00091). Its PDF was retrieved with `fetch-source` in this session and the executive summary, methodology and first findings (pp. i–13) were read. A delegated reader found it while searching for measured under-reporting rates. Page numbers are the report's printed ones. The full text is a federal work, so it is free to reproduce; this run did not make it.

**Who is behind it.** The statutory inspector general for HHS, issued under Inspector General Daniel R. Levinson and conducted under CIGIE inspection standards (p. 9). It reviews programmes run by HHS agencies (CMS, AHRQ). There is no vendor or advocacy interest. It is the follow-on to OIG's own 2010 national incidence study, so the reference standard and the audit come from the same office.

## Facts
- Headline: "Of the events experienced by Medicare beneficiaries discharged in October 2008, hospital incident reporting systems captured only an estimated 14 percent" (Executive Summary, p. ii; repeated on p. 12). This is the report's own measurement. Appendix C gives events not captured as 86.4% and captured as 13.7% (n=293). ^f1
- The most serious harm was not reported more often: "hospital staff reported only 2 of the 18 most serious events in our sample (i.e., those events that resulted in permanent disability or death)" (p. 12). ^f2
- Even events on recognised must-know lists were missed: "Incident reporting systems did not capture any of the five NQF Serious Reportable Events and only one of the eight Medicare HAC events in our sample" (p. 12). ^f3
- Why events went unreported: administrators classified unreported events as ones "that staff did not perceive as reportable (62 percent of all events) or that staff commonly reported but did not report in this case (25 percent)" (Executive Summary, p. ii). ^f4
- Every hospital had a system: "All of the 189 hospitals in which an event occurred reported using general incident reporting systems" (p. 10). Yet "none of the hospitals maintained a list of events required to be reported to incident reporting systems" (p. 10). ^f5
- The reference standard was independent of the reporting system. It came from a random sample of 780 Medicare beneficiaries, reviewed in two stages: nurse screening with "a modified version of the Institute for Healthcare Improvement's Global Trigger Tool", then physician review. This identified 302 harm events, of which hospitals answered for 293 (pp. 6–7). ^f6
- Hospitals still lean on the systems: administrators "rely on incident reporting systems primarily because they value staff accounts of events" (Executive Summary, p. ii). "Twenty-two of the thirty-four administrators indicated that underreporting of events by hospital staff leads to inaccurate measurement of patient harm" (p. 11). ^f7
- Learning after reports was thin: "28 of the 40 reported events led to investigations and 5 led to policy changes" (Executive Summary, p. ii). ^f8
- Overseers checked results, not collection: accreditors "focus on how event information is used rather than how it is collected" (Executive Summary, p. ii). ^f9
- OIG's stated limitation points toward undercounting capture: the two-year gap, confidentiality and liability concerns, and poor recordkeeping "could result in our underestimating the extent to which hospital incident reporting systems capture events" (p. 9). ^f10

## Views
- OIG recommends that AHRQ and CMS "create a list of potentially reportable events" and that CMS give surveyors guidance on assessing "the adequacy of hospital event collection efforts" (Executive Summary, p. iii). Its reasoning is that unclear reportability, not refusal, drove most non-reporting. AHRQ and CMS concurred (p. iv). ^v1
- Hospital administrators worry that under-reporting skews resources "toward prevention of more easily identifiable occurrences that happen at a point in time (such as patient falls) rather than complex events that occur over a longer period" (p. 11). This is a view held by administrators, as reported by OIG. ^v2

## Summary
OIG took the patient-harm events its 2010 national incidence study had found in a random sample of Medicare inpatients discharged in October 2008. That study found them by trigger-tool nurse screening plus physician review. OIG then asked each hospital whether its own incident reporting system had captured each event, with documentation. Of 293 events, hospitals' systems captured an estimated 14%. Serious events fared no better: 2 of 18 deaths or permanent disabilities were reported, and none of the five "never events" on the NQF list. Hospitals blamed unclear expectations: most unreported harm was not perceived as reportable. All hospitals had systems and claimed to want everything reported, but none kept a list of what must be reported. Reports that were filed led mostly to investigations and rarely to policy change, and accreditors did not look at how event information was collected. The fix OIG proposes is a list of reportable events and surveyor scrutiny of collection, not mandatory external reporting.

The analogy is close. The [[AI agent incident record]] is built from operator self-reports, like hospital incident systems. This study measured such a record against an independent, active search of the same population and found it captured about one event in seven. The main failure was that reporters did not recognise the event as reportable.

## Key numbers
- 14% captured (13.7%, 95% CI in Appendix C); 86% not captured (Executive Summary p. ii; p. 12; ^f1).
- 2 of 18 most serious events reported (p. 12; ^f2).
- 0 of 5 NQF Serious Reportable Events; 1 of 8 Medicare HAC events (p. 12; ^f3).
- 62% of all events not perceived as reportable; 25% normally reported but missed (p. ii; ^f4).
- 189 hospitals, 293 events, 97% response (pp. 7, 10; ^f5, ^f6).
- 40 reported events → 28 investigations → 5 policy changes (p. ii; ^f8).

## Methods and limits
- The reference standard is a trigger-tool chart review. It misses events not visible in records, so true harm is higher than 293 events.
- Capture depends on hospitals' own answers two years after the fact. OIG says this could understate capture (^f10).
- Medicare inpatients only, one discharge month (October 2008), US hospitals only.
- The hospital incident systems are internal and voluntary. Medicare requires hospitals to track harm but does not specify the means (p. 3). This is therefore a measurement of an internal self-report channel, not of a mandatory external one.
- Read in this session: pp. i–13. Appendix C was seen only as the two percentages; Appendix D (rates by event category) was not read.
