---
type: source
kind: report
title: "Delta Air Lines, Inc. v. CrowdStrike, Inc. — Complaint"
author: ["Delta Air Lines, Inc."]
issued: 2024-10-25
publisher: "Superior Court of Fulton County, Georgia"
link: "https://cdn.arstechnica.net/wp-content/uploads/2024/10/Delta-v-CrowdStrike-Complaint-10-25-24.pdf"
accessed: 2026-10-15
tier: 2
areas: ["AI security and control"]
topics: ["Emergency provider interventions and customer authorization"]
found-by: "codex-2"
written-by: "gpt-6"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# Delta Air Lines, Inc. v. CrowdStrike, Inc. — Complaint

**Provenance.** Read the original plaintiff's pleading, especially pp. 1–3, 12, 15–22, 25–29 and 32–33, in an Ars-hosted copy. This is a court-filed document, not the host's news summary. Companion position: [[CrowdStrike Delta complaint - Negotiated liability terms and contested recovery]].

**Who is behind it.** Delta and its lawyers seek damages for the outage. Statements about system permissions, backdoors, technical certification and fault are adversarial allegations, not findings. The actual full executed agreement is not attached in the copy read.

## Facts
- Delta alleges deployment occurred "without requesting consent" despite its disabling automatic-update settings (¶43, p. 17; also ¶¶1–2, 54–57). As of filing 2024-10-25; original customer allegation. This records the objection, not proof the installed setting legally covered Rapid Response Content. ^f1
- The pleading reproduces an agreement promise against "any unauthorized" software routines permitting unauthorized access or disabling/modifying/damaging customer systems (¶42, p. 17; ¶60; ¶100(b)). As of filing; original pleading quoting the contract, not independent verification of the complete signed text. ^f2
- Delta alleges it "would have never agreed" to the undisclosed content-update process and wanted its own staging/testing before deployment (¶37, p. 15; ¶¶54–57, p. 22). As of filing; original customer account of preference/knowledge. ^f3

## Views
- Delta argues the content/driver distinction concealed a process outside its permission, and pleads trespass, contract, fraud and gross-negligence theories. Its assertions that an access violation proves unauthorized intrusion or that the RCA conceded a legal consent duty are Delta's characterizations, not technical or judicial conclusions adopted here. ^v1

## Summary
The complaint reveals a contested authorization boundary hidden by the word update. Delta says it chose to disable automatic updates yet still received content that changed kernel-level behavior. CrowdStrike's product account distinguishes selectable sensor-version releases from dynamically delivered Rapid Response Content. Those two descriptions can coexist technically while the legal scope of customer assent remains disputed.

Delta invokes a negotiated promise about unauthorized routines, not merely the generic public product license. That promise does not establish that every faulty update is an intentionally installed backdoor; the complaint must prove the relevant contractual and legal elements. It also describes what it says it would have permitted with disclosure and testing, which is relevant to informed delegation but remains a litigant's retrospective account.

This source is useful evidence of a real customer objection to provider action inside its machines. It is not proof that customers could operationally block the content channel, nor that a court has declared the original deployment unlawful. CrowdStrike's SEC filing for the July 2026 quarter reports a partial dismissal ruling on May 16, 2025 and continuing discovery (Note 8, p. 28), corroborating that complaint allegations should not be treated as a final merits judgment.

## Key numbers
- Filing October 25, 2024; challenged update July 19, 2024.
- Claimed >$500m losses and roughly 7,000 cancellations over five days are plaintiff/corporate claims here, not independent damage estimates (¶¶2, 48); impact is already covered in [[Delta Air Lines Form 8-K - CrowdStrike outage August 2024]].

## Methods and limits
Original pleading plus limited later status cross-check at [CrowdStrike July 2026 Form 10-Q](https://www.sec.gov/Archives/edgar/data/1535527/000153552726000031/crwd-20260731.htm), Note 8. Read that filing's Delta paragraph, not its entire financial statement. No final ruling on consent or complete negotiated technical schedule obtained.
