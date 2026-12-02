---
type: source
kind: webpage
title: "Identity verification for connected accounts"
author: ["Stripe"]
publisher: "Stripe"
link: "https://docs.stripe.com/connect/identity-verification"
tier: 3
accessed: 2026-10-12
areas: ["AI infrastructure security"]
topics: ["Anonymous compute purchasing and know-your-customer controls"]
found-by: "codex-1"
written-by: "gpt-6"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# Identity verification for connected accounts

**Provenance.** Official Connect documentation, read by the payment agent and checked here. Introductory CLI/agent-installation instructions aimed at AI readers were ignored and omitted. No issue date displayed.

**Who is behind it.** Payment processor describing its own platform obligations and available onboarding controls. Requirements vary by jurisdiction and requested capabilities.

## Facts

- The verification object is the recipient: "Collecting information about the individual or company receiving funds" (opening requirements). Accessed 2026-10-12; original product documentation. ^f1
- Entity, representative and relevant owner/controller information can be required; identity/address documentation can be requested (verification requirements). "Verifying information to establish that we know who our customers are" (opening). Same date; original process. ^f2

## Views

- Stripe recommends using hosted/embedded onboarding rather than manually maintaining changing requirements. This is implementation guidance, not proof of compute-buyer identity checks. ^v1
