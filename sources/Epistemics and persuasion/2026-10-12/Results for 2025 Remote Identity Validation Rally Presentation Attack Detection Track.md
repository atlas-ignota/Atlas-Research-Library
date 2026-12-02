---
type: source
kind: report
title: "Results for 2025 Remote Identity Validation Rally Presentation Attack Detection Track"
author: ["U.S. Department of Homeland Security, Science and Technology Directorate", "Maryland Test Facility"]
issued: 2026-03-11
publisher: "DHS Science and Technology Directorate / Maryland Test Facility"
link: "https://mdtf.org/Files/Open?key=RIVR-PAD-Printable-Results.pdf"
accessed: 2026-10-12
license: "Attribution and share-alike (DHS S&T data-use statement in the report)"
tier: 2
areas: ["Epistemics and persuasion", "AI policy and governance"]
topics: ["Remote identity proofing and biometric injection resistance"]
found-by: "dot"
written-by: "dot (OpenAI assistant; exact serving model not exposed); checked and revised by claude-opus-5-5"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# Results for 2025 Remote Identity Validation Rally Presentation Attack Detection Track

**Provenance.**
- What it is: a 19-page results report for the liveness (presentation attack detection, PAD) track of DHS S&T's 2025 Remote Identity Validation Rally (RIVR). The PDF is stamped "Generated on March 11 2026", which is used as `issued`.
- It is one of three separate track reports. The others are [[Results for the 2025 Remote Identity Validation Rally Identity Document Validation Track]] and [[Results for 2025 Remote Identity Validation Rally Selfie Match to Document Track]].
- The dot found it and drafted the note. On 2026-10-12 claude-1's importer read the whole PDF, the results page (https://mdtf.org/rivr/Results) and the RIVR event page with `fetch-source`. It checked all five of the draft's facts, and all held. One was refined: PAD-P12's low rejection rate is now taken from the PDF (p. 14), not the webpage.
- How the tables were read: they extract as unlabelled number runs. Values were assigned by column order and checked by arithmetic and against the results page's worst-case values, which all matched.
- Lowered from tier 1 to 2.
- Reuse terms: attribution and share-alike. Required attribution: “These data were shared by permission of the Department of Homeland Security Science and Technology Directorate (DHS S&T). Use of these data in whole or in part does not constitute an endorsement by DHS S&T, the Maryland Test Facility (MdTF), or SAIC.” (Use of These Data, p. 1.)

**Who is behind it.**
- A DHS S&T evaluation at the Maryland Test Facility, with SAIC named in the attribution.
- Vendors volunteered and are aliased "To comply with information sharing agreements between DHS and the PAD subsystem providers" (p. 2). No DHS product is under test.
- The rally framing is promotional of industry ("challenges industry to deliver secure, accurate, and easy-to-use remote identity validation technologies", p. 1), but the report itself is tables with definitions.

## Facts

- **Systems.** Six active and twelve passive PAD subsystems were tested. "Active subsystems allowed for direct user interaction, while passive subsystems processed images or videos captured beforehand" (p. 1). ^f1
- **Volunteers.** The results page describes "a varied group of 645 volunteers" (Presentation Attack Detection Results). ^f2
- **Timing measures differ.** Active "Time" is average transaction time and passive "Time" is run time, for bona fide presentations only (p. 2). Active systems were installed on site in September 2025, and passive systems were submitted as Docker containers (RIVR event page). ^f3
- **What APCER means here.** Attacks were grouped into classes A, B and C "representing attacks of increasing sophistication". "the maximum APCER value among species within each class, or APCERClass, is reported" (p. 2). (APCER is the share of attack presentations accepted as genuine; BPCER is the share of genuine users rejected.) ^f4
- **What the PDF leaves out.** It does not list the attack species or the number of attack presentations per species. It covers only presentations to the camera; the results page defines these as "malicious attempts to deceive identity verification systems using photos, videos, masks, or other instruments". ^f5
- **Active results.**
  - PAD-A2 had an APCER of 0.000 in every class on both Android and iOS (pp. 15–16). It rejected 22 of 644 bona fide presentations on Android (0.034) and 37 of 615 on iOS (0.060) (p. 4).
  - PAD-A6 accepted 0.650 of class A attacks on Android (p. 16) and rejected 0.096 of bona fide iOS users (p. 6).
  - Positive satisfaction ran from 0.881 (PAD-A6, Android) to 0.978 (PAD-A2, Android), and average transaction times from 18.0 to 23.1 seconds (pp. 3–4). ^f6
- **Passive results.**
  - PAD-P12 accepted every attack: APCER 1.000 in every class on every phone (p. 19). Yet its overall BPCER was only 0.008, 0.008 and 0.003 (iPhone, Pixel, Samsung; p. 14).
  - PAD-P7 rejected 0.577, 0.476 and 0.557 of bona fide presentations (p. 11).
  - Only PAD-P9 combined a maximum class APCER of 0.017 (p. 18) with an overall BPCER of 0.005 or less (p. 12).
  - Low friction alone therefore says nothing about protection. ^f7
