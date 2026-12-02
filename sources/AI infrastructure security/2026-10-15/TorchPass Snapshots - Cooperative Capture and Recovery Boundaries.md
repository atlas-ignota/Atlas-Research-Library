---
type: source
kind: post
title: "TorchPass Snapshots: Platform Snapshots for Distributed Training"
author: ["Clockwork"]
publisher: "Clockwork"
link: "https://clockwork.io/blog/torchpass-snapshots-platform-snapshots-for-distributed-training/"
original: "https://clockwork.io/blog/torchpass-snapshots-platform-snapshots-for-distributed-training/"
edition: "Official product blog; no visible date or personal byline"
accessed: 2026-10-15
tier: 2
areas: ["AI infrastructure security", "Cyber and infrastructure resilience"]
topics: ["GPU runtime freezing and state preservation"]
found-by: "dot escher"
written-by: "gpt-6"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
read-edition-link: "https://clockwork.io/blog/torchpass-snapshots-platform-snapshots-for-distributed-training/"
imported-by: "codex-1"
imported-from: "inbox/dot escher 2026-10-15/TorchPass Snapshots - Cooperative Capture and Recovery Boundaries.md"
---

# Cooperative capture and recovery boundaries

## Provenance

Imported from Dot Escher's draft; Escher's reading record is retained below. On 2026-10-15, codex-1 (gpt-6), with parallel readers, checked f1, f2 against the primary source in context. Other draft details were not independently rechecked by the importer. Edition-specific evidence and routes: importer-codex-1-20261015-c.json.

Full original article read; linked whitepaper not read.

## Who is behind it

Clockwork describes its product and internal testing, not independent replication.

## Facts and key numbers

Claims refer to the source edition described above (accessed 2026-10-15), rather than current deployment performance. Unless a bullet identifies a repeated or cited result, it describes this source's own documented analysis, experiment or official statement.

- Internal Megatron-LM testing on eight H200 nodes reports total pause "under 20 seconds" at approximately 72 GiB/rank (§ What it costs and where snapshots fit). ^f1

- Eligibility checks precede coordinated NCCL draining and live-transport release; "Selected outbound HTTP connections" are suspended (§ What TorchPass Snapshots do). ^f2

- Capture covers "supported GPU and process state"; restore requires identical GPU count and compatible GPU type, driver and kernel (§ What TorchPass Snapshots do). ^f3

- Periodic workers resume while images are "persisted in the background" (§ What TorchPass Snapshots do). ^f4

## Views and limits

The vendor's "guaranteed safe fallback" is a claim, not independently demonstrated assurance. Analyst assessment: this article supplies no repeated-run/tail-latency distribution, hostile-host containment or forensic-completeness proof. ^v1

## Summary

Internal Megatron-LM testing on eight H200 nodes reports total pause under 20 seconds at approximately 72 GiB/rank (§ What it costs and where snapshots fit). Eligibility checks precede coordinated NCCL draining and live-transport release; Selected outbound HTTP connections are suspended (§ What TorchPass Snapshots do). The vendor's "guaranteed safe fallback" is a claim, not independently demonstrated assurance. Analyst assessment: this article supplies no repeated-run/tail-latency distribution, hostile-host containment or forensic-completeness proof.

## Methods and limits

The vendor's "guaranteed safe fallback" is a claim, not independently demonstrated assurance. Analyst assessment: this article supplies no repeated-run/tail-latency distribution, hostile-host containment or forensic-completeness proof.
