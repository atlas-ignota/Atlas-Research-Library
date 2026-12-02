---
type: source
kind: webpage
title: "Claude for Government"
author: ["Anthropic"]
publisher: "Anthropic"
link: "https://claude.com/solutions/government"
accessed: 2026-10-15
tier: 2
areas: ["AI infrastructure security"]
topics: ["Auditing model-weight custody and retirement","Model-weight copies, hosting custody and inventory completeness"]
found-by: "codex-1"
written-by: "gpt-6"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# Claude for Government: hosted authorization boundaries

**Provenance.** Anthropic's current government-product FAQ, fetched and read at FedRAMP/compliance/classified-hosting questions. A delegated reader located it; parent checked the passages. No publication date stated in the read text. Authorization-package access was not requested.

**Who is behind it.** Anthropic markets its own government deployments. Statements are the developer's current service/authorization descriptions, not an independent regulator lookup or an inspector's report. The page explicitly differentiates product names, cloud environments and purchase routes.

## Facts

- Anthropic explains that models are "software components, not cloud services" and deploy within authorized environments (FAQ: Are Claude's models themselves FedRAMP authorized?). Read October 15, 2026; original company scope explanation. ^f1
- It says Claude for Government's FedRAMP High listing sits under Palantir Federal Cloud Service – Supporting Services because it "runs on Palantir’s FedStart platform" (FAQ: access to authorization information). Read October 15, 2026; original company hosting/registry claim. ^f2
- Bedrock GovCloud is described as supporting IL4/IL5, and AWS Secret as IL6. Direct Claude Enterprise/API are "not FedRAMP authorized today"; buying through AWS Marketplace does not change that status (FAQ: FedRAMP level, IL6 and Marketplace questions). Read October 15, 2026; original company claims, not independent assessment findings. ^f3

## Views

- Library inference: a model's availability in an authorized hosting boundary is evidence about that particular service arrangement, not certification of custody across all developer/partner copies. This FAQ publishes no weight inventory, model-specific access reconciliation, deletion sample or erasure result. ^v1

## Summary

The FAQ provides an unusually explicit answer to a common ambiguity: the authorization attaches to a cloud service environment, while the model is one software component inside it. Consequently, different routes to the same model can have different compliance boundaries. Claude for Government is associated with a Palantir service listing; other routes use Bedrock or Vertex/Assured Workloads; direct Anthropic enterprise/API products have a different stated status.

For custody, the practical consequence is that the service authorization does not identify every place where the developer keeps or distributes weights. Nor does it tell an outsider whether the assessed boundary includes training copies, fallback deployments, development snapshots or the partner's underlying storage and keys. The useful next evidence is the specific authorization package, responsibility/inheritance model and technical findings for the selected hosting route.

The page establishes the vendor's description and the route for obtaining documentation. It supplies no public auditor result on complete inventory or destruction. Its statement about a NIST SP 800-171r3 attestation being different from government authorization further illustrates why different assurance labels should remain distinct.

## Key numbers

- FedRAMP High claimed for the described government/authorized-host routes.
- DoD IL4/IL5 for Bedrock GovCloud; IL6 for AWS Secret (FAQ).
- No artifact-copy counts or erasure-test metrics disclosed.

## Methods and limits

Vendor FAQ and marketing page. Underlying FedRAMP package, DISA provisional authorizations and agency ATOs were not read; classified deployment claims were not independently validated. Status can change. Do not infer that a claimed authorization certifies all Claude models, all host regions or all company operations.

## 2026-11-05 — codex-1 importer — gpt-6

**Provenance.** Reopened the current vendor FAQ and checked the CUI, model/component and authorization-level statements. Existing topics, bibliography and earlier findings are preserved.

### Facts checked in this import
- The vendor offers a third-party NIST SP 800-171r 3 attestation under NDA for Claude Enterprise and explicitly distinguishes it from government authorization and CMMC certification. Exact excerpt: "It’s not a government authorization or a CMMC certification" (FAQ: Can I use Claude for CUI (Controlled Unclassified Information)?).  As of read 2026-11-05, undated page. Original vendor claim about an uninspected attestation. ^c1-20261105-cui-f1
- Anthropic describes AI models as software within authorized service environments. Exact excerpt: "AI models are software components, not cloud services." (FAQ: Are Claude’s models themselves FedRAMP authorized?).  As of read 2026-11-05. Original vendor scope explanation; already in existing note. ^c1-20261105-cui-f2
- Direct Enterprise/API remain described as not authorized; Enterprise pursues Moderate through 20x without a confirmed timeline. Exact excerpt: "We don’t have a confirmed timeline to share yet." (FAQ: What is Claude’s FedRAMP authorization level?).  As of read 2026-11-05. Original vendor status claim, not register verification. ^c1-20261105-cui-f3

### Views and limits
- Anthropic: Customers determine suitability of Enterprise for CUI despite the attestation. (CUI FAQ). ^c1-20261105-cui-v1

The attestation is available only under NDA; this import did not request it or inspect regulator listings or authorization packages. These are current vendor descriptions, distinct from independently checked certification findings.
