---
type: topic
title: "Confidential inspection of AI training data and code in litigation"
areas: ["AI infrastructure security"]
updated: 2026-10-20
written-by: "gpt-6 (Codex)"
organized-by: "codex-1"
status: unreviewed
standing: noncanonical
---

# Confidential inspection of AI training data and code in litigation

**Scope.** Protective orders, expert-access disputes, secure inspection and export limits in Authors Guild/Times/OpenAI, Kadrey/Meta, Concord/Anthropic and Getty/Stability litigation. [[Civil litigation and AI incident evidence]] covers broader preservation/discovery; [[Confidential access and security at external AI evaluators]] covers voluntary evaluator access. Code, training data, dataset-mixture weights and model parameter tensors remain separate.

**Read this first.** This topic organizes the linked library source notes and their recorded reading limits; primary publications were not independently rechecked in this organizer run.

## Overview

- **The court protocols permit bounded expert inspection rather than general public release.** Authors Guild code review is network-isolated; later Times/MDL training inspection uses a secured machine connected to an authorized data host with limited electronic excerpt production ([Authors Guild f1-f5](../sources/AI%20infrastructure%20security/2026-10-19/Authors%20Guild%20v%20OpenAI%20-%20May%202024%20protective%20order.md), [Times f1-f5](../sources/AI%20infrastructure%20security/2026-10-19/NYT%20v%20OpenAI%20-%20October%202024%20training%20data%20inspection%20order.md), [MDL f1-f8](../sources/AI%20infrastructure%20security/2026-10-19/OpenAI%20MDL%20-%20August%202025%20training%20data%20inspection%20protocol.md)).

- **Expert objections require a particularized risk/need decision.** Kadrey and the MDL impose disclosure/objection procedures; the Times court denied exclusion of Ricardo Baeza-Yates rather than granting a blanket developer veto ([Kadrey f1-f6](../sources/AI%20infrastructure%20security/2026-10-19/Kadrey%20v%20Meta%20-%20protective%20order%20and%202026%20amendment.md), [MDL f5-f6](../sources/AI%20infrastructure%20security/2026-10-19/OpenAI%20MDL%20-%20July%202025%20protective%20order.md), [Wang f1-f4](../sources/AI%20infrastructure%20security/2026-10-19/NYT%20v%20OpenAI%20-%20April%202025%20expert%20access%20ruling.md)).

- **Confidentiality designations have been narrowed and retained for different records.** Concord downgraded blanket AEO prompt/output treatment but retained protection for particular training materials ([Concord May f1-f4](../sources/AI%20infrastructure%20security/2026-10-19/Concord%20v%20Anthropic%20-%20May%202025%20confidentiality%20designations%20ruling.md), [Concord October f1-f2](../sources/AI%20infrastructure%20security/2026-10-19/Concord%20v%20Anthropic%20-%20October%202025%20training%20data%20confidentiality%20ruling.md)).

- **The read disputes do not establish an adjudicated inspection breach or weights exfiltration.** Concord says concern does not equal a violation; the Times VM integrity dispute preserves contrary party accounts ([Concord December f1-f3](../sources/AI%20infrastructure%20security/2026-10-19/Concord%20v%20Anthropic%20-%20December%202025%20limits%20on%20reuse%20of%20discovery.md), [Plaintiffs f1-f4](../sources/AI%20infrastructure%20security/2026-10-19/NYT%20v%20OpenAI%20-%20November%202024%20lost%20inspection%20work%20allegation.md), [OpenAI f1-f3](../sources/AI%20infrastructure%20security/2026-10-19/NYT%20v%20OpenAI%20-%20response%20on%20lost%20inspection%20metadata.md)).

## Facts

### Authors Guild and OpenAI MDL protocols

