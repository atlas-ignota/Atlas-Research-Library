---
type: source
kind: paper
title: "Seeing is Living? Rethinking the Security of Facial Liveness Verification in the Deepfake Era"
author: ["Li, Changjiang", "Wang, Li", "Ji, Shouling", "Zhang, Xuhong", "Xi, Zhaohan", "Guo, Shanqing", "Wang, Ting"]
issued: 2022-02-22
publisher: "arXiv"
link: "http://arxiv.org/abs/2202.10673"
arxiv: "2202.10673"
accessed: 2026-10-18
license: "arXiv non-exclusive distribution license; no general redistribution grant established for the proceedings edition"
tier: 1
areas: ["Epistemics and persuasion"]
topics: ["Remote identity proofing and biometric injection resistance"]
found-by: "codex-2"
written-by: "gpt-6"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# Seeing is Living? Rethinking the Security of Facial Liveness Verification in the Deepfake Era

## Provenance

Academic security evaluation found through searches for commercial injection testing. Read the final [USENIX Security 2022 paper, pp. 2673–2690](https://www.usenix.org/system/files/sec22-li-changjiang.pdf), including methods, results, downstream app tests and limitations; checked Tables 7–9 and 11 visually. Bibliography above follows the successful arXiv lookup and dates the preprint, not the August 2022 proceedings. Other version: [USENIX publication and bibliographic record](https://www.usenix.org/conference/usenixsecurity22/presentation/li-changjiang). One work, not separate studies.

## Who is behind it

Researchers at Pennsylvania State, Zhejiang and Shandong universities. Funding acknowledgements list Chinese national/provincial research grants and US NSF grants (p. 2686). No tested-vendor employment appears in the byline. They design and assess their own attack framework, so the evaluation favors finding vulnerabilities rather than estimating representative field fraud. Vendors and downstream applications receive cryptonyms; do not infer real identities from their descriptions. The work predates current product versions and CEN/TS 18099.

## Facts

- The core sample is six commercial cloud vendors, not an industry census: "six most representative" (§4.1, p. 2677). They use public documentation and black-box API access; commercial names are replaced by BD, TC, HW, CW, ST and iFT. As of the 2022 study; original experiment. ^f1

- The reported overall endpoint combines liveness, deepfake detection and face matching: "simultaneously" (§3.3, p. 2677). Direct API submission is an upstream media test; it does not by itself demonstrate defeat of every deployed application's capture-integrity controls. As of 2022; original metric definition. ^f2

- The separate demo-app experiment does exercise injection: "hijack the camera video stream" (§6, p. 2683). It uses five sampled identities per demo and calls an app attack successful if more than three of five trials succeed. Table 8 marks NT, BD and TC successful and FPP failed; these are binary experiment outcomes, not precise population attack rates. Table rows and symbols visually checked. As of 2022; original experiment. ^f3

- Downstream trials also inject synthesized streams in real time: "all the evaluated APPs" are reported successfully attacked (§7, p. 2684). Four app cryptonyms are listed in Table 9, with five recruited volunteers per app. Accounts were registered by consenting volunteers; overlapping volunteers across apps were allowed. Table 9's four success symbols visually checked. As of 2022; original experiment, with no per-app attempt denominator or versions reported here. ^f4

- In an API adaptation experiment, BD's overall evasion rose from 22% with baseline FOMM to 92% with both stages (§5.5 and Table 7, p. 2683; cell quote "92%"). The table gives TC 5% to 20% for the corresponding comparison. All four cells visually checked. The abstract's maximum 70% improvement is a 70-percentage-point change in this BD contrast, not a 70% field-fraud increase. As of 2022; original experiment. ^f5

- The presentation-only comparator is much lower: Table 11's overall-evasion column gives BD 2.5% for image and 4.9% for silence, and TC zero for both (Appendix C, p. 2690; cell quote "4.9%"). Rows and columns visually checked. This small comparator covers two vendors and two FLV types; it is not a matched evaluation of every injection configuration. As of 2022; original experiment. ^f6

## Views

- Li and colleagues argue that adding random spoken digits or action sequences often gives limited security when implementations do not check the right cross-modal or temporal consistency (§§4.4–4.5, 8.4). They recommend anti-deepfake detection, matching lip motion to speech, and more difficult-to-synthesize challenges. These are recommendations based on their tested implementations, without a quantified confidence level or validation of a universally effective defense. ^v1

- Their explanation for why different generators evade different vendors is explicitly speculative: it may reflect vendor-specific defenses (§8.3). They conclude that vulnerability in cloud APIs can propagate to clients, while the stream-hijack demonstrations show propagation only for the sampled apps. ^v2

## Summary

This is an important primary source for separating media-classifier weakness from actual capture-pipeline compromise. LiveBugger tests six large Chinese commercial cloud vendors using image, silent-video, spoken-code and action-based liveness APIs, then broadens to global APIs and downloadable demos. Six synthesis methods operate from a single target face image, with target/reference images from CelebA-Spoof and driving videos from SiW-M. Vendor-recommended thresholds are used. The authors distinguish liveness acceptance, anti-deepfake acceptance, face matching and their joint overall-evasion endpoint.

The API experiments find substantial vulnerability and show that generators, source images, driving clips and generator training affect outcomes. The adapted BD experiment moves joint evasion from 22% to 92%; TC moves from 5% to 20%. These values concern selected synthesized inputs submitted to APIs. They do not measure an identity-proofing product's whole enrollment process or incidence in live traffic.

The more directly relevant sections are 6 and 7. The researchers replace camera streams in local demo apps and inject synthesized streams into four downstream apps using consenting volunteers' accounts. Three of four demo apps meet the study's binary success rule; all four downstream apps are reported vulnerable. The presentation comparator's much lower acceptance illustrates why screen replay results cannot substitute for injected-media tests.

The publication provides unusually clear failure evidence outside vendor-issued pass letters, but vendors are anonymized, versions are absent, some API features could not be exercised, and application trials are small. These historical findings cannot classify current releases as vulnerable or compare them with later CEN-aligned evaluations.

## Key numbers

- Six core cloud vendors; four liveness families; six synthesis methods (§4.1; Facts f1–f2).
- Three of four demos meet a greater-than-three-of-five success rule; four downstream apps reported successfully attacked (§§6–7; Facts f3–f4).
- Adapted API evasion: BD 22% → 92%; TC 5% → 20% (Table 7; Fact f5).
- Presentation-only overall evasion: BD 2.5%/4.9%, TC 0/0 (Table 11; Fact f6).

## Methods and limits

- No market-wide random sample, field fraud rate, current-version retest or genuine-user field study.
- Overall evasion is distinct from liveness acceptance alone. API tests, demo-stream replacement and downstream trials have different denominators and access assumptions.
- One-shot synthesis assumes one victim face image; the authors also use an additional same-identity image as the reference for matching. Their API evaluation is therefore not an end-to-end stolen-document enrollment test.
- An API encoding problem prevented BD's action-based API evaluation (§4.5). FPP's coherence checking resisted the demo attack; do not summarize the paper as every system failing.

## 2026-10-18 — codex-2 fulltext — gpt-6

Downloaded and identified the USENIX proceedings PDF and read the arXiv record, the [2022 proceedings copyright sheet](https://www.usenix.org/sites/default/files/sec22_title_copyright_organizers.pdf) (physical page 2), and the [publisher's current sample consent](https://www.usenix.org/sites/default/files/consent_author_proceedings.pdf) (§1). The copyright sheet retains individual-paper rights with the authors/employers and grants noncommercial reproduction of the complete collective work; it does not clearly grant republication of an individual paper. The current sample grant to USENIX is "non-sublicensable and non-transferable"; it is a sample, not this paper's signed agreement. The arXiv record links to its non-exclusive distribution licence, not a Creative Commons licence. No public-republication route for the individual article was established, so full-text is unavailable for this published library. This is a reuse limitation, not a download failure, and makes no claim about permission that the authors might grant. ^c2ft-20261018-availability
