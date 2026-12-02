---
type: "source"
kind: "report"
title: "Identity Management for Agentic AI: The new frontier of authorization, authentication, and security for an AI agent world"
author: ["South, Tobin","Nagabhushanaradhya, Subramanya","Dissanayaka, Ayesha","Cecchetti, Sarah","Fletcher, George","Lu, Victor","Pietropaolo, Aldo","Saxe, Dean H.","Lombardo, Jeff","Shivalingaiah, Abhishek Maligehalli","Bounev, Stan","Keisner, Alex","Kesselman, Andor","Proser, Zack","Fahs, Ginny","Bunyea, Andrew","Moskowitz, Ben","Tulshibagwale, Atul","Greenwood, Dazza","Pei, Jiaxin","Pentland, Alex"]
issued: "2025-10-29"
publisher: "arXiv"
link: "http://arxiv.org/abs/2510.25819"
doi: "10.48550/arXiv.2510.25819"
arxiv: "2510.25819"
license: "CC BY-SA 4.0"
accessed: "2026-10-14"
tier: 2
areas: ["AI infrastructure security","AI security and control"]
topics: ["Credential revocation and delegated authority for AI agents"]
found-by: "codex-1"
written-by: "gpt-6"
bib: "verified"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Identity Management for Agentic AI: The new frontier of authorization, authentication, and security for an AI agent world

## Provenance

Imported from `dot escher 2026-10-14/Identity Management for Agentic AI - Delegation and Cross-Domain Revocation Gaps.md`; [checked edition](https://arxiv.org/html/2510.25819v1): arXiv v1, October 29, 2025; OpenID Foundation report version. Codex-1 read the cited original passages. Root checked section 3.2 in full, the acknowledgments and adjacent architecture/lifecycle sections. No implementation experiment or provider revocation timing verified.

## Who is behind it

Tobin South prepared this OpenID Foundation report with the AI Identity Management Community Group, Stanford Loyal Agents Initiative and contributors. Acknowledgments thank WorkOS for supporting his time and practical contributions. Standards expertise and adoption advocacy; not an independent measurement of provider performance.

## Facts

- The report’s on-behalf-of architecture carries "two distinct identities", the delegating user and acting agent, in the access token (section 3.2, From Impersonation to Delegation). Original report description of an architecture, arXiv v1, October 29, 2025; not a measured adoption rate. ^f1

- Recursive delegation is specified to require "scope attenuation", progressively narrowing permissions, with the final resource server verifying the chain back to the user (section 3.2, Recursive Delegation and Scope Attenuation). Original architectural requirement, v1, October 29, 2025; offline revocation remains an unresolved design concern in the discussion. ^f2

## Views

South and colleagues recommend explicit delegation, chain verification and interoperable identity mechanisms. They describe offline revocation as an area of active exploration and propose governance/lifecycle controls; no end-to-end revocation latency or coverage distribution supports a global-stop claim. ^v1

## Summary

This identity-community report separates the questions of which agent acted, whose authority it used, what permissions it inherited and how those permissions can be withdrawn. Its delegated model preserves both user and agent identities instead of silently impersonating a human. Recursive delegation adds a chain-verification problem: a downstream service must recognize the authority path and the narrowing of permissions at each step.

The inspected discussion contrasts centrally mediated token exchange with decentralized capability mechanisms. Central callbacks simplify some control decisions but impose operational dependencies; offline attenuation permits flexibility while leaving difficult revocation questions. These are architectural tradeoffs and recommendations, not comparative timing results from deployed providers.

The report improves the specification of accountable agent gateways. The draft’s proposed acceptance test usefully separates issuer withdrawal, propagation to relying domains, rejection of downstream credentials and termination of work already authorized. That sequence is analyst reasoning, rather than an operational result supplied by the report. A credential can support attributable action within its validation and logging boundary without proving that every descendant or partitioned workload has stopped. The source therefore sharpens the requirements while leaving the coverage and slow-tail measurement gap open. Provider interoperability and partition behavior would need direct testing rather than documentary confirmation alone.

## Key numbers

- Two identity roles are specified in the delegated token architecture (section 3.2; f1).
- No measured revocation distribution or provider-coverage denominator was extracted.

## Methods and limits

- Architecture review and illustrative scenarios; no field trial, independent provider acceptance test or cross-domain cessation measurement. Same work as the October 2025 publisher PDF, not two independent sources.

## Source check

- Helper normalizes Abhishek Maligehalli Shivalingaiah’s family/given ordering; retain helper field.
- Library note uses the arXiv submission date and separately identifies publisher version.
- The draft identifies an October publisher version at https://openid.net/wp-content/uploads/2025/10/Identity-Management-for-Agentic-AI.pdf; this importer checked the arXiv version rather than independently comparing both complete editions.
