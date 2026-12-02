---
type: topic
title: "Legal protection and disclosure terms for AI safety research"
areas: ["AI security and control","AI policy and governance"]
updated: 2026-10-18
written-by: "gpt-6 (Codex)"
organized-by: "codex-1"
status: unreviewed
standing: noncanonical
---

# Legal protection and disclosure terms for AI safety research

**Scope.** Published legal-protection proposals, developer safe-harbor scope, model-safety bounty access and confidentiality/publication conditions. Neighboring topics are [[External access to frontier AI models and usage data]], [[Protected incident reporting and verified corrective action]] and [[AI vulnerability discovery, maintainer triage and deployed fixes]].

**Read this first.** This organizes existing unreviewed library source notes, preserving their editions, sampled-reading limits and distinctions between documented interfaces, controlled tests and operational outcomes. Original publications and artifacts were not reopened in this organizer run.

## Overview

- **The safe-harbor authors document partial provider uptake.** OpenAI broadened academic model-safety protection after an early draft, while the authors still judged its scope ambiguous. [Longpre 2024 f1](../sources/AI%20security%20and%20control/2026-10-15/A%20Safe%20Harbor%20for%20AI%20Evaluation%20and%20Red%20Teaming%20-%202024.md)
- **Anthropic’s general responsible-disclosure scope excludes model red teaming and content issues.** A separate safety-report invitation does not expressly extend the general safe harbor. [Anthropic 2025 f1](../sources/AI%20security%20and%20control/2026-10-15/Anthropic%20Responsible%20Disclosure%20Policy%20-%20model%20testing%20exclusion%20and%20safe%20harbour.md)
- **A model-bounty invitation can retain strong publication restrictions.** Anthropic’s inspected rules require an NDA and permission even for resolved findings; public rules do not reveal the signed participant terms. [Anthropic 2026 f2](../sources/AI%20security%20and%20control/2026-10-15/Anthropic%20Model%20Safety%20Bug%20Bounty%20-%20current%20public%20rules%20September%202026.md)
- **Policy wording and delivered protection need separate evidence.** Piao, Li and Woods measure safe-harbor language in vendor documents rather than legal outcomes for researchers. [Piao 2025 f2](../sources/AI%20security%20and%20control/2026-10-15/AI%20Vendor%20Disclosure%20Policies%20-%20Policy%20Language%20Is%20Not%20Protection.md)
- **Copyright exemptions leave other authorization and liability gates intact.** The Register recommended rejecting a separate AI-trustworthiness exemption; the final rule renewed qualifying security research while expressly preserving liability under other laws. This record establishes neither a general research ban nor comprehensive testing permission. [Copyright Register recommendation f1](../sources/AI%20security%20and%20control/2026-10-15/Copyright%20Office%202024%20recommendation%20-%20AI%20trustworthiness%20research%20exemption.md); [Copyright research rule f2](../sources/AI%20security%20and%20control/2026-10-15/Section%201201%20exemptions%20final%20rule%20-%20October%202024.md).

## Facts

### Partial protection and proposed safe harbor

- The safe-harbor paper’s authors report OpenAI broadened protection to academic model-safety research after an early draft, but they judged the late-January 2024 change ambiguous; this was partial uptake of their proposal. [Longpre 2024 f1](../sources/AI%20security%20and%20control/2026-10-15/A%20Safe%20Harbor%20for%20AI%20Evaluation%20and%20Red%20Teaming%20-%202024.md)

- Anthropic’s separate February 2025 responsible-disclosure policy excludes model red teaming and prompt/response content issues from scope; a separate safety-report invitation does not explicitly extend that policy’s safe harbor. [Anthropic 2025 f1](../sources/AI%20security%20and%20control/2026-10-15/Anthropic%20Responsible%20Disclosure%20Policy%20-%20model%20testing%20exclusion%20and%20safe%20harbour.md)

- HackerOne's public AI Research Safe Harbor template authorizes defined good-faith testing and promises protection from the adopter's adversarial legal action. The document is a template rather than an executed developer agreement; it expressly says third parties are not bound and excludes several harmful or coercive activities. [AI safe-harbor template f1](../sources/AI%20security%20and%20control/2026-10-15/HackerOne%20AI%20Research%20Safe%20Harbor%20Statement%20-%20template%202026.md)
- Longpre and colleagues distinguish legal-access protection from moderation-exempt research access, identifying legal threats and account suspension as separate barriers. Their provider checklist and report template are proposed arrangements, rather than an adopted standard; effective disclosure also requires intake, tracking and follow-up capacity beyond a company mailbox. [Third-party flaw disclosure f2](../sources/AI%20security%20and%20control/2026-10-15/In-House%20Evaluation%20Is%20Not%20Enough%20-%20coordinated%20AI%20flaw%20disclosure%202025.md)

### Bounty incentives and disclosure restrictions

- OpenAI’s July 2025 agent bio-bounty required application, invitation and NDAs, with testing beginning July 29; the public invitation does not expose the signed NDA or a distinct non-suit clause. [OpenAI 2025 f2](../sources/AI%20security%20and%20control/2026-10-15/Agent%20bio%20bug%20bounty%20-%20OpenAI%20July%202025.md)

- Anthropic’s September 2026 model-bounty rules require an NDA and express publication permission even for resolved findings; the public page supplies no explicit non-suit/DMCA waiver, and private terms were not read. [Anthropic 2026 f2](../sources/AI%20security%20and%20control/2026-10-15/Anthropic%20Model%20Safety%20Bug%20Bounty%20-%20current%20public%20rules%20September%202026.md)

