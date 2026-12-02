---
type: source
kind: report
title: "Clearview AI Inc: Enforcement Notice"
author: ["Information Commissioner’s Office"]
issued: 2022-05-18
publisher: "Information Commissioner’s Office"
link: "https://ico.org.uk/media2/migrated/4020437/clearview-ai-inc-en-20220518.pdf"
accessed: 2026-10-16
tier: 2
areas: ["AI security and control"]
topics: ["Auditing model-weight custody and retirement"]
found-by: "codex-2"
written-by: "gpt-6"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# Clearview AI: UK deletion notice and appeal suspension

**Provenance.** Original enforcement notice, obtained at the ICO's migrated PDF address. Delegated reader read relevant reasoning and Annex 1; parent checked Annex 1 and appeal language. The accompanying monetary penalty is a separate instrument.

**Who is behind it.** UK information regulator. An appealed notice whose own text postpones compliance; its issuance is not evidence of an executed erasure operation.

## Facts

- Annex 1(1) orders Clearview to "delete any personal data of data subjects resident in the UK" held in its database, expressly including images and associated URLs/metadata (p.34). Deadline: six months after expiry of the appeal period. As of May 18, 2022; original duty, not express general-model destruction. ^f1
- Annex 1(2) orders processing cessation within three months after appeal-period expiry, and (3) bars service through the database to UK customers (pp.34–35). §84 says an appealed notice need not be complied with "pending determination or withdrawal of that appeal" (pp.32–33). Original duty and suspension, as of issuance. ^f2
- §83 describes possible further monetary penalty for failure to comply, including "4%" worldwide annual turnover or £17.5 million, whichever higher (p.32). As of issuance; a stated enforcement power, not an imposed further penalty. ^f3

## Views

- ICO argues Clearview's claimed Illinois exclusion techniques suggest comparable regional compliance is possible (§76). The notice repeats company claims through another source; this is not ICO testing or proof that search suppression equals physical erasure. ^v1

## Summary

The UK notice distinguishes database deletion, cessation of processing and service prohibition. The objects are UK residents' personal data and the specified service activity. The instrument does not expressly call for destroying Clearview's underlying face-recognition weights, inventorying every customer-held report, auditing contractors' copies or testing recoverability from backups.

The appeal mechanism is central to the timeline. Its deadlines run from appeal-period expiry, and a brought appeal suspends compliance pending determination or withdrawal. Later litigation therefore cannot be counted as straightforward defiance of an already running deletion deadline. The October 2025 Upper Tribunal decision restored the ICO's jurisdictional position and remitted substantive issues; the ICO's December update records further appeal permission. See [[ICO Clearview appeal update 2025]].

The notice's potential further penalty is separate from the initial 2022 fine. No actual later UK deletion-noncompliance penalty, public erasure attestation or independent forensic result was located. Neither the jurisdictional ruling nor a company's technical-feasibility assertion establishes completed data deletion.

## Key numbers

- Six months: deletion; three months: processing cessation, both tied to appeal-period expiry (Annex 1).
- £17.5 million or 4% turnover: potential further penalty ceiling described in §83.

## Methods and limits

Original 35-page notice inspected in selected sections. Current UK-law amendments are not analyzed; this describes the instrument's own terms and inspected later procedural record.
