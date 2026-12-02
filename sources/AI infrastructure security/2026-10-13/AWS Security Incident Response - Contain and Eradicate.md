---
type: source
kind: webpage
title: "AWS Security Incident Response User Guide — Contain and Eradicate"
author: ["Amazon Web Services"]
publisher: "AWS Documentation"
link: "https://docs.aws.amazon.com/security-ir/latest/userguide/contain.html"
accessed: 2026-10-13
tier: 3
areas: ["AI infrastructure security"]
topics: ["Revoking and stopping AI agent workloads","Rogue AI incident response planning","Private authority and advance agreements for AI shutdown"]
found-by: "codex-1"
written-by: "gpt-6"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# AWS Security Incident Response User Guide — Contain and Eradicate

**Provenance.** Read the current official [Contain](https://docs.aws.amazon.com/security-ir/latest/userguide/contain.html) and [Eradicate](https://docs.aws.amazon.com/security-ir/latest/userguide/eradicate.html) chapters. Found through incident-response verification searches. Neither shows an issuance date.

**Who is behind it.** AWS describes its own response service; authoritative service semantics, with a provider interest in adoption.

## Facts

- EC2 network containment leaves the instance "running and intact" (Contain, Supported containment actions). As of 2026-10-12; original provider documentation. ^f1
- Security-group containment has a live-connection caveat: "Existing tracked connections aren't shut down as a result of changing security groups" (same section). As of 2026-10-12; original provider statement. ^f2
- Eradication scope spans "all affected accounts, resources, and instances" (Eradicate, opening). As of 2026-10-12; original guidance. ^f3

- Advance permissions/preferences enable "reversible, automated actions" in the subscribing customer's environment (Contain opening/Decision-making). Original provider documentation; reread 2026-10-13. ^f4
- Provider assessment uses customer preferences and severity: "whether containment action is warranted" (Contain, incident lifecycle). Original current documentation; checked 2026-10-13. ^f5

## Views

- AWS recommends considering clean re-imaging or replacing infected resources and terminating the infected item (Eradicate, checklist). No complete-stop result or confidence estimate reported. ^v1

The 2026-10-13 standing-arrangements reread confirms authority comes from the affected customer's onboarding preferences and roles. It is not an outside notifier's entitlement to contain a different tenant. Even these automated actions leave EC2 execution and tracked connections possible (^f1–^f2); the published chapter gives no measured delay.
