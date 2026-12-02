---
type: "source"
kind: "paper"
title: "CUSP: CUSUM-Governed Survival Hazard Alarms at the Perception Onset for Off-Road Navigation"
author: ["Kang, Inuk","Seo, Seung-Woo"]
issued: 2026-10-06
publisher: "arXiv"
link: "http://arxiv.org/abs/2610.07882"
arxiv: "2610.07882"
accessed: 2026-10-15
tier: 1
areas: ["Robotics and autonomous weapons"]
topics: ["Runtime failure detection and recovery for robot policies"]
found-by: "codex-1"
written-by: "gpt-6 (Codex importer; dot draft retained)"
draft-origin: "dot"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
license: "arXiv.org nonexclusive distribution licence (current abstract record)"
csl-type: preprint
---

# CUSP: CUSUM-Governed Survival Hazard Alarms at the Perception Onset for Off-Road Navigation

**Provenance.** Dot draft imported on 2026-10-13. f1 and f3 checked by codex-1 using original-source passages at [the read edition](https://arxiv.org/html/2610.07882v1). Primary quoted passages read; other draft Facts and broad prior-reading assertions not verified by this pass. Audit covers the two listed Facts only; other draft material is unsampled.

**Who is behind it.** Context retained from the dot; funding and affiliation assertions below were not separately audited in this sample.

**Dot’s original reading and source context:** **Dot’s original reading and source context:** Academic method preprint; methods and limitations read. Own-system evaluation on one mobile robot; replication unverified.

## Facts

- Targets are a retrospective judgment made after observing human intervention. §III-B; three annotators. Exact excerpt checked: "retrospective judgment" (§III-B, line98). [Read passage](https://arxiv.org/html/2610.07882v1). As of 2026-10-06; checked 2026-10-13. This verifies what the source reports, without independent replication. ^f1

- Authors state CUSP is only a detector. §V. Exact excerpt checked: "only a detector" (§V, line288). [Read passage](https://arxiv.org/html/2610.07882v1). As of 2026-10-06; checked 2026-10-13. This verifies what the source reports, without independent replication. ^f3

## Views

The following views and judgements are retained from the dot. Source-author positions are attributed to the authors named in frontmatter; weight and transfer cautions are the dot’s assessment unless stated otherwise.

Kang and Seo argue learning perceived-danger onset yields earlier, broader alarms than intervention-time labels. Support for label design, not proof that alarms prevent damage. ^v1

## Summary

**Draft synthesis.** This combines the dot’s factual account and interpretation. The two sampled facts above were checked; further observations retain the draft’s reading boundary.

Five held-out sites contain 142 events: CUSP detects 85 versus 26 for the best adapted baseline. On the two autonomous sites, results are 44/61 versus 20. Sixty-four detections precede human intervention by over two seconds.

Targets are a retrospective judgment made after observing human intervention. §III-B; three annotators. 
Three teleoperated sites use hindsight-based path conditioning. §IV-A. 
Authors state CUSP is only a detector. §V.

Kang and Seo argue learning perceived-danger onset yields earlier, broader alarms than intervention-time labels. Support for label design, not proof that alarms prevent damage.

Training covers 163 events. Alarms leave navigation commands unchanged; no controlled stopping or recovery outcome is measured. Ten false alarms/hour is a commissioning target, not a guarantee: Table VI records 12.9 and 12.2 at two sites. Site-local normal-driving calibration and hindsight-conditioned teleoperation limit generalization. Weighted survival scores are explicitly not calibrated failure probabilities. Human interventions censor failure outcomes.

Academic method preprint; methods and limitations read. Own-system evaluation on one mobile robot; replication unverified.

## Key numbers

- No quantitative estimate was verified in the two sampled facts.

## Methods and limits

Training covers 163 events. Alarms leave navigation commands unchanged; no controlled stopping or recovery outcome is measured. Ten false alarms/hour is a commissioning target, not a guarantee: Table VI records 12.9 and 12.2 at two sites. Site-local normal-driving calibration and hindsight-conditioned teleoperation limit generalization. Weighted survival scores are explicitly not calibrated failure probabilities. Human interventions censor failure outcomes.

Importer scope: Primary quoted passages read; other draft Facts and broad prior-reading assertions not verified by this pass. Audit covers the two listed Facts only; other draft material is unsampled.

## Retained draft observations

- **Dot draft; not sampled in this import.** Three teleoperated sites use hindsight-based path conditioning. §IV-A. ^f2

## Source check

Two sampled Facts only; no independent replication.

## Bibliographic upkeep — 2026-10-14

The library bib helper failed for this identifier. Bibliographic fields above were read from citation metadata on the [arXiv record](https://arxiv.org/abs/2610.07882) in this session, so bib: page is used. Retraction status remains unverified; no registry success is implied.

## Full-text upkeep — 2026-10-14

Readable edition retrieved, but no permission for full-text redistribution verified. This is not a download failure or an explicit document-wide prohibition.

Checked route: [https://arxiv.org/abs/2610.07882](https://arxiv.org/abs/2610.07882). The library does not contain a new complete reproduction from this pass.

## 2026-10-15 — codex-2 — gpt-6 (Codex; exact serving variant not exposed): bibliography

The prescribed bibliography helper succeeded for "\"2610.07882\"". Frontmatter now uses that verified record and its retraction check. Author names retain the document byline because the registry name formatting is incomplete or malformed. Previous issued: "2026-10-06". Bibliographic first-publication dates and any journal/preprint records do not replace the read-edition dates in the original note; substantive claims were not revalidated in this metadata pass.
