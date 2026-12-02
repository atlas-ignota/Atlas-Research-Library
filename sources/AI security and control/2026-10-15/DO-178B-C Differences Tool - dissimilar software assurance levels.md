---
type: "source"
kind: "report"
title: "DO-178B/C Differences Tool"
author: ["Federal Aviation Administration, Aviation Safety"]
issued: "2014-03-15"
publisher: "Federal Aviation Administration"
link: "https://www.faa.gov/sites/faa.gov/files/aircraft/air_cert/design_approvals/air_software/differences_tool.pdf"
report-number: "Revision 010"
accessed: "2026-10-15"
tier: 3
areas: ["AI security and control"]
topics: ["Diverse AI monitors and common-cause failure"]
found-by: "codex-2"
written-by: "gpt-6"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# DO-178B/C Differences Tool — dissimilar software

## Provenance
Read selected dissimilar-software entries in FAA/AVS Revision 010, dated 3/15/2014, with delegated reader locating the entry. Downloaded 011b2f7f0eeca975.txt. Found through aircraft dissimilar-software guidance searches. The underlying full DO-178C was not obtained; the tool is a comparison aid, not the normative standard.

## Who is behind it
FAA Aviation Safety comparison of DO-178B and DO-178C. Primary government explanation of changed text, but the standard's complete context and an actual certification decision require separate review. No empirical independence measurements.

## Facts
- For DO-178C §12.3.2.1's independence of multiple-version dissimilar software, the tool records the added note: “Reduction of software levels is not discussed or intended.” (printed p.17; repeated in later crosswalks). As of 2014-03-15; repeats the standard's note, which was not independently read in the licensed full edition. ^f1

## Views
- Library inference: this section cannot support automatically lowering software assurance levels merely because multiple dissimilar versions exist. It addresses independence, while the system safety/level determination context sits elsewhere. ^v1
