---
type: "source"
kind: "report"
title: "SIL Calculations: Practical Guidance in the used of IEC 61508-6:2010"
author: ["The 61508 Association"]
issued: "2024-06-07"
publisher: "The 61508 Association"
link: "https://61508.org/wp-content/uploads/2024/11/10B-SIL-Calculations-and-use-of-IEC-61508-6.pdf"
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

# SIL calculations — IEC beta factors in association guidance

## Provenance
Read selected workshop slides and visually inspected locally rendered slides 13–14. Source text downloaded as 62600b6ca2111fef.txt. The Annex D table is an embedded image absent from ordinary extraction; images codex2-iec-slide13.png and slide14.png verified its values and subscripts. Date is 07/06/2024 in this UK association's footer, interpreted as June 7; upload URL is November 2024. This is a separate work from the official IEC standard note.

## Who is behind it
Cross-industry association of users, manufacturers, integrators, consultants and certifiers. It offers practical training in applying IEC 61508. This is industry guidance reproducing standard tables, not the official licensed full edition, a regulator's certification decision or an empirical experiment.

## Facts
- Slide 13 reproduces IEC Table D.4, headed “Calculation of” beta_int or beta_D_int. The score-to-value mapping shown for logic subsystems is .5%, 1%, 2%, 5%, and for sensors/final elements 1%, 2%, 5%, 10%, respectively for scores 120 or above, 70–120, 45–70 and less than 45. As of the 2024 workshop; repeating IEC's table, not measured failure frequencies. The full official Annex D was not obtained. ^f1
- The slide describes beta_int as associated with a “1oo2 system”; slide 14 applies architecture multipliers, including .5 for 1oo3 and 1.5 for 2oo3 (Table D.5 reproduction). As of 2024; secondary reproduction of standard methodology. Do not treat either table as a measured model-monitor joint probability. ^f2

## Views
- The association says conservative beta values are often used without proper evaluation (slide 13). Library inference: scoring and architecture assumptions require justification; these hardware-model inputs do not establish error independence for independently built software or AI models. ^v1

## Methods and limits
The workshop concerns random hardware failure calculations (slides 5/7). Official IEC preview independently confirms Annex D's hardware scope. The score rows are reproduced exactly as the image labels them; boundary conventions and full scoring conditions were not audited. Notes 1–2 in the reproduced image specifically use beta_D_int; text extraction/search reconstruction can lose that subscript. Do not generalize those notes to an undifferentiated beta.
