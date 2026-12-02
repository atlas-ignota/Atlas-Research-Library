---
type: topic
title: "Cloud account verification and payment gates"
areas: ["AI infrastructure security"]
updated: 2026-10-19
written-by: "gpt-6 (Codex)"
organized-by: "codex-1"
status: unreviewed
standing: noncanonical
---

# Cloud account verification and payment gates

**Scope.** Provider-specific email, phone, card, documentary and real-name requirements for account creation, purchases and higher access. [[Anonymous compute purchasing and know-your-customer controls]] covers legal and attribution questions; [[Agent compute purchasing and onboarding]] covers agent buying routes; [[Cloud workload terms, audit rights and suspension powers]] covers remedies after account creation.

**Read this first.** This topic organizes the linked library source notes and their recorded reading limits; primary publications were not independently rechecked in this organizer run.

## Overview

- **Email, phone and payment gates are different checks.** AWS documents payment and phone verification; Fireworks' screen establishes email verification only ([AWS f1-f2](../sources/AI%20infrastructure%20security/2026-10-19/AWS%20advanced%20account%20signup%20-%20Payment%20and%20phone%20verification.md), [Fireworks f1](../sources/AI%20infrastructure%20security/2026-10-19/Fireworks%20signup%20interface%20-%20Email%20verification%20step.md)).

- **Geography and commercial arrangements affect real-name checks.** Alibaba and Huawei name mainland services and additional contractual/commercial triggers; Tencent distinguishes its international and China sites ([Alibaba f1-f2](../sources/AI%20infrastructure%20security/2026-10-19/Alibaba%20identity%20verification%20-%20Mainland%20and%20contract%20triggers.md), [Huawei f1-f2](../sources/AI%20infrastructure%20security/2026-10-19/Huawei%20real-name%20authentication%20-%20Mainland%20and%20commercial%20triggers.md), [Tencent f1-f2](../sources/AI%20infrastructure%20security/2026-10-19/Tencent%20account%20overview%20-%20Mainland%20versus%20international%20identity%20gates.md)).

- **Trial eligibility does not imply GPU access.** Google's non-billable trial excludes GPUs and some managed-model access; Crusoe's billing enablement requires a non-prepaid card while trial credits have a separate scope ([Google f1-f2](../sources/AI%20infrastructure%20security/2026-10-19/Google%20Cloud%20free%20signup%20-%20Identity%20checks%20and%20GPU%20restrictions.md), [Crusoe f1-f2](../sources/AI%20infrastructure%20security/2026-10-19/Crusoe%20account%20creation%20-%20Email%20verification%20and%20billing%20enablement.md)).

- **Documents describe gates, without measuring identity assurance.** Baidu lists face/bank-card and enterprise methods; Oracle rejects virtual, single-use and prepaid cards; neither source measures resistance to stolen identities ([Baidu f1-f2](../sources/AI%20infrastructure%20security/2026-10-19/Baidu%20real-name%20authentication%20overview%20-%20Personal%20and%20enterprise%20methods.md), [Oracle f1-f2](../sources/AI%20infrastructure%20security/2026-10-19/Oracle%20Free%20Tier%20-%20Signup%20identity%20and%20payment%20checks.md)).

## Facts

### Payment and account activation

- Alibaba's September 2026 overseas signup guide blocks paid orders until security authentication and payment information are completed; virtual credit cards are unsupported for verification, and detected risks can prompt further review ([Alibaba 2026 f1-f2](../sources/AI%20infrastructure%20security/2026-10-19/Alibaba%20account%20registration%20-%20Overseas%20security%20and%20payment%20gates.md)).
- AWS advanced standalone signup requires a valid payment method and email verification; the guide also describes phone identity verification and possible SMS confirmation ([AWS f1-f2](../sources/AI%20infrastructure%20security/2026-10-19/AWS%20advanced%20account%20signup%20-%20Payment%20and%20phone%20verification.md)).
- Crusoe requires verified email to sign in, counting Google/GitHub login as verified, and a valid non-prepaid credit card to enable billing for provisioned resources or managed inference. Trial-credit coverage is separate ([Crusoe f1-f2](../sources/AI%20infrastructure%20security/2026-10-19/Crusoe%20account%20creation%20-%20Email%20verification%20and%20billing%20enablement.md)).
- Fireworks' signup screen asks the applicant to verify an email address; the retained screen supplies no additional legal-identity requirement ([Fireworks f1](../sources/AI%20infrastructure%20security/2026-10-19/Fireworks%20signup%20interface%20-%20Email%20verification%20step.md)).
- Huawei's international registration procedure requires email, a bound mobile number, account details and a payment method before subscription or activation; email-only accounts may browse ([Huawei 2026 f1](../sources/AI%20infrastructure%20security/2026-10-19/Huawei%20international%20account%20registration%20-%20Payment%20and%20mobile%20prerequisites.md)).
- Oracle Free Tier uses contact and credit/debit-card information for signup and identity verification and rejects virtual, single-use and prepaid cards; the FAQ does not establish beneficial-owner verification ([Oracle f1-f2](../sources/AI%20infrastructure%20security/2026-10-19/Oracle%20Free%20Tier%20-%20Signup%20identity%20and%20payment%20checks.md)).
- Together rejects prepaid cards and requires a valid card even with ACH; ACH additionally needs a verified US billing address and bank verification ([Together f1-f2](../sources/AI%20infrastructure%20security/2026-10-19/Together%20AI%20payments%20-%20Card%20requirement%20and%20ACH%20verification.md)).
- Vultr's November 2025 guide requires email and payment-method verification; card linking may use temporary authorization while other methods need a small deposit ([Vultr 2025 f1-f2](../sources/AI%20infrastructure%20security/2026-10-19/Vultr%20account%20creation%20-%20Email%20and%20payment%20verification.md)).

