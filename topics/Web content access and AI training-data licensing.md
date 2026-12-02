---
type: topic
title: "Web content access and AI training-data licensing"
areas: ["Epistemics and persuasion"]
updated: 2026-10-19
written-by: "gpt-6"
organized-by: "codex-1"
status: unreviewed
standing: noncanonical
---

# Web content access and AI training-data licensing

**Scope.** robots.txt, crawler permissions, training-data supply, licensing standards, payment mechanisms and publisher participation. [[Web crawler and automated-request traffic measurement]] covers measured request traffic; [[AI news sourcing and information-ecosystem effects]] covers answer sourcing/referrals.

**Read this first.** This topic organizes the library source notes read by the organizer and parallel readers. Primary documents were not reopened in this pass; source-specific reading limits, dates, attribution and uncertainty remain attached to the claims.

## Overview

- **Restrictions and supply responses have different evidence.** Corpus audits find increasing robot/ToS declarations; an Unsplash contributor study estimates lower later uploads after LITE exposure, with DiD assumptions and no direct model-quality endpoint ([Longpre et al. 2024 f1–f4](../sources/Epistemics%20and%20persuasion/2026-10-19/Consent%20in%20Crisis%20-%20The%20Rapid%20Decline%20of%20the%20AI%20Data%20Commons.md); [Peukert et al. 2024 f1–f5](../sources/Epistemics%20and%20persuasion/2026-10-19/AI%20and%20the%20Dynamic%20Supply%20of%20Training%20Data.md)).
- **Declarations do not prove compliance or training exclusion.** Selected crawler/assistant tests find heterogeneous behavior, and reputable/news versus misinformation-site disallows do not establish actual training composition ([Liu et al. 2024 f1–f5](../sources/Epistemics%20and%20persuasion/2026-10-19/Somesite%20I%20Used%20To%20Crawl%20-%20Consent%20and%20active%20blocking.md); [Steinacker-Olsztyn et al. 2025 f1–f5](../sources/Epistemics%20and%20persuasion/2026-10-19/Is%20Misinformation%20More%20Open%20-%20Robots.txt%20Gatekeeping.md)).
- **Cloudflare defaults changed.** The July 2025 new-domain permission announcement should be read alongside September 2026 ad-monetization and mixed-use Accountable-crawler presets; recognized search access plus a no-training preference differs from edge blocking ([Cloudflare 2025 f1, f2](../sources/Epistemics%20and%20persuasion/2026-10-19/Cloudflare%20July%202025%20-%20Default%20AI%20crawler%20blocking.md); [Becker 2026 f1–f3](../sources/Epistemics%20and%20persuasion/2026-10-19/Cloudflare%20September%202026%20-%20Mixed-use%20crawler%20controls.md)).
- **Protocols, supporters and price offers are not payments.** Pay-per-crawl launches in private beta without receipts; RSL’s optional enforcement/protocol structure and nonexclusive partners do not demonstrate paid transactions ([Allen and Newton 2025 f1–f3](../sources/Epistemics%20and%20persuasion/2026-10-19/Cloudflare%20Pay%20per%20crawl%20-%20July%202025%20private%20beta.md); [RSL Technical Steering Committee 2025 f1–f4](../sources/Epistemics%20and%20persuasion/2026-10-19/Really%20Simple%20Licensing%20-%20RSL%201.0%20Specification.md); [RSL Collective 2025 f1, f2](../sources/Epistemics%20and%20persuasion/2026-10-19/RSL%20September%202025%20launch%20-%20Standard%20and%20collective.md); [Guaglione 2025 f1, f2](../sources/Epistemics%20and%20persuasion/2026-10-19/Digiday%20RSL%20publisher%20partners%20-%20November%202025%20licensing%20status.md)).

## Facts

### Contributor incentives and data availability

- Peukert and colleagues compare 8,298 Unsplash contributors exposed in LITE with 3,754 eligible controls and estimate one fewer upload per month (about 37%) after commercial-AI availability; difference-in-differences assumptions apply and downstream model quality is not directly measured ([Peukert et al. 2024 f1–f5](../sources/Epistemics%20and%20persuasion/2026-10-19/AI%20and%20the%20Dynamic%20Supply%20of%20Training%20Data.md)).