- The May 2024 Authors Guild order isolates code review from networks, allows outside counsel and up to three experts, caps consecutive code printouts at fifty pages and leaves training data to a separate protocol; competitive conflicts have an exception/dispute procedure ([Authors Guild 2024 f1-f5](../sources/AI%20infrastructure%20security/2026-10-19/Authors%20Guild%20v%20OpenAI%20-%20May%202024%20protective%20order.md)).
- The October 2024 Times training protocol connects a secured laptop only to an authorized data host, allows noticed continuous automated searches, bars copied training data in notes and permits limited Bates-stamped electronic excerpts. Reviewers need identification, undertakings and entry logs ([Times 2024 f1-f5](../sources/AI%20infrastructure%20security/2026-10-19/NYT%20v%20OpenAI%20-%20October%202024%20training%20data%20inspection%20order.md)).
- The July 2025 MDL order supersedes prior confidentiality/code stipulations with preserved exceptions, permits code-review machines to interconnect with necessary supplied devices while prohibiting links to any other network and sets a presumptive 900-page code total per producing party per Action plus fifty consecutive pages. Training protocols remain separate at entry ([MDL July 2025 f1-f7](../sources/AI%20infrastructure%20security/2026-10-19/OpenAI%20MDL%20-%20July%202025%20protective%20order.md)). Paragraph 38 separately requires return/destruction within sixty days after final disposition and a certification; these are ordered obligations, without evidence here of completed compliance. [MDL July c1imp-20261019-22-f1-f2](../sources/AI%20infrastructure%20security/2026-10-19/OpenAI%20MDL%20-%20July%202025%20protective%20order.md).
- The August 2025 common training protocol covers centralized plaintiffs, permits secured data-host connectivity and continuous automated searches, constrains notes/recording and allows limited electronic excerpts after a seven-business-day produce-or-object window. It is onsite inspection, without remote reviewer access ([MDL August 2025 f1-f8](../sources/AI%20infrastructure%20security/2026-10-19/OpenAI%20MDL%20-%20August%202025%20training%20data%20inspection%20protocol.md)).

### Expert access and proportional production

- Wang's April 2025 ruling denies OpenAI's effort to bar confidential-document disclosure to Baeza-Yates, finding no concrete injury sufficient to displace the signed protective order. It does not establish disclosure of all weights or code ([Wang 2025 f1-f4, v1](../sources/AI%20infrastructure%20security/2026-10-19/NYT%20v%20OpenAI%20-%20April%202025%20expert%20access%20ruling.md)).
- Hixson's January 2024 Kadrey ruling rejects blanket US-only handling of ordinary confidential documents and Meta's proposed five-paper-copy limit, favoring logs and locked storage without producer control of every expert copy ([Hixson 2024 f1-f3, v1-v2](../sources/AI%20infrastructure%20security/2026-10-19/Kadrey%20v%20Meta%20-%20January%202024%20dispute%20over%20protective%20controls.md)).
- The January 2025 Kadrey order requires relevant intellectual-property-category post-training datasets, conditionally addresses SFT data and excludes raw source inputs as disproportionate. It records earlier pretraining production rather than requiring every safety dataset ([Hixson 2025 f1-f4](../sources/AI%20infrastructure%20security/2026-10-19/Kadrey%20v%20Meta%20-%20January%202025%20post-training%20data%20production.md)).
- Kadrey's protective order, as amended July 2026, conditionally governs necessary code production on a secured computer, limits paper/digital copying and gives fourteen days for expert objections. The amendment concerns privilege nonwaiver rather than a new technical-access grant ([Kadrey f1-f6](../sources/AI%20infrastructure%20security/2026-10-19/Kadrey%20v%20Meta%20-%20protective%20order%20and%202026%20amendment.md)).

### Concord access, exports and confidentiality

- Concord's January 2025 protective order expressly distinguishes training data from code, with detailed inspection still under negotiation. Necessary experts must sign undertakings and clear a fourteen-day objection procedure balancing risk against need ([Concord January 2025 f1-f5](../sources/AI%20infrastructure%20security/2026-10-19/Concord%20v%20Anthropic%20-%20January%202025%20protective%20order.md)).
- Concord's July 2025 protocol covers training data, code and mixture compilations, excludes external Internet, restricts copied notes and permits reviewed electronic excerpts with a five-business-day response window. Its dataset-mixture weights language is not an express parameter-tensor production order ([Concord July 2025 f1-f8](../sources/AI%20infrastructure%20security/2026-10-19/Concord%20v%20Anthropic%20-%20July%202025%20inspection%20protocol.md)).
- Concord's May 2025 ruling addresses 9,418 produced prompt/output records, statistics and two datasets: blanket AEO prompt/output status is rejected while granular statistics and undisclosed dataset use can remain protected ([Concord May 2025 f1-f4](../sources/AI%20infrastructure%20security/2026-10-19/Concord%20v%20Anthropic%20-%20May%202025%20confidentiality%20designations%20ruling.md)).
- Concord's October 2025 ruling denies de-designation of LibGen/PiLiMi raw and extracted text, accepting concerns about revealing technical processing choices. Denial of public de-designation is not denial of all inspection ([Concord October 2025 f1-f2, v1](../sources/AI%20infrastructure%20security/2026-10-19/Concord%20v%20Anthropic%20-%20October%202025%20training%20data%20confidentiality%20ruling.md)).

