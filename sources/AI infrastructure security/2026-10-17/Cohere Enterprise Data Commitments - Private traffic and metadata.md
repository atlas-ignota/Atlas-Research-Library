---
type: source
kind: webpage
title: "Enterprise Data Commitments"
author: ["Cohere"]
issued: 2025-12-05
publisher: "Cohere"
link: "https://cohere.com/enterprise-data-commitments"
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

# Enterprise Data Commitments

**Provenance.** Read the enterprise commitment and FAQ sections, distinguishing SaaS from private and third-party deployment types. Last update December 5, 2025.

**Who is behind it.** Developer's published data-handling commitments, not a customer log or outside audit. Its commercial incentive is to reassure enterprises about private data custody.

## Facts

- For private/third-party deployments, Cohere receives no customer "inputs (prompts) or outputs (generations)" (Control Your Data). As of 2025-12-05; original developer representation. ^f1
- The FAQ says "We do not receive log data in other deployment types" (What data does Cohere collect?, log-data item), contrasting with SaaS. Same date; original representation. ^f2
- Private/third-party arrangements may still provide "certain usage data" according to commercial agreements (FAQ usage-data item), such as frequency/duration, features and aggregate prompt-token counts. Same date; conditional vendor statement, not content access. ^f3
- The page's logging, human misuse review and normal 30-day prompt/generation deletion describe the SaaS platform (Robust Logging and Monitoring; Data Handling and Retention). Exact scope phrase: "SaaS Platform". Same date; no such retention promise established for private customer logs. ^f4

## Views

- Cohere argues these arrangements support customer data control. It supplies no independent assurance result for a particular private deployment. ^v1

## Summary

The page makes an unusually clear boundary: private and third-party inference do not send prompts or generations to Cohere. Its FAQ extends that distinction to log data. The later discussion of reviewing flagged prompts and enforcing the Usage Policy is explicitly about SaaS and should not be imported into an air-gapped installation.

The boundary is narrower than saying Cohere learns nothing about private usage. The FAQ permits commercial agreements to provide some usage metadata, with examples such as duration, features and aggregate input-token counts. The CLA separately requires usage reports and grants audit rights. Content traffic, local system logs, metering and occasional contractual reports are different records.

The page does not identify the private inference operator for every deployment type, require a local classifier, describe customer logs, or establish technical expiry/revocation of installed models. The private-container guide supplies a more concrete customer-side execution example. The CLA's broad input-processing permission should also be kept separate from this page's assertion that no private content is received.

## Key numbers

- The normal 30-day deletion rule belongs to SaaS; private customer retention is not specified here.
- No quantified private monitoring coverage.

## Methods and limits

Developer statement, not independently checked. Commercial amendments could determine which metadata is delivered.