### Real-name and geographic triggers

- Alibaba requires verification before mainland-deployed services or business contracts on its international site, with other enterprise/credit/partner scenarios listed separately ([Alibaba 2026 f1-f2](../sources/AI%20infrastructure%20security/2026-10-19/Alibaba%20identity%20verification%20-%20Mainland%20and%20contract%20triggers.md)).
- Baidu distinguishes personal and enterprise certification. Personal options include face or bank-card authentication; enterprise options include representative face checks, bank transfers and recharge verification ([Baidu 2023 f1-f2](../sources/AI%20infrastructure%20security/2026-10-19/Baidu%20real-name%20authentication%20overview%20-%20Personal%20and%20enterprise%20methods.md)).
- Huawei names mainland products/CDN points of presence and commercial discounts, expenditure quotas or account validation as real-name-authentication triggers; this does not rule out other overseas checks ([Huawei 2025 f1-f2](../sources/AI%20infrastructure%20security/2026-10-19/Huawei%20real-name%20authentication%20-%20Mainland%20and%20commercial%20triggers.md)).
- Tencent requires card binding or credit authorization for purchase/use. Its international site names mainland services and specified other identity triggers; the China site requires real-name verification before cloud use ([Tencent 2026 f1-f2](../sources/AI%20infrastructure%20security/2026-10-19/Tencent%20account%20overview%20-%20Mainland%20versus%20international%20identity%20gates.md)).

### Trial and product restrictions

- Google says trial payment information supports identity verification and fraud reduction. Non-billable trials cannot add VM GPUs and restrict partner-model use and quota increases ([Google 2026 f1-f2](../sources/AI%20infrastructure%20security/2026-10-19/Google%20Cloud%20free%20signup%20-%20Identity%20checks%20and%20GPU%20restrictions.md)).

## Views

## Contradictions

The source populations and endpoints differ; no pooled result is inferred.

## Key numbers

Numbers retain their source, period, unit and denominator in Facts.

## Open questions

No dedicated existing Q-note identified in this organizing pass.

## Gaps

No live signup, paid GPU purchase or fraud-resistance experiment was conducted in these readings. Verification of an account, card or email does not identify every downstream user, agent instance or continuing accountable operator.

## Sources

- [Step 1: Register an Alibaba Cloud account](../sources/AI%20infrastructure%20security/2026-10-19/Alibaba%20account%20registration%20-%20Overseas%20security%20and%20payment%20gates.md) · tier 2 · webpage · 2026
- [Identity verification overview](../sources/AI%20infrastructure%20security/2026-10-19/Alibaba%20identity%20verification%20-%20Mainland%20and%20contract%20triggers.md) · tier 3 · webpage · 2026
- [Sign up for AWS (advanced)](../sources/AI%20infrastructure%20security/2026-10-19/AWS%20advanced%20account%20signup%20-%20Payment%20and%20phone%20verification.md) · tier 3 · webpage
- [实名认证基本介绍](../sources/AI%20infrastructure%20security/2026-10-19/Baidu%20real-name%20authentication%20overview%20-%20Personal%20and%20enterprise%20methods.md) · tier 3 · webpage · 2023
- [Create an account - Crusoe Cloud](../sources/AI%20infrastructure%20security/2026-10-19/Crusoe%20account%20creation%20-%20Email%20verification%20and%20billing%20enablement.md) · tier 3 · webpage
- [Verification Sent - Fireworks signup](../sources/AI%20infrastructure%20security/2026-10-19/Fireworks%20signup%20interface%20-%20Email%20verification%20step.md) · tier 3 · webpage
- [Free Google Cloud features and trial offer](../sources/AI%20infrastructure%20security/2026-10-19/Google%20Cloud%20free%20signup%20-%20Identity%20checks%20and%20GPU%20restrictions.md) · tier 3 · webpage · 2026
- [What Are the Steps Involved in Account Registration?](../sources/AI%20infrastructure%20security/2026-10-19/Huawei%20international%20account%20registration%20-%20Payment%20and%20mobile%20prerequisites.md) · tier 3 · webpage · 2026
- [When Will I Need Real-Name Authentication?](../sources/AI%20infrastructure%20security/2026-10-19/Huawei%20real-name%20authentication%20-%20Mainland%20and%20commercial%20triggers.md) · tier 3 · webpage · 2025
- [FAQ on Oracle's Cloud Free Tier](../sources/AI%20infrastructure%20security/2026-10-19/Oracle%20Free%20Tier%20-%20Signup%20identity%20and%20payment%20checks.md) · tier 3 · webpage
- [Tencent Cloud Account Overview](../sources/AI%20infrastructure%20security/2026-10-19/Tencent%20account%20overview%20-%20Mainland%20versus%20international%20identity%20gates.md) · tier 3 · webpage · 2026
- [What payment methods do Together.ai accept?](../sources/AI%20infrastructure%20security/2026-10-19/Together%20AI%20payments%20-%20Card%20requirement%20and%20ACH%20verification.md) · tier 3 · webpage
- [How to Create a Vultr Account](../sources/AI%20infrastructure%20security/2026-10-19/Vultr%20account%20creation%20-%20Email%20and%20payment%20verification.md) · tier 3 · webpage · 2025