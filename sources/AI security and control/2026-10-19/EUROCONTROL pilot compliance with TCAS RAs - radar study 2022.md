---
type: source
kind: report
title: "The assessment of pilot compliance with TCAS RAs, TCAS mode selection and serviceability using ATC radar data"
author: ["Michalski, Mateusz", "Drozdowski, Stanislaw"]
issued: 2022-02-10
publisher: "EUROCONTROL"
link: "https://skybrary.aero/sites/default/files/bookshelf/5842.pdf"
accessed: 2026-10-19
license: "Copying permitted for noncommercial use with EUROCONTROL attribution; information may not be modified without prior written permission (p. i)."
tier: 1
areas: ["AI security and control"]
topics: ["TCAS resolution-advisory authority and compliance"]
found-by: "codex-1"
written-by: "gpt-6"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# EUROCONTROL pilot compliance with TCAS RAs - radar study 2022

**Provenance.** Original EUROCONTROL radar-data study, edition 2.2, recovered through its ACAS guide and SKYbrary bibliography. Read methods, both compliance analyses and conclusions; rendered Tables 4-1 and 5-10 to check alignment. Earlier edition 1.0 is dated 1 October 2020; this edition removes duplicates/corrects calculations and adds Method B (p. 13). EUROCONTROL pilot compliance with TCAS RAs - radar study 2022 - Full text.

**Who is behind it.** EUROCONTROL Network Manager safety staff; produced to address the network's TCAS RA not followed risk priority. Authors work in NMD/SAF; document approval includes its safety leadership. It is an operational monitoring study by the organization promoting correct TCAS use, not an independent trial of training effectiveness. The reuse notice permits attributed noncommercial copying.

## Facts

- **Data period:** radar recordings cover "a period of 12 months" in core western/central European airspace (pp. 12–13), representing over nine million flight hours and more than one million proximity encounters. Exact start/end calendar dates are not disclosed here. The later 2025 guide dates this dataset to the late 2010s, before COVID; **2022 is publication/version date, not measurement year**. Original EUROCONTROL analysis. ^f1
- The final encounter set has 1,084 encounters and 1,256 initial RAs (p. 13/Table 2-1). Table 2-2 gives **1,176 first RAs lasting at least eight seconds**: "1176" (p. 14). The preceding prose instead says 1,180; preserve this internal discrepancy and use the table/result-section count with qualification. Original dataset accounting, not all European RA events. ^f2
- **Method A, eight seconds:** Table 4-1 gives 391 followed, 247 too weak, 348 opposite and 46 excessive; Figure 4-1 gives **37.9%, 23.9%, 33.7%, 4.5%**, respectively: "37.9%" (p. 19). These sum to **1,032 assessed initial RAs**, calculated from the four cells; the table's wider 1,176 includes 144 Monitor Vertical Speed RAs that are not assessed. Row/column alignment visually checked. Original analysis of the twelve-month dataset. ^f3
- **Method B, eight seconds:** Table 5-10/Figure 5-5 gives 492 following (**55.0%**), 281 weak (**31.4%**), 77 no response (**8.6%**), 9 opposite (**1.0%**) and 35 excessive (**3.9%**), with "Total" **894** (p. 50). This is the table's denominator, not 1,176 or 1,032. Row/column alignment visually checked. Original analysis; a weak response is not identical to deliberate refusal or no response. ^f4
- **Method B, twelve seconds:** the same table has **803** RAs still assessed: 431 following (**53.7%**), 228 weak (**28.4%**), 46 no response (**5.7%**), 10 opposite (**1.2%**) and 88 excessive (**11.0%**) (p. 50, "53.7%"). The denominator changes with assessment time. Original analysis, not a longitudinal claim that individual pilots became less compliant. ^f5
- Method B allows five seconds to begin responding, 0.25 g acceleration and a ±300 ft/min measurement tolerance (p. 41): "5 seconds". It measures change toward the required rate, whereas Method A classifies achieved vertical rate against fixed thresholds. Radar trackers update every four seconds and RA downlinks lack timestamps (p. 17). Original operational definitions/limitations. ^f6

## Views

- The authors conclude that both methods indicate inadequate compliance, but warn Method A may overcount opposite-sense responses; airborne data are needed to establish which assessment is better (pp. 78–79). The approximately 34% versus 1% figures must not be described as a measured improvement over time. ^v1
- They recommend operator monitoring, feedback and corrective action (p. 79). They explicitly did not investigate the reasons for noncompliance (p. 12), and acknowledge limited ability to infer changes in collision safety from the observed responses (pp. 78–79). ^v2

## Summary

The report is an unusually useful primary source because it publishes both an alarming original compliance classification and a revised one. The revised method addresses the fact that a pilot receiving an RA while already moving vertically may be reacting correctly without yet reaching the final commanded vertical rate. Consequently, the observed categories depend on the measurement rule as well as on the aircraft's behavior.

The often-repeated original headline is 38% correctly followed and 34% opposite after eight seconds. The report's later Method B instead gives 55% following, 31% weak, 9% no response, 1% opposite and 4% excessive at that time (p. 50). Those are different assessment outputs within one underlying recording campaign, with different assessed totals; they are not independent surveys or before/after evidence for a new rule. The method definitions also differ in whether opposite refers to achieved vertical rate or change in rate.

Tables are essential. The large first-RA count includes preventive Monitor Vertical Speed advisories that were not classified, and the Method B overall table has a narrower denominator than the Method A table. The twelve-second assessment also loses RAs that have ended. The report does not reconcile every difference in those population totals. This note therefore retains the actual cell counts and does not present the two methods as a controlled comparison on identical event subsets.

The study supports monitoring of actual response performance. It cannot identify which noncompliant events reflect controller conflict, visual judgment, performance limits, intentional disregard or measurement error. Nor does every imperfect maneuver correspond to an imminent collision.

## Key numbers

- Method A at +8 s: 391/1,032 followed; 348/1,032 opposite (Table 4-1, p. 19; denominator calculated from classified cells).
- Method B at +8 s: 492/894 following; 9/894 opposite (Table 5-10, p. 50).
- Method B at +12 s: 431/803 following; 10/803 opposite (same table).

## Methods and limits

- Mode S RA downlinks joined to radar tracks; tracker smoothing, latency, altitude quantization and missing precise RA onset affect classification (p. 17).
- Initial RAs only for Method B; short RAs and Monitor Vertical Speed RAs excluded. No multi-threat encounter occurred in this recorded set (pp. 13–14, 41).
- Calendar endpoints remain undisclosed. Do not relabel publication year as the data period or carry these proportions over to today's traffic without a new dataset.
