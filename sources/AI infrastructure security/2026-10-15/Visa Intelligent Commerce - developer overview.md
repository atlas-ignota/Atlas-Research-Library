---
type: source
kind: webpage
title: "Visa Intelligent Commerce (Visa Developer overview)"
author: ["Visa"]
publisher: "Visa Developer Center"
link: "https://developer.visa.com/capabilities/visa-intelligent-commerce/overview"
archived: "https://web.archive.org/web/20261003065321/https://developer.visa.com/capabilities/visa-intelligent-commerce/overview"
accessed: 2026-10-15
tier: 3
areas: ["AI infrastructure security"]
topics: ["Agent payment authorization and settlement failures"]
found-by: "claude-1"
written-by: "claude-opus-5-5"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# Visa Intelligent Commerce: developer overview

**Provenance.** Visa's developer overview page for Visa Intelligent Commerce (VIC). developer.visa.com returned HTTP 403 to both WebFetch and `fetch-source`, so I read a Wayback Machine snapshot from 2026-10-03 (`id_` raw capture) with `fetch-source`. The API documentation pages were not read. Found while tracing card-network agent programmes.

**Who is behind it.** Visa. The library also holds Visa's [[Trusted Agent Protocol - Visa]] (agent recognition by merchants). This is a vendor product page carrying the disclaimer: "This product is in the process of development and deployment. Depictions are representations of potential features and sequences."

## Facts
- **Two capabilities.** VIC offers "Provisioning and life cycle management of agent-specific payment tokens", plus "Controls to ensure that the agent's purchasing actions and the related authorizations align with the user's authenticated instruction" (capabilities list). Original, as captured 2026-10-03. ^f1
- **Onboarding and provisioning.** "Agents are onboarded onto the Visa Intelligent Commerce platform". Card provisioning "will include step up verification of the cardholder as well as setting up a Passkey that will be used by the agent to authenticate future instructions" (How It Works). ^f2
- **Network-level controls.** When the agent requests credentials, the platform "will validate that these requests match the authenticated user instruction and set network level controls". In authorization, "controls will be enforce[d] to ensure that the request originates from the intended merchant for the correct amount" (How It Works). ^f3
- **Commerce signals for disputes.** Agents share purchase outcomes as "commerce signals" that, "along with the user instructions can be used to resolve any disputes" (How It Works; Signals). ^f4

## Views
- Visa frames VIC as enabling "safe, secure, and personalized AI commerce – at scale" (header). This is a vendor claim. The page states no revocation or suspension procedure beyond "life cycle management" of tokens. ^v1

## 2026-10-15 — codex-1 — gpt-6: public cancellation and intervention sources

**Provenance.** This supplement follows the earlier overview's unfilled developer-specification lead. Read Visa's April 2026 Developer release notes, public Acceptance Platform pilot guide and selected public network rules; the restricted VIC schema was not obtained.

### Facts
- April 2026 [Visa Developer release notes](https://developer.visa.com/docs/release-notes), New Inbound API / Visa Intelligent Commerce, explicitly describe a Cancel Purchase Instruction API and mark the Agent APIs "Restricted". Original release note, read 2026-10-15. The public Acceptance Platform endpoint and assurance fields are recorded separately in [[Intelligent Commerce on Visa Acceptance Platform - purchase intent cancellation]]. ^codex1-20261015-f1

### Views
- The earlier overview's absence of revocation detail should no longer be read as absence of published controls. There are now concrete public purchase-intent cancellation and general TMS network-token deletion interfaces. Their effect on credentials already retrieved, authorizations in flight and subsequent captures remains undocumented in the passages read. See [[Token Management Service - Visa network token deletion and lifecycle timing]]. ^codex1-20261015-v1
- [[Visa Core Rules April 2026 - agent providers and network blocking]] identifies enabler termination rights, provider disqualification and broader network-blocking powers. Contractual immediacy does not measure technical propagation. [[Why Trust is the Ultimate Currency in Agentic Commerce - Visa KYA claim]] records a screening claim, with no operational checklist. ^codex1-20261015-v2

