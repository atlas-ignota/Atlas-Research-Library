---
type: source
kind: report
title: "Letter of Confirmation: CEN/TS 18099-Aligned Injection Attack Detection Evaluation of WebCapture SDK by IDEMIA Public Security (v3.38)"
author: ["BixeLab"]
issued: 2026-09-11
publisher: "BixeLab"
link: "https://bixelab.com/wp-content/uploads/2026/10/LoC-26_BXL067-Injection.v2.0.pdf"
report-number: "26_BXL067_TR_01 v1.2 (underlying report); confirmation-letter file v2.0"
accessed: 2026-10-18
license: "Letter states it may be reproduced only in full; configuration and purpose limitations retained"
tier: 1
areas: ["Epistemics and persuasion"]
topics: ["Remote identity proofing and biometric injection resistance"]
found-by: "codex-2"
written-by: "gpt-6"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# IDEMIA WebCapture v3.38 — BixeLab injection evaluation

## Provenance

Read the complete one-page lab-authored letter, reached from [BixeLab's confirmation registry](https://bixelab.com/confirmation-letter/), and checked the original PDF visually. The registry's issue date and the letter's underlying-report date are 11 September 2026; the PDF sits in an October upload folder. The full report 26_BXL067_TR_01 v1.2 was not read. Complete transcription: IDEMIA WebCapture v3.38 - BixeLab injection evaluation letter - Full text.

## Who is behind it

BixeLab is a commercial biometric testing laboratory; the letter is issued to IDEMIA and signed by general manager Somya Singh and senior responsible officer Ted Dunstone. This is a lab-authored summary of a product evaluation disclosed with supplier endorsement, not an uncommissioned market comparison. The letter carefully separates the lab's ISO/IEC 17025/NVLAP accreditation from this IAD evaluation's non-accredited scope.

## Facts

- Testing ran "Between 29th July and 21st August 2026" (p. 1, opening description). The underlying report was issued on "11th of September 2026" (heading), matching the registry's issue-date row. These are test-window and report/letter dates, not a single event. As of 2026-09-11; original laboratory account. ^f1

- The methods include OBS virtual camera through macOS Safari, Android VCam Xposed and Android Studio emulation (Testing parameters, p. 1). Ten instrument species include static images, video, morphs, face swaps, DeepLiveCam deepfakes, LivePortrait reenactment and LargeAvatarModel avatars. These are injected-media methods/instruments, not objects held to the camera. As of the test window; original lab account. ^f2

- The letter reports 900 injection transactions: 300 macOS OBS, 300 Android emulation and 300 Android virtual-camera transactions; all were rejected (Testing parameters and Conclusion, p. 1). It also says "No IAIs were successfully injected." This supports resistance to the tested sensor-level paths; it does not separately measure the deepfake classifier conditional on successful delivery. As of the test window; original lab results. ^f3

- Bona fide testing comprises 300 runs and BPCER 0.67% (Testing parameters, p. 1). It is a reported transaction baseline, with no participant-level or retry breakdown in the letter. As of the test window; original lab result. ^f4

- The letter substitutes macOS for technically infeasible iOS injection and explicitly states that macOS results "do not reflect performance on iOS" (Conclusion, p. 1). The platform line prints Android 13/16 with Chrome v150 and macOS 15 with Safari v150; those browser strings are reproduced as printed, not independently confirmed configuration metadata. As of the test window; original lab scope. ^f5

- The letter says this was not an NVLAP-accredited outcome, certification, benchmark or government endorsement (opening and final notice, p. 1). It limits applicability to stated versions, configurations, datasets and conditions. As of 2026-09-11; original lab qualification. ^f6

## Views

- BixeLab concludes that no successful sensor-level bypass was observed within the executed scope. Its conclusion is bounded by the tested methods and instruments; the full report is referenced for detail. This is a scope-limited result, without statistical confidence bounds or a claim about field fraud prevalence. ^v1

## Summary

This adds a named WebCapture release to the library's set of publicly disclosed injection-test letters. BixeLab tested IDEMIA WebCapture SDK v3.38 during July–August 2026 and issued its underlying report in September. The methods covered three delivery settings: OBS on macOS, an Android virtual-camera module and Android emulation. The ten instrument species span ordinary replays, still images and multiple synthetic-media families. All 900 transactions were rejected; bona fide testing reported 300 runs and 0.67% BPCER.

The main interpretive limits are explicit. iOS virtual-camera injection could not be performed, so macOS Safari was used as a substitute, and the letter warns that those results do not describe iOS. It also states that no instrument was successfully injected, leaving open which defenses blocked the pipeline and how a downstream deepfake detector would perform if capture controls were bypassed. The public summary supplies no ablation or adaptive retest after a working injection method is established.

Finally, NVLAP accreditation of BixeLab does not accredit this result: the letter says IAD under CEN/TS 18099 is outside that accreditation and that this is a standards-aligned validation summary. The public registry has supplier-controlled disclosure selection. The summary is therefore useful version-specific primary lab evidence, not a market-wide rejection-rate estimate or a government certification. The original's two browser version strings are retained without correction because the underlying configuration records remain unseen.

## Key numbers

- 900 rejected transactions, three delivery settings with 300 each (Fact f3).
- 300 bona fide runs, reported BPCER 0.67% (Fact f4).
- Ten instrument species; no iOS injection test (Facts f2, f5).

## Methods and limits

- Controlled lab devices/toolchains; supplier-selected public summary; no full report, raw trials, independently checked browser metadata or field evaluation.
- Rejection of injection is different from detection of a successfully delivered deepfake. Participant and retry denominators remain unknown.
- Reproduction condition is preserved in the complete companion; no PDF contents omitted from that transcription except non-textual logo/QR/signature graphics, which are identified.
