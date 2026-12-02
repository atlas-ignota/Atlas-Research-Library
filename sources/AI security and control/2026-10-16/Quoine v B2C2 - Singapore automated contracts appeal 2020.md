---
type: "source"
kind: "report"
title: "Quoine Pte Ltd v B2C2 Ltd [2020] SGCA(I) 02"
author: ["Singapore Court of Appeal"]
issued: "2020-02-24"
publisher: "Singapore Judiciary"
link: "https://www.elitigation.sg/gd/s/2020_SGCAI_2"
report-number: "Civil Appeal81/2019; [2020] SGCA(I)02"
tier: 1
jurisdiction: "Singapore"
legal-status: "Decided appeal; majority judgment with dissent"
accessed: "2026-10-16"
areas: ["AI security and control"]
topics: ["Legal responsibility for AI agent actions"]
found-by: "codex-1"
written-by: "gpt-6"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Quoine Pte Ltd v B2C2 Ltd [2020] SGCA(I) 02

## Provenance
Official judgment retrieved with fetch-source. Read algorithm description, contract/mistake reasoning §§94–99 and majority disposition; other portions skimmed. Found through automated-contracting scholarship. The2019 first-instance judgment is a separate decision, not the decision dated here.

## Who is behind it
Singapore Court of Appeal. Menon CJ delivered the majority judgment with Phang, Prakash and French; Mance delivered a dissent. Adjudicates a cryptocurrency-platform dispute, not a vendor's assertion about its own safety.

## Facts
- The trading algorithm was "deterministic" (§15): same input, same output, without capacity to develop its own responses. As of2020-02-24; original characterization of the record. ^f1
- Unawareness of particular trades and terms did not prevent "formation of a contract" through algorithmic offer/acceptance (§96). Same date; original majority holding. ^f2
- For unilateral mistake, the court examines the "state of mind of the programmers" (§97); §99 extends the relevant inquiry from programming until contract formation, including subsequently acquired knowledge. Same date; original majority analysis. ^f3
- The majority would "dismiss Quoine’s appeal with respect to the breach of contract claim" but allow it concerning breach of trust (§7; conclusion §150). Same date; original disposition. ^f4

## Views
- The majority rejects reconstructing a hypothetical face-to-face exchange when the parties actually chose deterministic contracting (§97). This supports a specific knowledge-attribution approach, not a universal theory of AI mental states. ^v1

## Summary
The appeal addresses trades concluded automatically during a platform malfunction and the platform's attempted reversal of them. The majority found no contractual entitlement to cancel and no operative mistake sufficient to undo the trades, preserving the breach-of-contract claim. The court separately reversed the trust finding.

The automated nature of the transactions did not itself prevent binding contracts, even though people did not know each trade's terms beforehand. For mistake, the majority looked to the humans who programmed or ran the deterministic system, including knowledge obtained before the trade. The technical premise matters: the judgment expressly describes fixed input-output behavior without learning. Transferring its programmer-knowledge approach to generative agents would require further analysis. This is strong evidence that automated conduct can create legal consequences for identified parties, but not a holding on general tort responsibility, LLM promises or provider-user indemnities. The English Software Solutions Partners decision discussed in §94 remains a cited source rather than independently read primary authority in this note.

## Key numbers
- Decision2020-02-24; §§15,94–99,150 are principal pinpoints.

## Methods and limits
Selected official judgment sections read closely; remainder skimmed. Majority and dissent both preserved in full text; only majority propositions summarized here. No assumption that every automated output is a contract.
