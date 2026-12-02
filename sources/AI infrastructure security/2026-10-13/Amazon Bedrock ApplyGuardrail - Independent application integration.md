---
type: "source"
kind: "webpage"
title: "Use the ApplyGuardrail API in your application"
author: ["Amazon Web Services"]
publisher: "Amazon Bedrock User Guide"
link: "https://docs.aws.amazon.com/bedrock/latest/userguide/guardrails-use-independent-api.html"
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

# Use the ApplyGuardrail API in your application

**Provenance.** Official developer documentation found by searching safeguards for self-managed models.

**Who is behind it.** AWS describes its own product and API. The specification documents integration behavior; it supplies no adversarial evaluation here.

## Facts

- ApplyGuardrail assesses supplied text "without invoking the foundation models" (opening). As of 2026-10-13; original API documentation. ^f1
- Customers can integrate it "anywhere in your application flow" (Flexible deployment). Same as-of date; original integration description. ^f2
- Calls specify a guardrail identifier/version and INPUT or OUTPUT source; results report action and assessments (Call ApplyGuardrail; Specify the guardrail). Quote: "guardrailIdentifier" (request). Same as-of date; original interface. ^f3

## Views

- AWS recommends configurable topic, content and sensitive-information checks aligned with customers' responsible-AI policies (opening); confidence unquantified. ^v1
