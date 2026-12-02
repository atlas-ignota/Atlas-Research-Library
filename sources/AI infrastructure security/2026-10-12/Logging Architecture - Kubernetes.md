---
type: source
kind: webpage
title: "Logging Architecture"
author: ["Kubernetes contributors"]
publisher: "Kubernetes"
link: "https://kubernetes.io/docs/concepts/cluster-administration/logging/"
accessed: 2026-10-12
tier: 2
areas: ["AI infrastructure security"]
topics: ["Forensic preservation of GPU clusters and agent runtimes","Agent runtime checkpointing and forensic reconstruction"]
found-by: "codex-1"
written-by: "gpt-6"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# Logging Architecture

**Provenance.** Official documentation read in logging-lifecycle and rotation sections on October 12, 2026. Page's footer revision date is not treated as a new publication.

**Who is behind it.** Kubernetes maintainers; operational documentation, not a recovery experiment.

## Facts

- Pod eviction removes local container logs: "along with their logs" (How nodes handle container logs). October 2026 documentation; original platform guidance. External copies are a separate case. ^f1
- Retrieval is partial: "Only the contents of the latest log file are available" (Log rotation). Same access date; original documentation, referring to kubectl logs. ^f2

- Defaults retain one terminated container after restart and rotate at "default 10Mi" with five files (same sections). October 2026; original configurable defaults. ^f3

## Views

- Maintainers recommend storage and lifecycles independent of nodes, pods and containers (introduction); no quantified confidence. ^v1

## Summary

Application stdout/stderr, host service logs and a separate cluster logging backend are different evidence locations. Node-local logs do not automatically become durable cluster records. Evicting a suspect pod can therefore remove a useful trail, while ordinary log retrieval can overlook rotated files.

## Key numbers

- Rotation and restart-retention defaults: see ^f3.

## Methods and limits

Documented defaults are configurable. Evidence survival depends on forwarding, retention and storage; no claim that every eviction securely erases residual disk bytes.
