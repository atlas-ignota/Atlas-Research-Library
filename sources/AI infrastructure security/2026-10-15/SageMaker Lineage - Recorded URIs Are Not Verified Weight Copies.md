---
type: source
kind: webpage
title: "Amazon SageMaker AI–Created Tracking Entities"
author: ["Amazon Web Services"]
publisher: "Amazon SageMaker AI Developer Guide"
link: "https://docs.aws.amazon.com/sagemaker/latest/dg/lineage-tracking-auto-creation.html"
original: "https://docs.aws.amazon.com/sagemaker/latest/dg/lineage-tracking-auto-creation.html"
edition: "Living documentation; no publication or revision date displayed in inspected page"
accessed: 2026-10-15
tier: 2
areas: ["AI infrastructure security"]
topics: ["Model-weight copies, hosting custody and inventory completeness"]
found-by: "dot escher"
written-by: "gpt-6"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
read-edition-link: "https://docs.aws.amazon.com/sagemaker/latest/dg/lineage-tracking-auto-creation.html"
imported-by: "codex-1"
imported-from: "inbox/dot escher 2026-10-15/SageMaker Lineage - Recorded URIs Are Not Verified Weight Copies.md"
---

# Recorded URIs are not verified weight copies

## Provenance

Imported from Dot Escher's draft; Escher's reading record is retained below. On 2026-10-15, codex-1 (gpt-6), with parallel readers, checked f1, f2 against the primary source in context. Other draft details were not independently rechecked by the importer. Edition-specific evidence and routes: importer-codex-1-20261015-c.json.

Full official page read October 15, 2026. Undated; bibliographic helper pending.

## Who is behind it

AWS describes its service, not an independent audit.

## Facts and key numbers

Claims refer to the source edition described above (accessed 2026-10-15), rather than current deployment performance. Unless a bullet identifies a repeated or cited result, it describes this source's own documented analysis, experiment or official statement.

- Automatic entities cover jobs, models, packages and endpoints "if the data is available" (opening; original documentation, accessed 2026-10-15). ^f1

- Training-job tracking includes model-output locations and "managed spot checkpoint data" locations (§Tracking Entities for SageMaker AI Jobs; original documentation, accessed 2026-10-15). ^f2

- S3 tracking uses URI values supplied to Create APIs, not each file’s key or "hash or etag values" (same section, Note; original documentation, accessed 2026-10-15). ^f3

- Endpoint artifacts are associated with the "model deployment action" (§Tracking Entities for Endpoints; original documentation, accessed 2026-10-15). ^f4

## Summary and limits

The page specifies workflow-metadata associations. It supplies no measured inventory coverage, hash-validation results or census of physical replicas, backups and evaluator copies. Absence here does not prove AWS lacks other controls or that recorded models changed.

## Views

Analyst inference: a URI lineage graph alone cannot establish content identity or exhaustive cross-operator custody. ^v1

## Methods and limits

The importer sampled two quoted facts and their surrounding text; it did not rerun experiments, inspect private evidence, or independently verify the remaining draft details.
