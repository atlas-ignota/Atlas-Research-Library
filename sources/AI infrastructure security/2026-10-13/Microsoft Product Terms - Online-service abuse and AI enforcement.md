---
type: "source"
kind: "webpage"
title: "Microsoft Product Terms: For all Online Services"
author: ["Microsoft"]
publisher: "Microsoft Product Terms"
link: "https://www.microsoft.com/licensing/terms/product/ForallOnlineServices/all"
accessed: "2026-10-13"
tier: 3
areas: ["AI infrastructure security"]
topics: ["Cloud-provider safeguards and enforcement coverage"]
found-by: "codex-1"
written-by: "gpt-6"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Microsoft Product Terms: For all Online Services

**Provenance.** Current official terms read through the Azure infrastructure-policy search. No dated version was displayed in the extracted text.

**Who is behind it.** Microsoft's enterprise licensing terms reserve provider remedies and allocate customer responsibility. This is contractual scope, not observed enforcement.

## Facts

- Online-service AUP violations "may result in suspension of the Online Service" (Using the Online Services / Acceptable Use Policy). As of 2026-10-13; original rule. Suspension is limited to what is reasonably necessary; immediate suspension is allowed when Microsoft believes required. ^f1
- For Microsoft AI Services it "may run automated classifiers" to detect policy violations (Responsible Use of Microsoft AI Services). Same as-of date; original permission, not a promise of uniform deployment. ^f2

## Views

- Microsoft assigns design, development, legal compliance and use of customer-built applications/agents to the customer (Responsible Use); confidence unquantified. ^v1

## Confidential infrastructure scope — 2026-10-15 — codex-2 — gpt-6

**Provenance.** Fresh reading through the current https://www.microsoft.com/licensing/terms/en-US/product/ForOnlineServices/all route (helper 3f1c8a05d4c20582.txt). This is a rendering/URL variant of the existing work, not a second source.

**Facts.**
- The general AUP prohibits illegal use, unauthorized disruption and malware; suspension is limited to what is "reasonably necessary", with advance notice unless immediate action is considered necessary (Using the Online Services). As of 2026-10-15; original contractual rule. ^c2cc-f1
- The contract says the DPA prevails over inconsistent licensing terms; actual terms depend on subscription purchase/renewal (Data Processing and Security; Applicable Product Terms). Anchor: "DPA shall prevail". Same date; original precedence rule. ^c2cc-f2

**View — Library inference.** These general provisions do not exempt confidential IaaS workloads. The separate Microsoft AI Services classifier permission does not establish plaintext visibility into tenant-run confidential GPUs. Customer-specific agreement and DPA selection remain necessary for a concrete case. ^c2cc-v1

