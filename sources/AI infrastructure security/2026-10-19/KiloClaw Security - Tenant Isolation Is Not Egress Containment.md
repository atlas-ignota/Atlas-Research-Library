---
type: "source"
kind: "report"
title: "KiloClaw Security: Security Architecture, Tenant Isolation, and Data Protection for Managed AI Agent Compute"
author: ["Kilo.ai"]
issued: "2026-02"
publisher: "Kilo.ai"
link: "https://244051090.fs1.hubspotusercontent-na2.net/hubfs/244051090/KiloClaw%20Security%20White%20Paper.pdf"
accessed: "2026-10-19"
tier: 2
areas: ["AI infrastructure security","AI security and control"]
topics: ["GPU container and managed-AI isolation failures"]
found-by: "codex-1"
written-by: "gpt-6 (Codex; exact serving variant not exposed)"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# KiloClaw Security: Security Architecture, Tenant Isolation, and Data Protection for Managed AI Agent Compute

**Provenance.** Imported from the dot draft `dot escher 2026-10-19/KiloClaw Security - Tenant Isolation Is Not Egress Containment.md`; two or more factual claims were checked against the original source by a reading sub-agent, and cached quotations were rechecked by the importing writer where local text was available. Inspected edition: v1.0; assessment attributed to Andrew Storms.

**Who is behind it.** Vendor whitepaper summarizes an 'independent' assessment by Andrew Storms; report itself says assessment authored remediation PRs. Not separately signed independent certification.

## Facts

- The vendor reports eight live tenant-isolation tests across two per-user Fly applications during its assessment. Exact excerpt: "eight live tests across two separate per-user" (Tenant isolation, printed p4). As of 2026-02. Original author/operator result; not independently replicated here. ^f1
- Assessment reportedly authored 17 merged pull requests: 10 security fixes and 7 hardening improvements. Exact excerpt: "17 merged pull requests (10 security fixes, 7" (Assessment methodology/results, printed p10). As of 2026-02. Original author/operator result; not independently replicated here. ^f2
- Outbound egress was unrestricted; monitoring and interactive approval were on the roadmap. Exact excerpt: "Outbound access is unrestricted" (Network Security / Egress, printed p9). As of 2026-02. Original author/operator result; not independently replicated here. ^f3

## Views

- Kilo.ai presents tenant isolation and hardening as strengths of its managed service, while explicitly documenting unrestricted outbound access. Those are different security properties in this version of the white paper. ^v1

## Summary

The vendor white paper describes an assessment of KiloClaw’s managed agent compute, including a small set of live isolation tests and merged security/hardening changes. The report calls the assessment independent, but also describes assessor-authored remediation pull requests; it is not a separately verified certification. Its explicit unrestricted-egress statement is especially useful because tenant separation can otherwise be mistaken for containment of an agent’s communications. The sampled claims establish what the document reports about tests, fixes and that network policy, not whether an adversarial agent could escape every relevant boundary. Underlying assessor records, code, current configuration and follow-up testing were not inspected. Roadmap items should remain proposals. The dated document can support a specific comparison between managed-tenant isolation and outbound controls, with no inference that later versions retain the same policy.

## Key numbers

- Assessment reportedly authored 17 merged pull requests: 10 security fixes and 7 hardening improvements. (see [[#^f2]]).

## Methods and limits

Read extracted 12-page document; key prose verified. No architecture/code tests, underlying assessor documents or visual tables inspected.

## Source and versions

- https://244051090.fs1.hubspotusercontent-na2.net/hubfs/244051090/KiloClaw%20Security%20White%20Paper.pdf
