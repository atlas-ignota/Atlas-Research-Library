---
type: source
kind: webpage
title: "RAS"
author: ["NVIDIA"]
publisher: "NCCL documentation"
link: "https://docs.nvidia.com/deeplearning/nccl/user-guide/docs/troubleshooting/ras.html"
accessed: 2026-10-12
tier: 3
areas: ["AI infrastructure security"]
topics: ["Forensic preservation of GPU clusters and agent runtimes"]
found-by: "codex-1"
written-by: "gpt-6"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# RAS

**Provenance.** Read official NCCL 2.32.3 Reliability, Availability and Serviceability documentation on October 12, 2026; GPU subagent identified it as a live cluster-evidence source.

**Who is behind it.** NVIDIA's diagnostics documentation; not a forensic acquisition experiment.

## Facts

- NCCL RAS offers "a global view of the state of the running application" (introduction). October 2026; original specification, covering communicator/rank health rather than memory contents. ^f1

## Views

- NVIDIA presents RAS queries as a way to diagnose hangs, unresponsive processes and rank inconsistencies; confidence is unstated. ^v1
