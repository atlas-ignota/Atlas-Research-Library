---
type: "source"
kind: "article"
title: "Mind the Gap: GCP serviceData in Logs Explorer vs. Exported Logs"
author:
  - "Ukshini, Art"
issued: "2026-06-16"
publisher: "Permiso"
link: "https://permiso.io/blog/gcp-servicedata-officially-deprecated-actively-dangerous"
accessed: "2026-11-05"
bib: "page"
retracted: false
tier: 1
areas:
  - "AI infrastructure security"
topics: ["Incident evidence integrity and independent verification"]
found-by: "codex-1"
status: "unreviewed"
standing: "noncanonical"
written-by: "gpt-6"
---

# Mind the Gap: GCP serviceData in Logs Explorer vs. Exported Logs

## Provenance
Permiso research article found through the Escher draft. Read the relevant comparison and inconsistency sections directly from the publisher's text. Screenshots, underlying logs and linked detection rules were not independently inspected.

## Who is behind it
Art Ukshini writes for Permiso, a vendor selling identity visibility and threat-detection services. This is a primary vendor investigation with a commercial interest in detection gaps; the article's wider risk claims are distinguished from its reported examples.

## Facts
- For an audit-logging-removal event, the author reports a populated policyDelta in GCP Logs Explorer but an empty policyDelta downstream; the comparison matched "Same insertId", timestamp, method and principal (The Initial Observation; The Same Event Downstream). Original reported observation, June 16, 2026. ^f1
- A separate role-binding-change event using the same service and method was "correctly exported with its serviceData intact" (The Inconsistency). Original reported comparison, June 16, 2026; no population denominator is supplied. ^f2

## Views
- Ukshini attributes the first event's field loss to the upstream export pipeline and argues detection content can fail if downstream systems lack the fields it uses (The Same Event Downstream; Chronicle discussion). The isolation and cross-platform generalization are the author's conclusions, not independently reproduced results. The discussion specifically distinguishes users of community rules in other platforms from Google SecOps users. ^v1

## Summary
Ukshini reports a mismatch between the semantic content of a GCP audit event as shown in Logs Explorer and its representation in a downstream analytics platform. The event concerns removal of audit logging. According to the article, identity fields still match, but the policy delta describing what changed disappears. A second event involving a role-binding change preserves its serviceData, despite using the same service and method.

The comparison illustrates why successfully receiving an event is weaker evidence than preserving the fields a detection depends on. It also challenges a simple explanation that deprecation alone consistently determines whether serviceData is present. However, the article does not supply a representative event sample, a failure rate, raw records for independent reproduction in this reading, or a corrective retest.

The author's attribution to an export pipeline and wider claims about inherited detection gaps should therefore remain attributed. The source supports a reported field-loss case and a practical validation question, rather than a universal claim about GCP logging or every Google SecOps deployment.

## Key numbers
- No incident or event-population denominator is reported for the two contrasted examples.

## Methods and limits
Vendor case comparison. Prose checked; screenshots, artifacts, platform isolation and production detection failures were not independently reproduced. No provider fix or post-fix validation is established.

## Full-text conversion — 2026-11-06 — codex-1 — gpt-6

GCP serviceData - Full text reproduces the [inspected edition](https://permiso.io/blog/gcp-servicedata-officially-deprecated-actively-dangerous). The substantive publisher HTML article is included with section headings. Conversion limitations and reproduction basis are recorded in Converter notes; this is a full-text handling pass, not an independent replication or a fresh review of all existing factual blocks. ^ft-c1-20261106-gcp
