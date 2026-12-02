---
type: "source"
kind: "judgment"
title: "Concord Music Group, Inc. et al. v. Anthropic PBC — Order on Discovery Disputes, May 23, 2025"
author: ["Van Keulen, Susan","United States District Court, Northern District of California"]
issued: "2025-05-23"
publisher: "United States District Court, Northern District of California"
link: "https://storage.courtlistener.com/recap/gov.uscourts.cand.431519/gov.uscourts.cand.431519.377.0.pdf"
report-number: "5:24-cv-03811-EKL, ECF 377; confidentiality dispute ECF 345"
accessed: "2026-10-19"
tier: 2
areas: ["AI infrastructure security"]
topics: ["Confidential inspection of AI training data and code in litigation"]
found-by: "codex-1"
written-by: "gpt-6"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Concord Music Group, Inc. et al. v. Anthropic PBC — Order on Discovery Disputes, May 23, 2025

**Provenance.** Eight-page order downloaded from RECAP. Read its confidentiality-designation section, pp.7–8; earlier sampling/work-product sections were skimmed for context only. Located through later legal commentary.

**Who is behind it.** Van Keulen distinguishes privacy, competitive confidentiality and public judicial-record access. Her findings concern the parties’ submitted record; no independent review of the underlying training datasets was performed for this note.

## Facts

- The challenged designations concern 9,418 already-produced prompt/output records, usage statistics and two training datasets: "Anthropic’s 9,418 Claude prompt-output records produced to-date" (p.7, §III). As of 2025-05-23. Original order. ^f1
- The court allows categorical Confidential rather than blanket AEO treatment of prompts/outputs: "a blanket HC-AEO designation is not" (p.7, §III). As of 2025-05-23. Original order. ^f2
- Granular query counts can remain AEO, while less granular/comprehensive statistics must be downgraded: "Anthropic shall down-designate its other statistics" (p.8). As of 2025-05-23. Original order. ^f3
- The court allows the two undisclosed training-dataset uses to remain AEO: "Anthropic may maintain this information as “HC-AEO” material" (p.8). As of 2025-05-23. Original order. ^f4

## Views

- Van Keulen finds the overdesignation concern warranted but treats actual nonpublic training-dataset use as competitively sensitive. Public claims about what competitors used, or an older article not mentioning Claude, do not establish Anthropic publicly disclosed its own use (pp.7–8). ^v1

## Summary

The confidentiality section resolves how far Anthropic could restrict access after producing material. It is useful because it does not treat all data from an AI developer as uniformly sensitive. The challenged population includes prompt/output records, usage counts and information about two training datasets. For ordinary prompts/outputs, privacy supports Confidential treatment at the outset rather than a blanket attorneys’ eyes only designation.

The order splits usage statistics by granularity. Detailed query counts submitted under seal can remain AEO; less granular and less comprehensive counts must be downgraded. It also preserves AEO treatment for the training-dataset information on the record before it, because Anthropic says it had not publicly disclosed using either dataset to train Claude and plaintiffs’ cited material does not refute that. This finding concerns Anthropic’s use, not whether the source collections can be found elsewhere.

A separate distinction concerns public access. The protective designation does not automatically justify sealing a court filing. When specific prompts/outputs enter the judicial record, Anthropic must evaluate the applicable sealing standard and propose tailored redactions or remove the designation if it cannot meet the standard. This section therefore records judicial narrowing of restrictions while preserving protection for specific technical/commercial details. It does not determine access to model parameter weights or specify the inspection-room configuration.

## Key numbers

- 9,418 prompt/output records and two training datasets in the confidentiality challenge (p.7).

## Methods and limits

Detailed reading is limited to §III, pp.7–8. The separate five-million-log sampling result is not the subject of this note. No underlying designated records were inspected.
