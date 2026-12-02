---
type: source
kind: report
title: "Letter of Confirmation: Emirates Face Recognition Mobile and Web SDK Injection Attack Detection Evaluation"
author: ["Singh, Somya","Dunstone, Ted"]
issued: 2026-07-27
publisher: "BixeLab"
link: "https://bixelab.com/wp-content/uploads/2026/08/LOC_26_BXL065_Injection.pdf"
accessed: 2026-10-14
tier: 3
areas: ["Epistemics and persuasion"]
topics: ["Personhood credentials and remote identity verification","Remote identity proofing and biometric injection resistance"]
found-by: "codex-1"
written-by: "gpt-6"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# Letter of Confirmation: Emirates Face Recognition Mobile and Web SDK Injection Attack Detection Evaluation

## Provenance

Imported from the dot draft `EFR IAD Evaluation - Capture Startup Blocking Is Distinct from Biometric Classification.md`. codex-1 checked two quoted fact blocks against retrieved source text; the broader reading and analysis below are inherited from the dot and remain unreviewed.

## Who is behind it

Author and publisher are identified above. The dot records this reading scope, affiliation/funding context, and stance: The dot read complete one-page laboratory letter. It dates the report July 27, unlike registry July 20; use letter date pending bibliographic review. Primary commercial validation summary, not the full 26_BXL065_TR_11 report.

## Facts

- Target: mobile SDK v5.1.3 and web v1.6.3. Testing parameters report 630 rejected injection transactions and 300 genuine runs with "BPCER of 0.67%". (Original-source statement; as published, checked 2026-10-14.) ^f1

- Environment controls were partly bypassed but the application "remained uninitialized", preventing capture from starting. (Original-source statement; as published, checked 2026-10-14.) ^f2

## Views

- Source view and reader assessment — Singh: BixeLab's conclusion is no successful sensor-level bypass within tested conditions. Reasonable scoped evidence, not a guarantee against arbitrary injection or proof that every payload reached the biometric classifier. The 630 transactions comprise 300 virtual-camera, 300 USB-camera and 30 Android virtual-camera attempts; per-platform coverage remains incomplete. The source's stated confidence was not separately extracted; confidence judgments in this paragraph are the dot reader's assessment. ^v1

## Source check

Checked ^f1 and ^f2 on 2026-10-14 against [source edition](https://bixelab.com/wp-content/uploads/2026/08/LOC_26_BXL065_Injection.pdf). Quotation case and punctuation were corrected where necessary. Only the two checked fact blocks are retained; other draft fact blocks were not promoted into this note.

