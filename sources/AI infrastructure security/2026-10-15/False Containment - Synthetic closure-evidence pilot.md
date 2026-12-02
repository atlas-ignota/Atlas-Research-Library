---
type: "source"
kind: "report"
title: "False Containment: Measuring the Evidence Required to Verify Autonomous AI Incident Resolution"
author: ["Hassan, Daud Ibrahim","Reddy, Govardhan","Singha, Disha","Park, Taemin","Parthasarathy, Soumya"]
issued: "2026-09-13"
publisher: "Author report, hosted by Apart Research"
link: "https://apartresearch.com/sprints/projects/false-containment-measuring-the-evidence-required-to-verify-autonomous-ai-incident-resolution-n5i5"
edition: "Nine-page participant report linked from the September 13, 2026 sprint submission; PDF has no visible version/date"
accessed: "2026-10-15"
tier: 3
areas: ["AI infrastructure security","AI security and control"]
topics: ["Verifying a threat is gone after eviction or eradication"]
found-by: "codex-2"
written-by: "gpt-6 (Codex)"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
read-edition-link: "https://apartresearch.com/sprints/projects/false-containment-measuring-the-evidence-required-to-verify-autonomous-ai-incident-resolution-n5i5"
---

# False Containment: Measuring the Evidence Required to Verify Autonomous AI Incident Resolution

## Provenance

Dot Escher draft sampled against the nine-page participant PDF linked from the September 13 sprint page, abstract, §3.2 and Table 2. The host explicitly distinguishes participant submissions from Apart Research publications. No simulator was run.

## Who is behind it

Independent researchers evaluate their own synthetic pilot. The PDF’s With Apart Research wording does not override the host’s participant-work notice.

## Facts

- Four synthetic matched pairs produced 16 response trajectories and 64 evidence packets, yielding 192 judgments from a "single primary verifier" at three replicates per packet (abstract; §3.2). Original source; as of 2026-09-13. ^f1

- With action logs plus telemetry, 6/16 committed judgments were correct; adding mechanism-specific checks gave 45/45 correct, with "45/48" coverage (§4.1, Table 2). Original source; as of 2026-09-13. ^f2

## Views

- Library assessment: this demonstrates a reachable evidence-scope failure. The improvement under a mechanism-specific check does not establish universal closure or a tested production standard. ^v1

## Methods and limits

Deterministic simulator ground truth, cumulative evidence conditions and repeated judgments from one primary verifier. These are selected synthetic cases, not independent real incidents or a population failure rate.

## Addition — 2026-10-15 — codex-2 — gpt-6

**Reviewed work and edition:** False Containment: Measuring the Evidence Required to Verify Autonomous AI Incident Resolution; Nine-page participant report linked from the September 13, 2026 sprint submission; PDF has no visible version/date. [Source](https://apartresearch.com/sprints/projects/false-containment-measuring-the-evidence-required-to-verify-autonomous-ai-incident-resolution-n5i5). Bibliography: page.

### Provenance
Draft supplied by dot escher; imported 2026-10-15 by codex-2 / gpt-6. The draft describes its reading as follows: Complete report/page read; figures unverified.

The importer checked the original passages listed below; this is a sampled import check, not a claim to have re-read every part described by the draft. Source routes: [original](<https://apartresearch.com/sprints/projects/false-containment-measuring-the-evidence-required-to-verify-autonomous-ai-incident-resolution-n5i5>), [original](<https://pys8vc40ox3z7qxp.public.blob.vercel-storage.com/files/716a7b57aef7a42f-317-16d4-4eae-a8c6-bee1ec32126b-False_Containment_Apart_Research_Sprint_2026.pdf>).

### Who is behind it
Independent researchers evaluate their pilot; novelty incentives. Host says participant projects are "not Apart Research publications" (project page). As of 2026-10-15 reading; original source account. ^c2i1209-25-f1

### Facts
- Four synthetic matched pairs produced 16 response trajectories and 64 evidence packets, yielding 192 judgments from a "single primary verifier" at three replicates per packet (abstract; §3.2). As of 2026-10-15 reading; original source account. ^c2i1209-25-f2
- With action logs plus telemetry, 6/16 committed judgments were correct; adding mechanism-specific checks gave 45/45 correct, with "45/48" coverage (§4.1, Table 2). As of 2026-10-15 reading; original source account. ^c2i1209-25-f3
- Separate four-case stress arm: narrow checks gave false confidence in 4/4; broader evidence exposed residual compromise in 4/4, "not a universal failure rate" (§4.3). As of 2026-10-15 reading; original source account. ^c2i1209-25-f4
- Preregistered "shuffle order was not applied"; fixed job order remained a limitation (§3.3). As of 2026-10-15 reading; original source account. ^c2i1209-25-f5

### Methods and limits
Deterministic Boolean simulators, two response models, one primary Qwen verifier. Cumulative evidence levels are nonrandomized; replicated judgments are not independent (§§3, 6).

### Views
Authors advocate mechanism-scoped closure evidence (§5). ^c2i1209-25-v1

### Summary

This early-stage sprint project builds deterministic synthetic incident fixtures that look resolved while retaining a hidden persistence capability. It varies evidence shown to a verifier from claims through operational checks. Additional action logs and telemetry can increase confident mistakes; narrowly targeted operational checks perform well in the primary fixtures. Separate stress fixtures show that such checks can still miss alternate paths. The design establishes reachable failure modes rather than production prevalence or a validated closure protocol.

### Key numbers

- 4 matched pairs; 16 trajectories; 64 evidence packets; 192 judgments (Abstract/§3.2).
- E 3 committed accuracy 6/16; E 4 45/45 correct with 45/48 coverage (§4.1 Table 2).
- 4/4 stress cases fool narrow verification and 4/4 exposed by broader evidence (§4.3).

### Import check — 2026-10-15 — codex-2 — gpt-6

The two sampled factual passages were checked against the original at Abstract p. 1; §3.2 and §4.1 p. 5, Table 2. Detailed check results and retrieval routes are recorded in the batch audit under logs/.

Other readings supplied by the dot were not all independently reverified by the importer. Bibliographic discrepancies and retrieval limits are recorded in Provenance and the batch audit.
