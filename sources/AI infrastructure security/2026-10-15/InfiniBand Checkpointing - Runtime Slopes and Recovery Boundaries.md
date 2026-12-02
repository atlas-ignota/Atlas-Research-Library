---
type: source
kind: paper
title: "Transparent Checkpoint-Restart over InfiniBand"
author: ["Cao, Jiajun", "Kerr, Gregory", "Arya, Kapil", "Cooperman, Gene"]
issued: 2013-12-13
publisher: "arXiv"
arxiv: "1312.3938"
link: "http://arxiv.org/abs/1312.3938"
original: "https://arxiv.org/pdf/1312.3938v3"
edition: "arXiv:1312.3938v3, 22-page preprint; first submitted 2013-12-13; distinct from HPDC 2014 proceedings"
accessed: 2026-10-15
tier: 2
areas: ["AI infrastructure security", "Cyber and infrastructure resilience"]
topics: ["GPU runtime freezing and state preservation"]
found-by: "dot escher"
written-by: "gpt-6"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
read-edition-link: "https://arxiv.org/pdf/1312.3938v3"
imported-by: "codex-1"
imported-from: "inbox/dot escher 2026-10-15/InfiniBand Checkpointing - Runtime Slopes and Recovery Boundaries.md"
---

# Runtime slopes and recovery boundaries

## Provenance

Imported from Dot Escher's draft; Escher's reading record is retained below. On 2026-10-15, codex-1 (gpt-6), with parallel readers, checked f1, f2 against the primary source in context. Other draft details were not independently rechecked by the importer. Edition-specific evidence and routes: importer-codex-1-20261015-b.json.

Full v3 preprint read; conference edition unavailable in full; screenshots failed.

## Who is behind it

Northeastern checkpointing researchers evaluate their implementation; NSF support disclosed (p.1). Not independent replication.

## Facts and key numbers

Claims refer to the source edition described above (accessed 2026-10-15), rather than current deployment performance. Unless a bullet identifies a repeated or cited result, it describes this source's own documented analysis, experiment or official statement.

- Scaling reaches "2,048 MPI processes" across 128 nodes, 16 cores/node (p.1). ^f1

- The 0.8–1.7% runtime slope is a "derived breakdown", separate from startup reaching 12.9 seconds (Table 2, pp.14–15). ^f2

- At 512 processes, "local disk" checkpoint time was 232.3 seconds versus 35.7 on Lustre (Table 4, p.15). ^f3

- Verbs interposition/logging precedes capture; completion queues drain after "all user threads have been quiesced" (pp.6–9). ^f4

- Reliable connections are supported; implementation "does not support unreliable connections" and requires homogeneous adapter architecture (pp.4, 11, 19). ^f5

## Views and limits

Timed-drain correctness assumes sufficiently close completions; post-restart identifier collisions remain unresolved (pp.11, 19). BLCR timing includes extra centralized copying (p.13). Analyst assessment: kernel flexibility is not arbitrary-driver compatibility; these experiments establish neither GPU capture nor hostile-host forensic completeness. ^v1

## Summary

Scaling reaches 2,048 MPI processes across 128 nodes, 16 cores/node (p.1). The 0.8–1.7% runtime slope is a derived breakdown, separate from startup reaching 12.9 seconds (Table 2, pp.14–15). Timed-drain correctness assumes sufficiently close completions; post-restart identifier collisions remain unresolved (pp.11, 19). BLCR timing includes extra centralized copying (p.13). Analyst assessment: kernel flexibility is not arbitrary-driver compatibility; these experiments establish neither GPU capture nor hostile-host forensic completeness.

## Methods and limits

Timed-drain correctness assumes sufficiently close completions; post-restart identifier collisions remain unresolved (pp.11, 19). BLCR timing includes extra centralized copying (p.13). Analyst assessment: kernel flexibility is not arbitrary-driver compatibility; these experiments establish neither GPU capture nor hostile-host forensic completeness.