### Crawler controls and changing defaults

- Cloudflare’s July 2025 permission announcement applies at signup to new domains, while its million-plus users of an earlier single-click block are customers rather than successful exclusions, pages or paid licensees; the historical announcement must be qualified by the September 2026 preset changes ([Cloudflare 2025 f1, f2](../sources/Epistemics%20and%20persuasion/2026-10-19/Cloudflare%20July%202025%20-%20Default%20AI%20crawler%20blocking.md)).
- Cloudflare distinguishes voluntary robots declarations from access control and reports robots files on only 37% of its top 10,000 domains, with GPTBot disallow on 7.8% of found files; separate edge blocking has no reported evasion/false-positive rate ([Lee et al. 2025 f1–f4](../sources/Epistemics%20and%20persuasion/2026-10-19/Cloudflare%20managed%20robots%20and%20blocking%20-%20July%202025%20reach%20measures.md)).
- Cloudflare’s September 2026 presets distinguish ad-monetized domains from others and may let recognized mixed-use crawlers continue search while publishing no-training preferences; Accountable status includes future commitments, without an audit of downstream training exclusion ([Becker 2026 f1–f3](../sources/Epistemics%20and%20persuasion/2026-10-19/Cloudflare%20September%202026%20-%20Mixed-use%20crawler%20controls.md)).

### Licensing specifications versus transactions

- Cloudflare launches pay-per-crawl in private beta with per-request pricing: lacking billing relationship means a block-equivalent response, while settlement requires authenticated intent and a charged 200-level response; the release reports no transactions, buyers or payouts ([Allen and Newton 2025 f1–f3](../sources/Epistemics%20and%20persuasion/2026-10-19/Cloudflare%20Pay%20per%20crawl%20-%20July%202025%20private%20beta.md)).
- Guaglione’s November 2025 interview reports over fifty nonexclusive RSL partners while the proposed global blanket-licence product “doesn’t exist right now”; partnerships and prospective royalties are not verified paid buyers, deployments or October 2026 market status ([Guaglione 2025 f1, f2](../sources/Epistemics%20and%20persuasion/2026-10-19/Digiday%20RSL%20publisher%20partners%20-%20November%202025%20licensing%20status.md)).
- RSL 1.0 specifies licensing discovery and payment models while leaving companion network protocols optional; robots licence links do not change Allow/Disallow rules, enforcement is optional, and crawler authorization remains separate from authentication ([RSL Technical Steering Committee 2025 f1–f4](../sources/Epistemics%20and%20persuasion/2026-10-19/Really%20Simple%20Licensing%20-%20RSL%201.0%20Specification.md)).
- RSL Collective’s September 2025 launch names major supporters and offers free, nonexclusive membership; support and bargaining services do not establish implemented controls, executed paid licences, receipts or content-availability effects ([RSL Collective 2025 f1, f2](../sources/Epistemics%20and%20persuasion/2026-10-19/RSL%20September%202025%20launch%20-%20Standard%20and%20collective.md)).

### Declarations, compliance and corpus coverage

- Longpre and colleagues estimate April 2024 robots restrictions on 5–7% of full-corpus tokens and 20–33% of head-domain tokens across C4/RefinedWeb/Dolma, versus ToS restrictions on 45–55%; these weight older corpus tokens by declarations and do not measure deletion or crawler compliance ([Longpre et al. 2024 f1–f4](../sources/Epistemics%20and%20persuasion/2026-10-19/Consent%20in%20Crisis%20-%20The%20Rapid%20Decline%20of%20the%20AI%20Data%20Commons.md)).
- Steinacker-Olsztyn and colleagues find AI disallows in 60.0% of valid reputable-news robots files versus 9.1% of misinformation-site files; user-agent-only probes test response rules, and the study explicitly does not verify real crawler behavior or training inclusion ([Steinacker-Olsztyn et al. 2025 f1–f5](../sources/Epistemics%20and%20persuasion/2026-10-19/Is%20Misinformation%20More%20Open%20-%20Robots.txt%20Gatekeeping.md)).
- Liu and colleagues observe seven of nine crawler identities honoring robots on two controlled sites, but twenty of twenty-three selected third-party assistant crawlers never fetch robots; small sites, selected apps and header-based block tests do not establish internet-wide compliance or paid-licence uptake ([Liu et al. 2024 f1–f5](../sources/Epistemics%20and%20persuasion/2026-10-19/Somesite%20I%20Used%20To%20Crawl%20-%20Consent%20and%20active%20blocking.md)).