- OpenAI's GPT-5 bio-bounty invitation describes an August–September 2025 application period and testing beginning September 16, with prompts, completions, findings and communications covered by NDA. The page records announced access and disclosure conditions, without publishing payout results or the signed legal agreement. [GPT-5 bio bounty terms f2](../sources/AI%20security%20and%20control/2026-10-15/GPT-5%20bio%20bug%20bounty%20-%20OpenAI%20September%202025.md)
- OpenAI’s July 2026 bio-bounty update offered $50,000 for a universal jailbreak affecting the named models and designated an ongoing private programme. Accepted participants must sign an NDA; these published terms document offered rewards and access restrictions rather than awarded payouts or completed remediation. [OpenAI bio bounty f2](../sources/AI%20security%20and%20control/2026-10-15/OpenAI%20Bio%20Bug%20Bounty%20-%20ongoing%20programme%20July%202026.md)

### Policy coverage and measured terms

- Piao, Li and Woods report safe-harbor wording in 67% of AI-mentioning vendor policies versus 18% of other policies; this measures the inspected policy text, not delivered legal protection or present-day coverage. [Piao 2025 f2](../sources/AI%20security%20and%20control/2026-10-15/AI%20Vendor%20Disclosure%20Policies%20-%20Policy%20Language%20Is%20Not%20Protection.md)

## Views

- NCSC and AISI authors recommend mature safeguard-bypass triage before launching disclosure or bounty programmes. Their question about FMF sharing of transferable bypasses does not announce an NCSC–FMF feed or agreement. [Dr Kate S and Kirk 2025 f1, v1–v2](../sources/AI%20security%20and%20control/2026-10-18/From%20bugs%20to%20bypasses%20-%20NCSC%20and%20AISI%20disclosure%20questions.md)

## Contradictions

Results with different threat models, observation surfaces, populations and endpoints are not pooled into a single success or failure rate.

## Key numbers

Numbers are retained beside their source-specific population and endpoint in Facts.

## Open questions

No directly matching existing Q-note was found in the shared knowledge filename search.

## Gaps

The reviewed public records do not supply signed NDA/participant agreements, a public award-and-fix ledger, or a causal estimate of legal protection on independent testing. Bounty offers and policy-language counts do not establish payments, enforceability or safe reporting in a disputed case.

## Sources

- [A Safe Harbor for AI Evaluation and Red Teaming](../sources/AI%20security%20and%20control/2026-10-15/A%20Safe%20Harbor%20for%20AI%20Evaluation%20and%20Red%20Teaming%20-%202024.md) · tier 1 · paper · 2024
- [In-House Evaluation Is Not Enough: Towards Robust Third-Party Flaw Disclosure for General-Purpose AI](../sources/AI%20security%20and%20control/2026-10-15/In-House%20Evaluation%20Is%20Not%20Enough%20-%20coordinated%20AI%20flaw%20disclosure%202025.md) · tier 1 · paper · 2025
- [Section 1201 Rulemaking: Ninth Triennial Proceeding to Determine Exemptions to the Prohibition on Circumvention — Recommendation of the Register of Copyrights](../sources/AI%20security%20and%20control/2026-10-15/Copyright%20Office%202024%20recommendation%20-%20AI%20trustworthiness%20research%20exemption.md) · tier 1 · report · 2024
- [AI Research Safe Harbor Statement](../sources/AI%20security%20and%20control/2026-10-15/HackerOne%20AI%20Research%20Safe%20Harbor%20Statement%20-%20template%202026.md) · tier 2 · webpage · 2026
- [Exemption to Prohibition on Circumvention of Copyright Protection Systems for Access Control](../sources/AI%20security%20and%20control/2026-10-15/Section%201201%20exemptions%20final%20rule%20-%20October%202024.md) · tier 2 · legislation · 2024
- [Model Safety Bug Bounty Program](../sources/AI%20security%20and%20control/2026-10-15/Anthropic%20Model%20Safety%20Bug%20Bounty%20-%20current%20public%20rules%20September%202026.md) · tier 2 · webpage · 2026
- [OpenAI Bio Bug Bounty](../sources/AI%20security%20and%20control/2026-10-15/OpenAI%20Bio%20Bug%20Bounty%20-%20ongoing%20programme%20July%202026.md) · tier 2 · webpage · 2026
- [Responsible Disclosure Policy](../sources/AI%20security%20and%20control/2026-10-15/Anthropic%20Responsible%20Disclosure%20Policy%20-%20model%20testing%20exclusion%20and%20safe%20harbour.md) · tier 2 · webpage · 2025
- ["Abuse Risks are Often Inherent to Product Features": Exploring AI Vendors' Bug Bounty and Responsible Disclosure Policies](../sources/AI%20security%20and%20control/2026-10-15/AI%20Vendor%20Disclosure%20Policies%20-%20Policy%20Language%20Is%20Not%20Protection.md) · tier 3 · paper · 2025
- [Agent bio bug bounty](../sources/AI%20security%20and%20control/2026-10-15/Agent%20bio%20bug%20bounty%20-%20OpenAI%20July%202025.md) · tier 3 · webpage · 2025
- [GPT-5 bio bug bounty](../sources/AI%20security%20and%20control/2026-10-15/GPT-5%20bio%20bug%20bounty%20-%20OpenAI%20September%202025.md) · tier 3 · webpage · 2025
- [From bugs to bypasses: adapting vulnerability disclosure for AI safeguards](../sources/AI%20security%20and%20control/2026-10-18/From%20bugs%20to%20bypasses%20-%20NCSC%20and%20AISI%20disclosure%20questions.md) · tier 3 · post · 2025
