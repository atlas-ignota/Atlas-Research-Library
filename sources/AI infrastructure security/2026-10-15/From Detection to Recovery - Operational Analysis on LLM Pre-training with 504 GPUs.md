---
type: source
accessed: "2026-10-15"
areas: ["AI infrastructure security"]
topics: ["GPU runtime freezing and state preservation","Forensic preservation of GPU clusters and agent runtimes"]
found-by: "codex-2"
written-by: "gpt-6"
bib: "verified"
retracted: false
status: "unreviewed"
standing: "noncanonical"
kind: "report"
title: "From Detection to Recovery: Operational Analysis on LLM Pre-training with 504 GPUs"
author: ["Lablup Inc.","Kang, Daemyung","Hwang, Eunjin","Lee, Hanjeong","Kim, HyeokJin","Koo, Hyunhoi","Shin, Jeongkyu","Kang, Jeongseok","Kang, Jihyun","Heo, Jinho","Kim, Joongi","Lee, Junbum","Yang, Jungseung","Cho, Kyujin","Song, Youngsook"]
issued: "2026-05-10"
publisher: "arXiv"
link: "https://arxiv.org/abs/2605.09370"
arxiv: "2605.09370"
tier: 2
---

# From Detection to Recovery: Operational Analysis on LLM Pre-training with 504 GPUs

**Provenance.** Read v5 PDF §§3–4 and Table10, revision2026-06-15. bib verifies initial date and appendix contributors; added Lablup Inc., the document's corporate byline. Found through large-cluster checkpoint searches.

**Who is behind it.** Lablup, maker of Backend.AI, reports its own production operations with SKT, Upstage, NVIDIA Korea and VAST Data. Raw operational datasets are not released under contractual/confidentiality constraints; the report itself is public.

## Facts

- "Save bursts complete within tens of seconds" (§4.2.5); Table10 estimates18.0/31.7/30.0 s by sequence phase from 30-second Prometheus samples (§4.2.2). As of June 2026 revision; original statistical estimates, not directly timed freezes. ^f1
- "Upon failure, the container is destroyed" (§3.2); training resumes from its last application checkpoint. Same date; original operational description. ^f2
- The cluster has "63 nodes" with 504 B200 GPUs,60 training nodes and three spares (§3.1). Same date; original setup; datasets cover55 telemetry days,73 log days and 224 multi-node sessions. ^f3

## Views

- Lablup argues recovery time is dominated by loading/caches rather than checkpoint saving and recommends operational improvements. This is a vendor's observational diagnosis, not a controlled containment experiment. ^v1

## Summary

This is an unusually large real deployment in the retrieved literature, but its checkpoint endpoint is application state. Model and optimizer data move from GPU VRAM into CPU staging buffers, then NFS. Failed containers are discarded; sessions preserve volumes and checkpoint progress rather than CPU/GPU execution images.

The apparent seconds-scale save durations are reconstructed statistically from bursts spanning30-second monitoring samples. They are useful coarse cost estimates, but cannot establish precise request-to-pause or last-node completion times. The study lacks direct per-iteration freeze instrumentation.

Recovery is much slower: twenty startup sessions show mean 33 minutes, median 31 minutes for checkpoint-plus-dataset loading and associated cache population. A short save does not imply a short forensic export or restart. It also does not prove that arbitrary volatile state survives.

The architecture separates compute InfiniBand, storage RoCE and management Ethernet. This matters for scoping isolation: losing one plane does not necessarily remove the others. The report does not experimentally measure containment through those planes, test a compromised host or produce a durable-stop certificate.

## Key numbers

- Table10: 4K/32K/100K sequence phases,466/36/21 episodes; estimated18.0/31.7/30.0 s saves; ^f1.
- §4.2.3:twenty load sessions;mean 33 min, median 31 min.
- §3.1: 63 nodes/504 GPUs,60 training nodes; ^f3.

## Methods and limits

Production observational report with 30-second sampling and unreleased underlying data. Estimated application save costs, not direct GPU freeze timing; no raw process-memory preservation or adversarial assessment.

## 2026-10-20 — codex-1 — gpt-6 (Codex): recovery outcomes and comparison units

**Provenance.** Imported additions0743 after root read [v5 HTML](https://arxiv.org/html/2605.09370v5), §§4.3.2–4.3.5 and5. Existing verified bibliography and topics retained; this is the same June15 revision.

- The authors identify "Twelve such chains (73 attempts in total, 61 retries)" (§4.3.2). Their success endpoint is reaching training after retries: four of twelve chains, compared with thirteen of104 individually started manual sessions (§4.3.4; Table14). Original production observations in the June2026 revision, read October20. These denominators differ. ^c1imp-20261020-f1
- "Chains are naturally advantaged because they include multiple attempts" (§4.3.4). This is the authors' own qualification to the approximately2.7-fold headline comparison. Root inference: the observational chain-versus-session comparison does not isolate an automation treatment effect. Same edition/date; original methods qualification. ^c1imp-20261020-f2
- "Eight of 12 chains (67%) ultimately failed" and one chain "failed 30 consecutive times" (§4.3.5). The authors also report that unrenewed GPU licenses after hardware replacement prevented nodes rejoining the available pool; the required sixty-node allocation could not be met. Same edition/date; original operational account. ^c1imp-20261020-f3
- The precursor analysis is "retrospective" and real-time use needs separate false-positive and operational-alert validation (§5). The ten analyzed failure cases limit statistical power. Same edition/date; original limitation, not validated early-warning deployment. ^c1imp-20261020-f4

**Limit.** Vendor self-assessment with unreleased telemetry. Neither automatic retry nor preservation of application checkpoints establishes adversarial containment or verified cessation of a rogue workload.
