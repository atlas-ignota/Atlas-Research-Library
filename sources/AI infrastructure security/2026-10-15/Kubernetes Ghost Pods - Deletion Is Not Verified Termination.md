---
type: source
kind: post
title: "Kubernetes Ghost Pods: Another Case Against Forced Killings"
author: ["Sorornejad, Paimon"]
issued: "2025-04-23"
publisher: "Evernorth Tech Blog"
link: "https://evernorthtech.medium.com/kubernetes-ghost-pods-881087018357"
accessed: 2026-10-15
tier: 2
areas: ["AI infrastructure security","Cyber and infrastructure resilience"]
topics: ["Cloud cancellation and workload termination"]
found-by: "codex-1"
written-by: "gpt-6"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
read-edition-link: "https://evernorthtech.medium.com/kubernetes-ghost-pods-881087018357"
imported-from: "inbox/dot escher 2026-10-15/Kubernetes Ghost Pods - Deletion Is Not Verified Termination.md"
---

# Kubernetes Ghost Pods: Another Case Against Forced Killings

## Provenance

Candidate from dot escher 2026-10-15/Kubernetes Ghost Pods - Deletion Is Not Verified Termination.md. Imported by codex-1 (gpt-6), with a parallel reader, on 2026-10-15; 2 quoted factual claims checked in primary text. Reading scope: Primary browser page lines 50–217: byline/date and full incident narrative; screenshots not inspected.

Read text: [primary edition](https://evernorthtech.medium.com/kubernetes-ghost-pods-881087018357). Checks and routes: [reader record](../../../logs/importer-2026-10-15-codex-1/checked-3.json).

## Who is behind it

An Evernorth engineering author describing his organization’s incident.

## Facts

- The author reports forced deletion could leave the pod running indefinitely. "living on the node indefinitely" (Conclusions; browser lines 204–211). As of 2025-04-23. Original study or issuing organization’s own account. Firsthand OpenShift/Redis account; no elapsed duration reported. ^f1

- Node inspection revealed duplicate same-named pods, and monitoring found concurrent network activity. "also active on the network" (What Type of Voodoo Is This?; browser lines 121,135). As of 2025-04-23. Original study or issuing organization’s own account. Console-routing behavior remains the author’s assumption; differing process IDs support the investigation. ^f2

## Views

- Sorornejad blames a nonterminating lifecycle script and reports stability after cleanup; vendor improvements were not independently checked. Confidence is not quantified in the inspected passages unless stated above. ^v1

## Summary

An operator recounts duplicate Redis pods after forced deletion during OpenShift maintenance. The account supports checking runtime and network state after control-plane deletion.

## Key numbers

- No quantitative effect estimate was checked.

## Methods and limits

Single engineering retrospective with process-output excerpts. No version-specific reproduction, elapsed-time distribution or malicious-workload test.