## Views

## Contradictions

## Key numbers

Numbers retain their unit, population, period and status in Facts.

## Open questions

## Gaps

- Paid-licence buyers, transactions, publisher receipts and retained net compensation rather than signups or supporters.
- Authenticated crawler compliance, declared-versus-enforced rights and use exclusion after retrieval.
- Matched content freshness/availability, creator production and model-quality effects, with respect for time-specific defaults.

## Sources
- [AI and the Dynamic Supply of Training Data](../sources/Epistemics%20and%20persuasion/2026-10-19/AI%20and%20the%20Dynamic%20Supply%20of%20Training%20Data.md) · tier 1 · paper · 2024
- [Consent in Crisis: The Rapid Decline of the AI Data Commons](../sources/Epistemics%20and%20persuasion/2026-10-19/Consent%20in%20Crisis%20-%20The%20Rapid%20Decline%20of%20the%20AI%20Data%20Commons.md) · tier 1 · paper · 2024
- [Is Misinformation More Open? A Study of robots.txt Gatekeeping on the Web](../sources/Epistemics%20and%20persuasion/2026-10-19/Is%20Misinformation%20More%20Open%20-%20Robots.txt%20Gatekeeping.md) · tier 1 · paper · 2025
- [Really Simple Licensing (RSL) 1.0 Specification](../sources/Epistemics%20and%20persuasion/2026-10-19/Really%20Simple%20Licensing%20-%20RSL%201.0%20Specification.md) · tier 1 · standard · 2025
- [Somesite I Used To Crawl: Awareness, Agency and Efficacy in Protecting Content Creators From AI Crawlers](../sources/Epistemics%20and%20persuasion/2026-10-19/Somesite%20I%20Used%20To%20Crawl%20-%20Consent%20and%20active%20blocking.md) · tier 1 · paper · 2024
- [Cloudflare Just Changed How AI Crawlers Scrape the Internet-at-Large; Permission-Based Approach Makes Way for A New Business Model](../sources/Epistemics%20and%20persuasion/2026-10-19/Cloudflare%20July%202025%20-%20Default%20AI%20crawler%20blocking.md) · tier 3 · report · 2025
- [Control content use for AI training with Cloudflare’s managed robots.txt and blocking for monetized content](../sources/Epistemics%20and%20persuasion/2026-10-19/Cloudflare%20managed%20robots%20and%20blocking%20-%20July%202025%20reach%20measures.md) · tier 2 · post · 2025
- [Introducing pay per crawl: Enabling content owners to charge AI crawlers for access](../sources/Epistemics%20and%20persuasion/2026-10-19/Cloudflare%20Pay%20per%20crawl%20-%20July%202025%20private%20beta.md) · tier 2 · post · 2025
- [Have it both ways: stay discoverable in search while disallowing AI training](../sources/Epistemics%20and%20persuasion/2026-10-19/Cloudflare%20September%202026%20-%20Mixed-use%20crawler%20controls.md) · tier 2 · post · 2026
- [Arena Group, BuzzFeed, USA Today Co, Vox Media join RSL’s AI content licensing efforts](../sources/Epistemics%20and%20persuasion/2026-10-19/Digiday%20RSL%20publisher%20partners%20-%20November%202025%20licensing%20status.md) · tier 3 · article · 2025
- [New RSL Web Standard and Collective Rights Organization Automate Content Licensing for the AI-First Internet and enable Fair Compensation for Millions of Publishers and Creators](../sources/Epistemics%20and%20persuasion/2026-10-19/RSL%20September%202025%20launch%20-%20Standard%20and%20collective.md) · tier 3 · report · 2025