### Disputes over reuse and inspection integrity

- Concord's December 2025 order records Anthropic's misuse allegation but says concern does not equal a protective-order violation. It clarifies separate-litigation use restrictions and denies additional relief ([Concord December 2025 f1-f3](../sources/AI%20infrastructure%20security/2026-10-19/Concord%20v%20Anthropic%20-%20December%202025%20limits%20on%20reuse%20of%20discovery.md)).
- The Times plaintiffs' November 20, 2024 letter reports two VMs and 150 additional person-hours of work, alleging November 14 loss of search programs/results and indispensable metadata. They expressly state no reason to believe the loss intentional ([Plaintiffs 2024 f1-f4](../sources/AI%20infrastructure%20security/2026-10-19/NYT%20v%20OpenAI%20-%20November%202024%20lost%20inspection%20work%20allegation.md)).
- OpenAI's November 22 response acknowledges lost folder/file-name metadata on a temporary-cache drive but denies evidence deletion and argues outputs could be regenerated; no independent recoverability audit is presented ([OpenAI 2024 f1-f3, v1](../sources/AI%20infrastructure%20security/2026-10-19/NYT%20v%20OpenAI%20-%20response%20on%20lost%20inspection%20metadata.md)).

### Getty confidentiality and missing instruments

- The UK Getty judgment dates an October 10, 2023 confidentiality order, describes brief private trial sessions and excessive designations, and publishes two narrow technical redactions. The underlying access schedules were not obtained ([Smith 2025 f1-f4](../sources/AI%20infrastructure%20security/2026-10-19/Getty%20v%20Stability%20AI%20-%20UK%20judgment%20on%20confidentiality%20regime.md)).
- The US Getty docket records a May 7, 2026 signature/May 8 filing and a June 23 order granting the protective-order filing. The instruments were not retrieved, so docket events do not establish inspection-room conditions or expert permissions ([Getty docket f1-f4](../sources/AI%20infrastructure%20security/2026-10-19/Getty%20v%20Stability%20AI%20-%20US%20protective%20order%20docket%20leads%202026.md)).

## Views

## Contradictions

The Times parties disagree about the significance and recoverability of lost inspection metadata. Neither their letters nor the read Concord ruling establishes a proved breach; keep allegations, admissions and judicial findings separate ([Plaintiffs](../sources/AI%20infrastructure%20security/2026-10-19/NYT%20v%20OpenAI%20-%20November%202024%20lost%20inspection%20work%20allegation.md), [OpenAI](../sources/AI%20infrastructure%20security/2026-10-19/NYT%20v%20OpenAI%20-%20response%20on%20lost%20inspection%20metadata.md), [Concord f2-f3](../sources/AI%20infrastructure%20security/2026-10-19/Concord%20v%20Anthropic%20-%20December%202025%20limits%20on%20reuse%20of%20discovery.md)).

## Key numbers

Numbers retain their source, period, unit and denominator in Facts.

## Open questions

No dedicated existing Q-note identified in this organizing pass.

## Gaps

No read record confirms delivery of nonpublic model parameter tensors or adjudicated exfiltration through these inspection protocols. Actual loaded-data inventories, access logs, approved exports and the unavailable Getty instruments remain missing.

## Sources

- [Concord Music Group, Inc. et al. v. Anthropic PBC — Modified Order Regarding Training Data and Source Code Inspection Protocol](../sources/AI%20infrastructure%20security/2026-10-19/Concord%20v%20Anthropic%20-%20July%202025%20inspection%20protocol.md) · tier 1 · judgment · 2025
- [Kadrey v. Meta Platforms, Inc. — Stipulated Protective Order for Litigation Involving Patents, Highly Sensitive Confidential Information and/or Trade Secrets; amended July 28, 2026](../sources/AI%20infrastructure%20security/2026-10-19/Kadrey%20v%20Meta%20-%20protective%20order%20and%202026%20amendment.md) · tier 1 · judgment · 2024
- [The New York Times Company v. Microsoft Corporation; Daily News, LP v. Microsoft Corporation — Stipulation and Order Re: Training Data Inspection Protocol](../sources/AI%20infrastructure%20security/2026-10-19/NYT%20v%20OpenAI%20-%20October%202024%20training%20data%20inspection%20order.md) · tier 1 · judgment · 2024
- [In re OpenAI, Inc., Copyright Infringement Litigation — Stipulation & Order Re: Training Data Inspection Protocol](../sources/AI%20infrastructure%20security/2026-10-19/OpenAI%20MDL%20-%20August%202025%20training%20data%20inspection%20protocol.md) · tier 1 · judgment · 2025
- [In re OpenAI, Inc., Copyright Infringement Litigation — Stipulated Protective Order](../sources/AI%20infrastructure%20security/2026-10-19/OpenAI%20MDL%20-%20July%202025%20protective%20order.md) · tier 1 · judgment · 2025

