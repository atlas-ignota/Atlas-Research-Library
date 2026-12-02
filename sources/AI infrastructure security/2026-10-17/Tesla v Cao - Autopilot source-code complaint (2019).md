---
type: "source"
kind: "report"
accessed: "2026-10-17"
tier: 2
areas: ["AI infrastructure security"]
topics: ["Human insider detection and timely containment"]
found-by: "codex-1"
written-by: "gpt-6 (Codex)"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
title: "Tesla, Inc. v. Guangzhi Cao — Complaint"
author: ["Tesla, Inc."]
issued: "2019-03-21"
publisher: "United States District Court, Northern District of California"
link: "https://storage.courtlistener.com/recap/gov.uscourts.cand.339740/gov.uscourts.cand.339740.1.0_1.pdf"
report-number: "3:19-cv-01463-VC, Document 1"
---

# Tesla, Inc. v. Guangzhi Cao — Complaint

**Provenance.** Original 14-page pleading read from a public court-file mirror; relevant factual sections checked in the helper extraction. Another copy is at [Butzel](https://www.butzel.com/assets/htmldocuments/TeslavCao.pdf). Outcome: [[Tesla v Cao - Joint dismissal and admissions (2021)]].

**Who is behind it.** Tesla's litigation counsel. All taking, concealment and competitive-use claims in this work are allegations, even where the pleading describes a forensic analysis.

## Facts

- Tesla identifies "firmware, Autopilot, and neural net source code repositories" (¶15, printed p.3). The neural-net repository trains networks using datasets rather than running directly in vehicles. As of March 2019; original plaintiff's description, not weight files. ^f1
- It alleges repository backups containing "more than 300,000 individual files and directories" (¶31, printed p.8), specifically between March 25 and December 26, 2018, via personal iCloud. It also alleges earlier 2017–18 uploads, zipped repositories, disconnection of the account and deletion of local files/history (¶¶31–34). As of March 2019; original allegations. ^f2
- The stated discovery date is "until late February 2019" (¶34, printed p.8), after Cao's January 4 departure. From the first specifically dated March 25, 2018 backup this is about eleven months, and from December 26 about two months. As of March 2019; calculated from plaintiff's chronology; no exact discovery day or initiating alert given. ^f3

## Views

- Tesla argues retention would give a competing autonomy developer a development advantage. The complaint does not demonstrate receiving-firm use; its fear of future use and its account of possession must remain separate. ^v1

## Summary

Tesla alleged that an engineer moving to XMotors copied complete repositories into personal cloud storage while employed, retained access and obscured traces before leaving. The material included operational software and source code used to train neural networks, making this a direct example of alleged theft of training infrastructure and methods rather than trained parameters.

The chronology supports a range of delays depending on the starting event: the first backup specified by date, the last backup, or departure. The complaint gives only a late-February discovery window and does not describe a detector that caught the initial cloud synchronization. Subsequent jointly stated admissions establish uploading and retention more firmly, but do not establish the complaint's competitive-use theory.

## Key numbers

- More than 300,000 files **and directories**, not 300,000 independently identified secrets (¶31).
- About eleven months from first specifically dated backup; about two months from last (¶¶31,34; calculated).

## Methods and limits

Adversarial pleading based on Tesla's investigation. No independent forensics, precise first-copy date for 2017 uploads, detection mechanism or adjudicated XMotors use. Printed page numbering starts after the civil cover sheet.
