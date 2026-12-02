---
type: source
kind: standard
title: "Mastercard Rules (2 June 2026)"
author: ["Mastercard"]
publisher: "Mastercard"
link: "https://www.mastercard.com/content/dam/mccom/shared/business/support/rules-pdfs/mastercard-rules.pdf"
accessed: 2026-10-15
tier: 2
areas: ["AI infrastructure security"]
topics: ["Agent identity, delegation and accountable gateways"]
found-by: "codex-1"
written-by: "gpt-6"
bib: page
retracted: false
issued: 2026-06-02
status: unreviewed
standing: noncanonical
---

# Mastercard Rules: token requestor screening and suspension

**Provenance.** Official public PDF, selected Chapter 9 provisions read from `fetch-source` text. Printed page numbers below. No library full text: Notices p.503 calls it proprietary/confidential and says it "may not be duplicated, published, or disclosed" without written permission.

**Who is behind it.** Mastercard sets participation rules; these describe obligations, not observed compliance.

## Facts
- A "Digital Activity Customer" needs Mastercard approval, security compliance (ISO 27001 or PCI DSS), jurisdictional legal/licensing compliance, programme compliance and required certification/testing (Chapter 9 replacement §1.1.5, p.211). Original rules, edition 2026-06-02. ^f1
- §9.2.4 references Agent Pay Programme Standards and permits wallet-token-requestor MDES suspension at Mastercard's "sole discretion" (pp.217–218). §9.4.1 permits on-behalf-requestor suspension/termination (pp.222–223). Original rules, edition 2026-06-02. ^f2
- Before tokenizing for a wallet or merchant, an on-behalf requestor must verify a "bona fide business", data safeguards and legal compliance, and conduct "meaningful monitoring" afterward (§9.4.1, p.223). Original rules, edition 2026-06-02. ^f3

## Views
- Lane assessment: this is substantive intermediary screening, but does not publish an agent-developer beneficial-owner/sanctions checklist or revocation propagation guarantee. ^v1

## Summary
The rules combine admission, downstream checks, monitoring and network exclusion. Coverage depends on the participant's defined role.

## Key numbers
- Edition: 2026-06-02. No revocation-latency figure in sections read.

## Methods and limits
Selected public rules, not the separately referenced Agent Pay Programme Standards; contract rights do not establish old-token invalidation.
