---
type: "source"
kind: "article"
title: "xAI Dev Leaks API Key for Private SpaceX, Tesla LLMs"
author: ["Krebs, Brian"]
issued: "2025-05-01"
publisher: "Krebs on Security"
link: "https://krebsonsecurity.com/2025/05/xai-dev-leaks-api-key-for-private-spacex-tesla-llms/"
accessed: "2026-10-17"
tier: 2
areas: ["AI infrastructure security"]
topics: ["AI infrastructure identity and supplier compromises"]
found-by: "codex-1"
written-by: "gpt-6"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# xAI Dev Leaks API Key for Private SpaceX, Tesla LLMs

**Provenance.** Original article body read from publisher helper text; reader comments excluded from evidence. Found alongside [[xAI secret leak - GitGuardian disclosure timeline 2025]], which covers the same exposure with later first-person detail. No DOI/arXiv.

**Who is behind it.** Security reporter Brian Krebs interviews GitGuardian’s Eric Fourrier and marketing officer Carole Winqwist, plus Seralys researcher Philippe Caturegli. GitGuardian sells credential monitoring; hypotheses about proprietary data and follow-on attacks need that attribution. The article also contains political commentary unrelated to what the key reached.

## Facts

- Fourrier reports access to “at least 60 fine-tuned and private LLMs” (paragraph beginning GitGuardian’s Eric Fourrier). Original interview claim as of May 1, 2025, not a count of stolen datasets or checkpoints. ^f1
- March 2 author alert preceded formal security-team notice; “as of April 30” the key remained usable (paragraph beginning Fourrier found). Repository removal followed. Original interviews, May 1; this article does not independently confirm credential revocation, unlike GitGuardian’s May 7 account. ^f2
- Caturegli reports “no indication that federal government or user data could be accessed” (paragraph beginning Caturegli said while). Original bounded researcher statement, May 1; it is not evidence that every possible extraction route was ruled out. ^f3

## Views

- Fourrier infers some models were fine-tuned on SpaceX/Tesla data. The article does not document recovering that training material. Winqwist proposes prompt-injection/supply-chain risks without demonstrating those permissions or effects. ^v1
- Caturegli sees prolonged credential validity as evidence of weak monitoring/key management. No independent organizational-control audit is supplied. ^v2

## Summary

This expands the same March–May exposure; the model count is not a count of recovered datasets. No demonstrated proprietary-data extraction or final operator investigation is supplied.

## Key numbers

- At least 60 accessible fine-tuned/private models, attributed to Fourrier (f1).
- March 2→April 30: 59 calendar days, calculated (f2).

## Methods and limits

Interview-based reporting, largely dependent on the discoverers. No malicious access log, recovered proprietary material or incident-wide xAI findings.
