---
type: source
kind: paper
title: "A Primer to the Structure, Content and Linkage of the FDA's Manufacturer and User Facility Device Experience (MAUDE) Files"
author: ["Ensign, Lisa Garnsey", "Cohen, K. Bretonnel"]
issued: 2017-06-14
publisher: "eGEMs (Generating Evidence & Methods to improve patient outcomes)"
link: "https://doi.org/10.5334/egems.221"
doi: "10.5334/egems.221"
accessed: 2026-10-15
license: "CC BY-NC-ND 3.0"
tier: 2
areas: ["AI security and control"]
topics: ["Incident report fields and coding reliability"]
found-by: "claude-1"
written-by: "claude-opus-5-5"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# A Primer to the MAUDE files: field availability (Ensign and Cohen, eGEMs 2017)

**Provenance.** A peer-reviewed methods article in eGEMs 5(1):12. A delegated reader retrieved it from Europe PMC (PMC5994953) with `fetch-source`, while searching for measured completeness of medical-device report fields. This lane read the whole extracted text in this session. The text has no page numbers, so locations are section headings. Related library notes: [[About MAUDE - FDA database limitations]] and [[Adverse Events in Robotic Surgery - 14 Years of FDA Data (Alemzadeh et al 2016)]].

**Who is behind it.** University of Colorado researchers (Ensign, a doctoral researcher text-mining MAUDE for recall prediction; Cohen, a biomedical text-mining specialist). Funded by NIH/NCATS Colorado CTSI grant UL1 TR001082 (Acknowledgements). The authors are experienced users of the data, not FDA staff. Most figures are approximate counts from MAUDE files through 2013, not a formal audit.

## Facts
- Scale and structure: MAUDE has "over 4 million records" in "135 fields in four primary (Master Event, Device, Patient, Text) and two supplemental (Device Problems and Problem Code Descriptions) file types" (Abstract). Data run through 2013. ^f1
- The coded problem field is mostly empty or uninformative: "Approximately one-third of MAUDE reports have one or more reported DEVICE PROBLEM CODEs . However, a quarter of these are not informative (e.g., assigned codes equating to 'No Information', 'Not applicable', 'No code available')" (Device Problems, Data Availability). The summary section gives "Device Problem information is available for just 32 percent of records" (MAUDE Data Availability Summary). ^f2
- Outcome fields: "outcome or treatment information is present for only 71 percent of the Patient file records and only 26 percent include both" (MAUDE Data Availability Summary). ^f3
- Dates in narratives: "DATE REPORT is missing for 75 percent of Text file records and when populated contains a small number of records with illogical dates extending back to 1900" (Text Data, Technical Tips). ^f4
- The manufacturer's evaluation is nearly absent. Supplemental Table 2 shows text records of type "H3 = Manufacturer's device evaluation information" at "<1%" of Text file records through 2013, against 50% adverse-event descriptions and 49% manufacturer narratives. "Even when populated, text in the H3 field typically points back to information in the H10 field or indicates only that an investigation is pending or in process" (Text Data). ^f5
- No validation on entry: product codes "are neither structured in a hierarchical manner nor validated upon entry", and the problem-code field "is not verified upon entry" (Device Data; Device Problems). ^f6
- Patient demographics such as "age at the time of the event, date of birth, gender and weight" are "not provided in the publicly-available MAUDE database" (Patient Data). ^f7
- Duplicate events: "Approximately 8 percent of the Master Event file records share an EVENT KEY", and about 10 percent of reports have supplemental text submissions (Master Event Data; Text Data). ^f8

## Views
- The authors advise that "if a research question depends upon coded problems, this will greatly limit the available data", and suggest "data mining the Text file information in order to identify product problems when DEVICE PROBLEM CODEs are not provided" (MAUDE Data Availability Summary). They call the reported proportions "'best case' scenarios". ^v1

## Summary
In the US mandatory medical-device reporting system, most reports come from manufacturers. The structured fields an analyst most needs are the ones least filled. A usable device-problem code exists for about a third of reports, a quarter of those say "no information", and the manufacturer's device-evaluation field is close to empty. Dates within narratives are missing three times in four. Codes are not validated, so the wrong product can be coded. The free-text narrative, by contrast, is present for the vast majority of reports and becomes the working evidence, which is why the authors recommend text mining. Public release also strips patient demographics, so public completeness differs from what the FDA holds.

For AI agent incident formats, a mandatory regime with coded fields still produced reports whose structured cause and evaluation fields were mostly empty. The narrative carried the information, and the evaluation step (the analogue of an operator's post-incident analysis) was rarely reported in usable form. This is Library inference.

## Key numbers
- 32% of records with device-problem data; about a quarter of codes uninformative (^f2).
- 71% of patient records with outcome or treatment, 26% with both (^f3).
- 75% of text records missing DATE REPORT (^f4).
- Under 1% of text records are manufacturer evaluations (^f5).
- About 8% of master records share an event key (^f8).

## Methods and limits
- Descriptive experience report on files through 2013, with approximate percentages and no sampling protocol. FDA moved to IMDRF-harmonised codes later, and this lane found no newer field-level audit.
- Proportions are shares of records in the public files, not of what was submitted to the FDA.
