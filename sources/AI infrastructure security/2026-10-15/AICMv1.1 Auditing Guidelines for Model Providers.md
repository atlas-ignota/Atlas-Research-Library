---
type: source
kind: report
title: "AICMv1.1 Auditing Guidelines for Model Providers (MP)"
author: ["Cloud Security Alliance"]
issued: 2026-06-22
publisher: "Cloud Security Alliance"
link: "https://cloudsecurityalliance.org/artifacts/aicmv1-1-auditing-guidelines-for-model-providers-mp"
accessed: 2026-10-15
license: "CSA default Research and Publications copying license; retain notice; no modification or translation without consent"
tier: 1
areas: ["AI infrastructure security"]
topics: ["Auditing model-weight custody and retirement","Model-weight copies, hosting custody and inventory completeness"]
found-by: "codex-1"
written-by: "gpt-6"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# AICMv1.1 Auditing Guidelines for Model Providers

**Provenance.** Original CSA publication, found by following the prior weight-custody run's unread lead. Fetched the complete public HTML and read the custody-relevant controls: A&A-02, AIS-04/14, BCR-08, CCC-04/09, CEK-14, DCS-06/07, DSP-02/03/16/19, IAM-01–09, LOG-07/12 and UEM-04. Other controls were searched, not comprehensively assessed. No provider's completed audit is attached. Full text: AICMv1.1 Auditing Guidelines for Model Providers - Full text. CSA's default publication copying license was checked in the dated completion below.

**Who is behind it.** CSA is an industry security and assurance organization that also operates STAR. These are its recommended audit procedures, with professional judgment explicitly retained. Its institutional interest includes adoption of its controls and assurance programmes. Individual authors and funding were not identified on this resource page.

## Facts

- DCS-07 calls for a secure registry containing a "versioned inventory" of model artifacts, including training data, code and weights, with lineage and deployment status. The control specification covers relevant physical and logical assets at all provider sites. As of June 2026; original audit prescription, not an observed inventory. ^f1
- AIS-14 has a distinct "Verify Population Completeness" procedure: cross-check the cache inventory against architecture, deployment, scaling and other service records. Its population includes distributed weight systems, quantized weight caches and fine-tuning intermediates; evidence inspection uses a risk-based sample. As of June 2026; original prescription. ^f2
- DSP-19 requires documentation of "physical locations", including processing and backup locations, authoritative location records, completeness checks, jurisdictional rules and supplier/cloud obligations. As of June 2026; original prescription. ^f3
- CCC-04 requires cross-checking model populations against registries, weight version control, pipelines and deployment logs, then reconciling access lists against identities, authentication logs and other records. Sampled controls include "model weights and checkpoints", automated systems, approvals and unauthorized-modification testing. IAM-03 separately includes human, service and agent identities. As of June 2026; original prescription. ^f4
- DSP-02 asks auditors to sample disposal requests through completion, examine erasure evidence, verify removal in replicated "distributed systems", and examine disposal of model versions, experiment data and metadata. DSP-16 emphasizes training-data retention schedules and deletion logs. As of June 2026; original prescription. ^f5
- CEK-14 explicitly covers retirement of keys protecting weights and checkpoints, temporary/residual keys in memory and containers, unrecoverability of managed keys and destruction records containing "key ID", source system, method and responsible user. Its text permits revocation or destruction in places; it supplies no measured proof that a particular revocation erased every recoverable key copy. As of June 2026; original prescription and stated textual limit. ^f6
- A&A-02 directs independent assessments "at least annually" and checking that training environments, pipelines and deployment infrastructure fall within scope. BCR-08 requires protected model backups and restoration evidence; CCC-09 requires preservation of artifacts/checkpoints for rollback. Retirement therefore needs explicit retention decisions alongside resilience controls. As of June 2026; original prescriptions; the final implication is Library inference. ^f7

## Views

- CSA recommends a combination of documented populations, reconciliation, sampled implementation evidence and identity controls, adapted through auditor judgment. It gives no universal count of copies or quantitative confidence level for population completeness. ^v1
- Library inference: these procedures provide an existing route to challenge custody beyond serving endpoints. They do not themselves establish an independently discovered census of every recoverable shard set, partner copy, backup and live memory image. The read controls do not prescribe a single end-to-end challenge-discovery protocol or report a completed one. ^v2

## Summary

The guideline is substantially more specific about model artifacts than a generic claim to ISO or SOC compliance. It explicitly reaches weight registries, distributed weight caches, access-list completeness, model backups, physical storage records and model-version disposal. Some controls ask for operational evidence rather than policies alone: sampled disposal requests, erasure logs, reconciliation records, unauthorized-change tests and backup restoration results.

Its important limit is the unit of assessment. Model versions, cache components, devices, storage locations and identities are separate populations. Cross-checking architecture documents or registry records is useful but can inherit omissions shared by those records. Sampling controls on a declared population cannot by itself establish that the population contains every consequential copy. Furthermore, preservation for rollback and business continuity is intentional: deprecating an endpoint does not imply that its artifacts should already have been destroyed.

The concrete procurement question is which of these controls were in scope, what populations were supplied, how completeness was challenged, what exceptions and retained copies remained, and what destructive or recovery tests were actually performed. A STAR entry or a framework mapping is not that evidence.

## Key numbers

- At least annual independent assessment: A&A-02.
- At least annual or material-change inventory refresh: DCS-07 and DSP-03 control specifications; this is a minimum governance cadence, not a continuous copy census.
- No copy count, deletion success rate or executed provider assessment is supplied by this guidance.

## Methods and limits

Normative procedural guidance, read selectively for custody. Recommendations are not measurements or mandatory consequences of every certificate. DSP-03 is framed around sensitive/personal data, and DSP-16 concentrates on datasets; do not silently read either as a universal mandatory deletion of all retired weights. Key revocation needs the separate recovery analysis in [[NIST SP 800-88 Rev 2 - Guidelines for media sanitization]].
