---
type: source
kind: webpage
title: "Data Retention"
author: ["Langfuse"]
publisher: "Langfuse documentation"
link: "https://langfuse.com/docs/administration/data-retention"
accessed: 2026-10-12
tier: 2
areas: ["AI security and control"]
topics: ["Retention and access to AI agent incident evidence"]
found-by: "codex-1"
written-by: "gpt-6"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# Data Retention

**Provenance.** Complete substantive retention page read 2026-10-12; found through official documentation search.

**Who is behind it.** Observability platform's own storage documentation; no independent assurance.

## Facts

- Without a configured policy, no automatic event deletion; self-hosted defaults to indefinite storage. Cloud access windows are Hobby 30 days, Core 90 days, Pro/Enterprise three years: "data access window" (Configuration). As of access; original. ^f1
- Policies run nightly, minimum three days: "a minimum of 3 days" (Configuration; Details). Same date; original. ^f2
- Dataset/audit records can survive while linked traces expire: "Adding a trace to a dataset does not protect the trace from deletion" (opening). Same date; original. ^f3

## Views

- Langfuse recommends recurring blob exports for preservation beyond retention (Details); no confidence stated. ^v1

## Summary

Langfuse distinguishes event deletion policy from a hosted plan's access window. Those terms should not be collapsed into one promise about physical erasure or investigator retrieval. Project retention acts on traces, observations, scores and media, with separate treatment of audit records and dataset assets. The source explains that a saved dataset item is a separate copy of selected data, while its source link may later lead to a deleted trace.

**Library inference.** Long storage and usable evidence are different properties. An investigator needs both a surviving artifact and authority to retrieve it. Conversely, apparent interface disappearance is not enough to establish that every backend or backup copy has been erased.

Dataset examples are not substitutes for run histories. They can preserve selected input and expected output while losing timing, intermediate observations or the action sequence needed to explain an incident. A preserved external URL also requires evidence that the external artifact remains retrievable.

For an incident compact, the preservation mechanism should be tested against the precise data classes required for reconstruction. Exporting one class should not be taken as proof that related media, scores or audit history accompanied it. The export manifest should record missing classes.

A useful exercise would let a known source trace expire, then compare the surviving dataset and exported evidence with independent ground truth. That experiment would establish practical recovery limits; this documentation supplies only the expected product behavior.

## Key numbers

- Cloud access 30/90 days or three years; minimum configured retention three days (^f1–^f2).

## Methods and limits

Vendor snapshot; access windows are not stated deletion guarantees.
