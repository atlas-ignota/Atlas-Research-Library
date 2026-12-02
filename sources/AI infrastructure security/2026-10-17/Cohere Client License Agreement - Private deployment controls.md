---
type: source
kind: webpage
title: "Client License Agreement"
author: ["Cohere Inc."]
issued: 2026-08-27
publisher: "Cohere"
link: "https://cohere.com/client-license-agreement"
accessed: 2026-10-17
tier: 2
areas: ["AI infrastructure security"]
topics: ["Hosted model safeguards and divided provider control"]
found-by: "codex-1"
written-by: "gpt-6"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# Client License Agreement

**Provenance.** Read the current public CLA, especially scope, §§1–5, 11–12. Applies to products made available by resale partners or installed on partner products; not assumed to be every direct-sales customer's contract.

**Who is behind it.** Cohere's provider-drafted standard legal terms. Rights granted by a contract do not establish traffic actually received or a deployed enforcement mechanism.

## Facts

- The license is "revocable" (§1(b)); the customer is responsible for its on-premises/private-cloud environment and security (§3(a)). As of last update 2026-08-27; original contractual text. ^f1
- The customer must provide a per-product-instance "Usage Report", excluding confidential information contained in customer data; Cohere/partner/selected auditor can inspect compliance on "ten (10) days’ prior written notice" during the term and for a year afterward (§5). Same date; original obligations, not audit performance. ^f2
- Cohere can suspend or require partner suspension for specified misuse and include "measures designed to verify or prevent" unauthorized/illegal use (§11(b)). Same date; contractual authority, no implementation described. ^f3
- Removal/deletion and requested certification are due "Within five (5) calendar days" after termination (§11(e)). Same date; contractual posttermination duty, no technical erasure proof. ^f4
- Updates arrive through the partner; customer tests them, and support can be withheld when the installed release is "more than two Updates behind" (§12(b)). Same date; original update/support conditions, no remote installation right established. ^f5

## Views

No separate efficacy assessment; the terms allocate operational responsibility, reporting and legal remedies.

## Summary

The CLA describes a private deployment with retained developer contractual powers rather than ordinary developer-hosted traffic review. A revocable license and Usage Policy obligations coexist with customer responsibility for the environment and output validation. Reporting occurs per installed product instance, and a contractual audit route survives termination for one year. Neither is evidence that Cohere has routine access to prompts.

Section 4(c) grants broad permission to access/process inputs to provide the product and support compliance. The data-commitment page separately says Cohere does not receive private-deployment inputs, outputs or logs, although commercial usage metadata can be supplied. These statements concern permission and described operation respectively; the CLA alone cannot resolve actual information flow in a particular installation.

Suspension may be exercised directly or through a partner, and Cohere reserves permission to embed verification/prevention measures. The text supplies no heartbeat, expiry, offline-key or forced-stop specification. Termination requires customer removal and potential certification within five days. Updates are delivered through the partner, with customer testing and a support incentive to remain current. That is not a demonstrated power to push a new model into an isolated cluster.

## Key numbers

- Audit notice: 10 days; audit right survives one year (§5).
- Removal: five calendar days after termination (§11(e)).
- Support limitation: more than two updates behind (§12(b)).

## Methods and limits

Public standard CLA, no signed order, audit report or examined container. See [[Cohere Enterprise Data Commitments - Private traffic and metadata]] and [[Cohere private containers - Air-gapped image transfer]].
