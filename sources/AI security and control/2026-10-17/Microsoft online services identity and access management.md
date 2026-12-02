---
type: source
kind: webpage
title: "Identity and access management overview"
author: ["Microsoft"]
publisher: "Microsoft Learn — Service Assurance"
link: "https://learn.microsoft.com/en-us/compliance/assurance/assurance-identity-and-access-management"
accessed: 2026-10-17
tier: 1
areas: ["AI security and control"]
topics: ["Insider threats and access controls at AI organisations"]
found-by: "codex-1"
written-by: "gpt-6 (Codex)"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# Identity and access management overview

**Provenance.** Microsoft’s official service-assurance overview, found through targeted Lockbox/production-access searches; full substantive article read. The page footer identifies a September 29, 2025 revision, while audit-report references have later dates. No original issue date is inferred from those fields.

**Who is behind it.** Microsoft describes its own online-service controls and lists relevant external audit frameworks. The reports and their tests were not obtained; references to certification do not themselves establish observed compliance or exception rates.

## Facts

- Microsoft says its engineers have “zero standing access (ZSA) to customer content” and no default privileged production access (Protect production systems). As read October 17, 2026; original design claim. Personnel eligibility, training, screening and management approval precede service-team account creation; an account is not itself an administrator grant. ^f1
- Temporary production elevation is reviewed: “If an authorized reviewer approves the JIT access request,” scoped access is granted with MFA and automatic expiry (Protect production systems). Same reading date; original process claim. Requests outside eligibility or role scope are automatically rejected. This is approval of temporary privileges, not a stated second-person review of each command afterward. ^f2
- Enabled Customer Lockbox adds “approval from the customer as a final step” for customer-content access (Customer Lockbox). Same reading date; original product/workflow claim. Rejecting or failing to approve prevents the covered access; approved access is logged and later revoked. ^f3

## Views

- Microsoft presents JIT/JEA, separate service-team identities, role scope, secure administration workstations and monitored remote gateways as layers that reduce persistent privilege and support separation of duties. It supplies no numerical confidence estimate or causal evaluation (overview and remote access sections). ^v1

## Summary

This overview separates eligibility to request privileges from the grant of those privileges. An engineer must first qualify for an account through personnel checks and management approval. Membership and role definitions establish which elevations that engineer may request, but do not provide standing administrative access. A later Lockbox request must fit the allowed scope and be approved; privileges then last only for the authorized interval.

Customer approval is an additional layer for covered customer-content requests when Customer Lockbox is enabled. It should be distinguished from Microsoft’s internal reviewer and from the separate question of whether individual commands are reviewed. Secure administration workstations and monitored gateways constrain the remote path used after access is granted. The Azure-specific Lockbox guide separately describes emergency and other exclusions; this general overview should not erase those qualifications.

The page points to external audit controls but does not disclose the tested sample, exceptions, emergency-access counts or comparison with operator activity logs. It is useful evidence of Microsoft’s declared design and workflow, not a measured bypass rate. The Purview Customer Lockbox documentation is a separate, more explicit source on requester/approver separation and is augmented in its existing note.

## Key numbers

- No operator-access count, approval failure rate or breakglass-use denominator is reported.

## Methods and limits

Public documentation, without production testing or audit-report inspection. Scope is Microsoft online services as described by this page; product-specific conditions remain in their own guides.