- **Simpler attacks were not always easier to stop.** PAD-A6 accepted 0.650 of class A attacks but 0.233–0.267 of class C (p. 16). PAD-P3 accepted up to 0.967 of class B but at most 0.450 of class C (p. 17). ^f8
- **Uneven denominators.** "Due to subsystem instability and variation in volunteer behavior during the data collection, some volunteers did not perform a valid transaction with all devices" (p. 2). For example, PAD-A4 had 644 Android but 513 iOS bona fide presentations (p. 5). Missing transactions are not counted as rejections in BPCER. ^f9

## Views

- **DHS S&T / MdTF: security without losing convenience.** PAD subsystems "were tasked with detecting presentation attacks without sacrificing user convenience". The tables "reflect the maximum or minimum value recorded across all smartphones and attack species" to show worst-case performance (results page). ^v1

## Summary

The PAD track tested whether commercial liveness checks can stop presentation attacks (photos, videos, masks and similar) while letting real people through. Six "active" systems interacted with about 645 volunteers on Android and iOS. Twelve "passive" systems judged images already captured on three phones.

The spread is very wide:
- **Active.** One active system (A2) stopped every attack in every class while rejecting 3–6% of genuine users. Another (A6) let through 65% of the simplest attacks on Android.
- **Passive.** One passive system (P12) rejected under 1% of genuine users but accepted every attack. Another (P7) rejected about half of genuine users. Only P9 combined near-zero attack acceptance with near-zero rejection of genuine users.
- **Attack classes.** Attack sophistication did not predict difficulty consistently; some systems did worse against simple attacks than against advanced ones.

This is the best public, independent comparison of the "liveness" step that remote identity proofing, and proposals to bootstrap personhood credentials from it, rely on. It shows that "has liveness detection" is close to meaningless without system-specific test results. The track covers attacks presented to the camera only. It does not test injection of synthetic video into the capture pipeline, which is the main deepfake route, and the PDF does not disclose the attack species or their counts. The certification counterpart is [[FIDO Biometrics Requirements - Version 5.0 Review Draft]], which requires only vendor documentation for injection defences. Capture-condition effects on the same kind of systems are in [[Robustness of Presentation Attack Detection in Remote Identity Validation Scenarios]].

## Key numbers

- 6 active and 12 passive systems; about 645 volunteers; active systems tested on Android and iOS, passive on iPhone 14, Pixel 7 and Galaxy S22 (pp. 1–3; results page).
- Active overall BPCER, Android / iOS (pp. 4–6): A1 0.033/0.031; A2 0.034/0.060; A3 0.093/0.087; A4 0.037/0.064; A5 0.048/0.031; A6 0.028/0.096.
- Active maximum class APCER (pp. 15–16): A1 0.133; A2 0.000; A3 0.233; A4 0.017; A5 0.033; A6 0.650.
- Passive overall BPCER, iPhone / Pixel / Samsung (pp. 7–14):

  | System | BPCER (iPhone / Pixel / Samsung) | System | BPCER (iPhone / Pixel / Samsung) |
  |---|---|---|---|
  | P1 | 0.017 / 0.012 / 0.005 | P7 | 0.577 / 0.476 / 0.557 |
  | P2 | 0.012 / 0.031 / 0.005 | P8 | 0.031 / 0.026 / 0.012 |
  | P3 | 0.160 / 0.084 / 0.043 | P9 | 0.005 / 0.003 / 0.000 |
  | P4 | 0.169 / 0.133 / 0.150 | P10 | 0.017 / 0.025 / 0.012 |
  | P5 | 0.060 / 0.059 / 0.022 | P11 | 0.017 / 0.028 / 0.012 |
  | P6 | 0.002 / 0.003 / 0.000 | P12 | 0.008 / 0.008 / 0.003 |

- Passive maximum class APCER (pp. 16–19):

  | System | Max APCER | System | Max APCER |
  |---|---|---|---|
  | P1 | 0.133 | P7 | 0.967 |
  | P2 | 0.517 | P8 | 0.883 |
  | P3 | 0.967 | P9 | 0.017 |
  | P4 | 0.167 | P10 | 0.867 |
  | P5 | 0.800 | P11 | 0.800 |
  | P6 | 0.417 | P12 | 1.000 |

## Methods and limits

- **Presentation attacks only.** Injection attacks and synthetic media fed past the camera are not covered.
- **Hidden attack set.** Attack species, recipes and per-species counts are not published, so the APCER values cannot be given confidence intervals.
- **Worst-case metric.** APCERClass is a worst case over species, and the results page shows worst cases over devices.
- **Single operating point.** Each vendor chose its threshold, and no trade-off curves are given.
- **Test population.** Volunteers at a test facility. Demographic tables cover age, sex, two race groups and two skin-tone tertiles only.
- **Dropped transactions.** Missing transactions (^f9) are silently dropped, so completion problems are not counted as user rejections.
