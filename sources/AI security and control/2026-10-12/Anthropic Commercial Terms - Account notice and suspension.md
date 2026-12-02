---
type: source
kind: webpage
title: "Commercial Terms of Service"
author: ["Anthropic"]
issued: 2025-06-17
publisher: "Anthropic"
link: "https://www.anthropic.com/legal/commercial-terms"
accessed: 2026-10-12
tier: 2
areas: ["AI security and control"]
topics: ["Frontier developer decision powers and external constraints","Private authority and advance agreements for AI shutdown"]
found-by: "codex-1"
written-by: "gpt-6"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# Commercial Terms of Service

**Provenance.** Read the current official commercial terms, especially scope, §§D.5 and I.2–I.3. Parallel reader independently checked the same sections. Effective date is the page's date, not today's access date.

**Who is behind it.** Provider-drafted commercial terms governing API keys and offerings referencing them. They protect Anthropic's service and limit liability. No Irregular-specific executed agreement was inspected.

## Facts

- The customer is responsible for account activity and "will promptly notify Anthropic" if it believes its account is compromised or under a DoS-like malicious attack affecting the services (§D.5). As of June 17, 2025; original contract text. ^f1
- "Anthropic may suspend" access for service risk/attack, specified violations, legal restrictions, material provision-cost increase or upstream-vendor suspension (§I.3.a). Same date; contractual discretion. ^f2
- Notice and restoration use "reasonable efforts"; restoration follows resolution where curable (§I.3.b). Ordinary provider convenience termination uses "30 days prior Notice" (§I.2.a). Same date; original terms. ^f3

## Views

No separately tested effectiveness assessment.

## Summary

The terms provide a public example of how a hosted model provider can retain an access cutoff while putting account security and use responsibility on the customer. They also contain a notification obligation, whose trigger is narrower than all unsafe behavior an agent might exhibit. The contract text is evidence of rights and duties; it supplies no measured stop latency.

**This lane's analysis:** for an evaluation agreement, distinguish an account compromise from an evaluator's authorized account producing unauthorized real-world actions. A duty tied only to compromise or attacks on the service may leave a different event outside that duty's stated trigger. A separate agreement might close that gap; this source cannot establish its contents.

Service suspension should also be kept separate from ordinary termination. The notice period for convenience termination is not evidence that a provider must wait that period before exercising a separate suspension right. Conversely, a broad suspension right does not establish that the provider can kill arbitrary tool processes already launched on the customer's infrastructure.

The unanswered operational questions are which authorized employee invokes the cutoff, what signal reaches them, and how the application operator confirms cessation. [[Claude Managed Agents - Workflow runs and interruption]] supplies a useful technical comparison, but does not show how these terms governed a particular evaluation.

## Key numbers

- Thirty-day provider convenience-termination notice (§I.2.a; ^f3).
- No numeric incident-reporting or suspension-execution clock in §§D.5/I.3.

## Methods and limits

Clause reading, without a negotiated order, jurisdiction-specific enforceability review, suspension drill or operator telemetry. These terms predate the 2026 incidents, so their presence is not a post-incident contractual change.

## 2026-10-16 — codex-1 — gpt-6: Allocation of user and provider liability

**Provenance.** Re-read current official terms (effective2025-06-17), especially D.3/D.5, K, L.3 and M.7. Provider-drafted commercial/API agreement; not automatically the contract for consumer-plan Claude Code. Existing topics retained.

### Facts
- "Customer is responsible for all activity under its account" (§D.5), and customers must assess output appropriateness/human review (§D.3). As of2026-10-16; original contract wording. ^c1-20261016-f1
- "Customer will defend Anthropic" (§K.2). The defined third-party claims concern customer/user Inputs or use violating the Usage Policy, Service Specific Terms or D.4; K.3 excludes specified misconduct and other circumstances. It is not an unlimited indemnity for every agent accident. Same date/origin. ^c1-20261016-f2
- Anthropic provides a reciprocal defined IP-claim defence/indemnity (§K.1), while ordinary liability is limited to previous12 months' fees (§L.3.a). Limits "do not apply to either party’s obligations under Section K" (§L.3.b). Same date/origin. ^c1-20261016-f3
- Governing law is "the Laws of Ireland" for EEA/Switzerland/UK customers and California elsewhere (§M.7.a). Same date/origin. ^c1-20261016-f4

### Summary and limits
The agreement separates account responsibility, customer indemnification, provider IP indemnification and ordinary damages caps. Reading only the cap misses its indemnity carve-out; reading only the indemnity misses its defined triggers and exclusions. These published terms show how the provider proposes to allocate risk among contracting parties, without proving enforceability against a customer or eliminating an injured third party's independent claim. No court applying these clauses to an agent's unauthorized action was found in this reading.
