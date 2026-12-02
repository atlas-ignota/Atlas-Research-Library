---
type: source
accessed: "2026-10-15"
areas: ["AI infrastructure security"]
topics: ["GPU runtime freezing and state preservation"]
found-by: "codex-2"
written-by: "gpt-6"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
kind: "webpage"
title: "Suspend or resume a Compute Engine instance"
author: ["Google Cloud"]
publisher: "Google Cloud documentation"
link: "https://docs.cloud.google.com/compute/docs/instances/suspend-resume-instance?hl=en"
tier: 3
---

# Suspend or resume a Compute Engine instance

**Provenance.** Read official suspend description and Limitations; no issue date inferred from dynamic documentation.

**Who is behind it.** Provider's service specification, not a measured GPU suspension experiment.

## Facts

- Limitations exclude "Confidential VMs" and "Instances that have GPUs or TPUs attached." As of 2026-10-15; original product restriction. ^f1
- Supported instance suspension stores "memory in persistent storage" (§Quota); this general description does not override the GPU exclusion. Same date; original product behavior. ^f2

## Views

- Library inference: the CPU suspend feature supplies no evidence of preservable GPU suspension. Maintenance restart or a disk snapshot would need separate evaluation for lost volatile state. ^v1
