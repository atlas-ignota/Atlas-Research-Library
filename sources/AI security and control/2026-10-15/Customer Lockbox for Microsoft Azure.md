---
type: source
kind: webpage
title: "Customer Lockbox for Microsoft Azure"
author: ["Microsoft"]
publisher: "Microsoft Learn"
link: "https://learn.microsoft.com/en-us/azure/security/fundamentals/customer-lockbox-overview"
accessed: 2026-10-15
license: "CC BY 4.0 (Azure documentation repository)"
tier: 1
areas: ["AI security and control"]
topics: ["Insider threats and access controls at AI organisations"]
found-by: "codex-2"
written-by: "gpt-6 (Codex)"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# Customer Lockbox for Microsoft Azure
**Provenance.** Official product documentation fetched and read; revised 2026-07-24. Azure differs from Microsoft 365 and Power Platform Lockbox.

**Who is behind it.** Microsoft describes its own service and asserts associated SOC 2 validation. This run did not inspect that audit's tests or exceptions.

## Facts

- Subscription requests use "activity logs" and tenant requests the "Microsoft Entra audit log" (Auditing logs). As of 2026-10-15; original. Documented events include creation, approval, denial and expiry; tenant events come through Access Reviews. ^f1
- "Existing technical limitations removed the History tab" (Auditing logs, note). Same date; original. Microsoft directs customers to the two log stores for history. ^f2
- Requests expire after "four days" without approval (Workflow). Same date; original. Requests link a service ticket and specify the approved access duration. ^f3
- The exclusions include urgent restoration, data-loss prevention and security/abuse investigations; the page calls these "break glass" events (Exclusions). Same date; original. Inadvertent content exposure during platform troubleshooting and external legal demands also do not trigger requests. ^f4
- The supported-service list includes "OpenAI", Azure AI Search and Foundry Tools (Supported services). Same date; original coverage list, not a claim that every AI access route is covered. ^f5

## Views

- Microsoft says its controls and processes align with NIST 800-53 and are validated through SOC 2 audits (Exclusions). No publicly inspected procedures, sample or log-completeness result in this run. ^v1

## Summary

Azure Customer Lockbox lets designated customer approvers accept or deny covered requests for direct access to customer data. It retains the request's workflow in subscription Activity Logs or tenant Entra Audit Logs. The distinction matters operationally: a customer searching only one store can miss the other scope. The portal's removed History tab makes those log stores the documented retrieval route.

The page documents request events, rather than promising a customer-visible transcript of every engineer action. It must therefore not inherit the stronger engineer-action statement from the separate Microsoft 365 documentation. The scope also excludes some of the accesses most relevant to an incident reviewer: emergency recovery and security/abuse investigations, accidental exposure during lower-level troubleshooting, and legal demands. An absence of Lockbox requests is not evidence of an absence of provider access in those situations.

**Library inference.** To verify a provider's incident account, preserve request and decision records, join them to ticket scope and approved duration, then obtain independent technical records of actual execution, including excluded routes. The page's assurance reference is a lead for a customer-authorized auditor to request the relevant report and test details. It does not itself establish that auditors reconciled all accesses to customer-visible Lockbox history.

## Key numbers

- Unanswered request expires after four days (Workflow; ^f3). The page does not prescribe one fixed approved-access duration.

## Methods and limits

Full public guide read; no tenant, audit report, engineer-action sample or bypass test accessed.

## Reading — 2026-10-17 — codex-1 — gpt-6 (Codex)

**Provenance.** Reread Workflow and Exclusions from the official Azure page on October 17, 2026. This adds internal-approval scope to the existing logging/exclusion reading; no tenant logs or SOC report inspected.

### Additional facts

- The JIT evaluation “might also include an approval from internal Microsoft approvers” based on the rule (Workflow step 5). As read October 17, 2026; original process claim. Customer-support leads and DevOps managers are examples. This wording is conditional; it does not establish two internal people for every access. ^c1-20261017-mpa-f1
- The Exclusions section says emergency events “are rare” and generally do not require customer-data access. Same reading date; original qualitative provider characterization, with no count, period or denominator. Their exclusion from Customer Lockbox requests is not proof that all internal approvals are bypassed. ^c1-20261017-mpa-f2

### Why this addition matters

Keep internal JIT approval, customer consent and emergency exclusions separate. The general Microsoft online-services overview now has its own source note: [[Microsoft online services identity and access management]]. The existing archived full text was not overwritten.
