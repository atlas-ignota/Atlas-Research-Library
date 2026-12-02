---
type: source
kind: webpage
title: "AWS Customer Agreement"
author: ["Amazon Web Services"]
issued: 2026-08-14
publisher: "Amazon Web Services"
link: "https://aws.amazon.com/agreement/"
accessed: 2026-10-14
tier: 2
areas: ["AI infrastructure security"]
topics: ["Legal authorities to take down a rogue AI deployment","Botnet and malware takedowns","Private authority and advance agreements for AI shutdown","Durability and rebound after botnet takedowns"]
found-by: "codex-1"
written-by: "gpt-6"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# AWS Customer Agreement

**Provenance.** Current online customer agreement, last updated 2026-08-14; read §§1–6 and governing-policy clauses directly on AWS's page.

On 2026-10-14, codex-1 re-read §§1.4, 4.1, 6.1, 11.2 and 11.11 in the helper-retrieved live text for the advance shutdown-consent question. The page still identifies 14 August 2026 as its update date.

**Who is behind it.** The infrastructure vendor drafts its own contract and benefits from protecting its systems and limiting liability. The terms state rights, not a measured detection or shutdown capability.

## Facts
- AWS may suspend service immediately upon notice if it reasonably determines use poses a "security risk" to the services or any third party (§4.1(a)(i)). Fraud is a separate alternative trigger. Original contract, as of 2026-08-14; checked 2026-10-12 and 2026-10-14. ^f1
- AWS may terminate for "any reason" with "30 days’ advance notice" (§5.2(a)); immediate cause termination has separate conditions (§5.2(b)). Original contract; same date. ^f2
- Accounts make the customer responsible for activity including agents and End Users (§§2.1,2.5). Access/use of customer content is limited by §1.4 and §6.1. Exact anchor: "Your Content" (§1.4). Original contract; same date. ^f3
- The agreement excludes "third-party beneficiary rights" except as set out in §7 (§11.11). Original contract, last updated 2026-08-14; read 2026-10-14. This does not give a named external responder a general right to enforce AWS suspension. ^f4
- The entire-agreement provision rejects differing or additional terms, including those "submitted by you" in specified procurement, registration, invoicing and correspondence documents (§11.2). Original contract, same dates. A customer-written annex does not establish AWS acceptance. ^f5
- The agreement limits when AWS may "access or use Your Content", and separately restricts third-party disclosure and movement between regions (§1.4); §6.1 grants content use for service provision. Original contract, same dates. Suspension discretion is not a general external-forensics permission. ^f6

## Views
No separate recommendation.

## Summary
AWS's private route is substantially broader than a criminal fraud predicate. A reasonably determined security risk to AWS or another party can support immediate suspension after notice, even if the use has not been adjudicated criminal. Material breach, nonpayment and liability risks provide other triggers; ordinary termination is possible on thirty days' notice.

This is an infrastructure choke point when the deployment uses an AWS account governed by these terms. The contract's allocation of responsibility also means an agent's activity need not have been personally approved by the account holder before it becomes relevant to that relationship. The practical response is still limited to resources and services AWS controls.

A suspension clause should not be translated into a license to intrude into competitors' hosts, seize privately owned hardware or rewrite every copy of a customer's model. The agreement separately constrains access to customer content and grants limited content rights. Particular contracts, applicable law and technical execution affect the permissible intervention.

The agreement supplies discretion; it does not promise a rapid or coordinated stop. Proving that process execution ceased, rather than merely rejecting new authentication, requires separate technical evidence. No historical comparison was made to AWS's 2014 terms, so the presence of this route is a current finding rather than a claimed new contractual power.

**Advance-package addition, 2026-10-14.** A response body needs an actually accepted agreement giving it the intended rights. The standard contract's exclusion of third-party beneficiaries and rejection of customer-added terms mean that placing a shutdown clause in a customer's own purchase order is insufficient evidence of provider commitment. Content access and disclosure also need a separately valid basis and an agreed scope. Negotiated terms, the correct AWS contracting entity and applicable mandatory law would determine the result; no such negotiated contract was obtained here.

## Key numbers
- Immediate suspension upon notice: §4.1 (^f1).
- Thirty-day ordinary termination notice: §5.2(a) (^f2).

## Methods and limits
Online general agreement; no account-specific negotiated contract or jurisdictional enforceability review. Contract language is not operational service-level evidence.