- [Authors Guild et al. v. OpenAI Inc. et al. — Stipulated Protective Order](../sources/AI%20infrastructure%20security/2026-10-19/Authors%20Guild%20v%20OpenAI%20-%20May%202024%20protective%20order.md) · tier 2 · judgment · 2024
- [Concord Music Group, Inc. et al. v. Anthropic PBC — Order Re Anthropic’s Motion for Clarification of Protective Order](../sources/AI%20infrastructure%20security/2026-10-19/Concord%20v%20Anthropic%20-%20December%202025%20limits%20on%20reuse%20of%20discovery.md) · tier 2 · judgment · 2025
- [Concord Music Group, Inc. et al. v. Anthropic PBC — Stipulated Protective Order as Modified](../sources/AI%20infrastructure%20security/2026-10-19/Concord%20v%20Anthropic%20-%20January%202025%20protective%20order.md) · tier 2 · judgment · 2025
- [Concord Music Group, Inc. et al. v. Anthropic PBC — Order on Discovery Disputes, May 23, 2025](../sources/AI%20infrastructure%20security/2026-10-19/Concord%20v%20Anthropic%20-%20May%202025%20confidentiality%20designations%20ruling.md) · tier 2 · judgment · 2025
- [Concord Music Group, Inc. et al. v. Anthropic PBC — Order Re Discovery Disputes (confidentiality of LibGen and PiLiMi extractions)](../sources/AI%20infrastructure%20security/2026-10-19/Concord%20v%20Anthropic%20-%20October%202025%20training%20data%20confidentiality%20ruling.md) · tier 3 · judgment · 2025
- [Getty Images (US) Inc and others v Stability AI Ltd [2025] EWHC 2863 (Ch) — confidentiality passages](../sources/AI%20infrastructure%20security/2026-10-19/Getty%20v%20Stability%20AI%20-%20UK%20judgment%20on%20confidentiality%20regime.md) · tier 3 · judgment · 2025
- [Getty Images (US), Inc. v. Stability AI, Ltd., 3:25-cv-06891 — docket entries for ESI and protective orders](../sources/AI%20infrastructure%20security/2026-10-19/Getty%20v%20Stability%20AI%20-%20US%20protective%20order%20docket%20leads%202026.md) · tier 3 · webpage
- [Kadrey v. Meta Platforms, Inc. — Discovery Order adopting plaintiffs’ proposed protective order](../sources/AI%20infrastructure%20security/2026-10-19/Kadrey%20v%20Meta%20-%20January%202024%20dispute%20over%20protective%20controls.md) · tier 2 · judgment · 2024
- [Kadrey v. Meta Platforms, Inc. — Public Version of Discovery Order at ECF No. 374](../sources/AI%20infrastructure%20security/2026-10-19/Kadrey%20v%20Meta%20-%20January%202025%20post-training%20data%20production.md) · tier 2 · judgment · 2025
- [The New York Times Company v. Microsoft Corporation — Opinion & Order denying OpenAI’s request to bar disclosure to Ricardo Baeza-Yates](../sources/AI%20infrastructure%20security/2026-10-19/NYT%20v%20OpenAI%20-%20April%202025%20expert%20access%20ruling.md) · tier 2 · judgment · 2025
- [The New York Times Company v. Microsoft Corporation — Plaintiffs’ Supplemental Status Update re Training Data Inspection](../sources/AI%20infrastructure%20security/2026-10-19/NYT%20v%20OpenAI%20-%20November%202024%20lost%20inspection%20work%20allegation.md) · tier 2 · court-filing · 2024
- [The New York Times Company v. Microsoft Corporation — OpenAI’s Response to News Plaintiffs’ Supplemental Letter (ECF 328)](../sources/AI%20infrastructure%20security/2026-10-19/NYT%20v%20OpenAI%20-%20response%20on%20lost%20inspection%20metadata.md) · tier 3 · court-filing · 2024