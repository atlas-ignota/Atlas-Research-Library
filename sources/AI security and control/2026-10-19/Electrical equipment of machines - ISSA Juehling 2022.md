---
type: "source"
accessed: "2026-10-19"
areas: ["AI security and control"]
topics: ["Machinery stopping and functional safety standards"]
found-by: "codex-2"
written-by: "gpt-6"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
kind: "report"
title: "Electrical equipment of machines according to IEC 60 204-1"
author: ["Jühling, Jens"]
issued: 2022
publisher: "ISSA Section Machine and System Safety"
link: "https://www.safe-machines-at-work.org/fileadmin/user_upload/pdf/control_devices/Seminars_Functional_Safety_and_Validation/2022_JJ_Presentation_IEC_60_204-1.pdf"
tier: 2
---

# Electrical equipment of machines according to IEC 60 204-1

**Provenance.** Original seminar slides read; 45 numbered slides in 23 PDF pages. Cover says May 2022, handout header 07.06.2022; no precise issue day inferred. [Seminar page](https://www.safe-machines-at-work.org/control-devices/seminars-functional-safety-and-validation) identifies the Detroit May 23–24 seminar and speaker.

**Who is behind it.** Jens Jühling of German accident insurer BGETEM, teaching through ISSA; occupational-safety expertise. Educational interpretation of IEC 60204-1:2016-10, not the purchased standard or product certification. Funding not stated.

## Facts

- Category 0 is an "uncontrolled shut-down" with immediate power disconnection; category 1 controls deceleration then disconnects power; category 2 retains power "during standstill" (slide 15). As of 2022; repeats [IEC 60204-1](https://webstore.iec.ch/en/publication/26037). ^f1
- The usual emergency stop uses 0 or 1, but an exception allows retained actuator power after a controlled stop to avoid added risks: "The stopped condition shall be monitored"; detected loss requires safe power removal (slide 20). As of 2022; same standard provenance. ^f2
- Reset does not command restart: "Resetting may not initiate a restart!" (slide 19). As of 2022; same provenance. ^f3

## Views

- Jühling distinguishes emergency stopping from emergency electrical switching-off and emphasizes risk assessment and complementary protective measures (slides 16–24). No confidence interval or measured reliability. ^v1

## Summary

The slides explain stop behavior separately from control-system reliability standards. They preserve a qualification easily lost in summaries: retained power may avoid a new hazard, but demands monitored standstill and a safe response to failure. Slide 19's simplified prohibition of category 2 should be read with slide 20's explicit exception. The deck also discusses loss-of-signal stopping for wireless controls (25–26).

## Key numbers

- Categories 0/1/2 classify stop behavior (15), not architectural fault tolerance or SIL.

## Methods and limits

Expert teaching based on the 2016 edition; no machine test sample or measured failure rate. The full standard and 2021 amendment clauses were not compared.
