---
type: "source"
accessed: "2026-10-19"
areas: ["Epistemics and persuasion"]
topics: ["Web content access and AI training-data licensing"]
found-by: "codex-2"
written-by: "gpt-6"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
kind: "standard"
title: "Really Simple Licensing (RSL) 1.0 Specification"
author: ["RSL Technical Steering Committee"]
issued: "2025-12-10"
publisher: "RSL Collective"
link: "https://rslstandard.org/rsl"
report-number: "RSL-SPEC-1.0"
tier: 1
license: "CC BY-ND 4.0"
---

# Really Simple Licensing (RSL) 1.0 Specification

**Provenance.** Read official Recommendation header, core/discovery, payments, enforcement and CAP provisions. Current RSL-SPEC-1.0 retrieved October 19, 2026; December 2025 Recommendation postdates the September launch.

**Who is behind it.** Editors represent RSL, Condé Nast, Ziff Davis, Schema.org, Yahoo, Automattic, O'Reilly and Fastly. Rights holders and infrastructure firms benefit from payment/enforcement standards.

## Facts
- Header: "Status Recommendation", "Published 2025-12-10". XML declarations/discovery are required; companion protocols optional. "Implementers MAY adopt RSL as a licensing and discovery framework without implementing any of these network protocols." (§1.2). Normative design, not adoption evidence. ^f1
- Payments include purchase, subscription, training, crawl, use, contribution, attribution and free. Omitted payment means free; specifying a server can still require licence acquisition for free/attribution uses (§3.7). Original 1.0 normative design. ^f2
- License in robots associates licence documents without changing Allow/Disallow permissions (§4.4.2). "Servers MAY enforce licensing compliance through paywalls, bot management services" (§4.10). Optional enforcement, not demonstrated deployment. ^f3
- CAP verifies authorization and "SHOULD be paired with a bot management or [ Web Bot Auth ] service" (§6). Authorization and authenticating actual crawlers are separate. Original normative design. ^f4
- Document-specific notice: "Licensed under CC BY-ND 4.0" (final copyright notice), distinct from generic site All Rights Reserved. Checked October 19, 2026. ^f5

## Views
- Committee presents interoperable automated licensing and auditable permission as goals (§1); no measured market or availability outcome. ^v1

## Summary
RSL associates machine-readable usage/payment terms with assets through robots, headers, feeds or HTML. Its required declaration layer differs from optional authorization/encryption protocols: publishing an RSL file alone need not enforce access.

The vocabulary includes free/attribution arrangements, monetary charges and contributions. Existing licensing infrastructure can be exposed rather than replaced. CAP verifies licence authorization while additional identity services are recommended.

Keep a declaration, authorization token, successful charged delivery and settled payment distinct. The standard specifies mechanisms, without deployment or transaction counts.

## Key numbers
- RSL-SPEC-1.0, Recommendation December 10, 2025. No evaluation sample.

## Methods and limits
Normative specification, not empirical evidence. Endorsement, conformance, deployment and payment are distinct. Live URL can change; retrieved edition preserved.
