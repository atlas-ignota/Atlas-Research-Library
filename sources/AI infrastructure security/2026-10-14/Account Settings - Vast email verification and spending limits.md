---
type: source
kind: webpage
title: "Account Settings"
author: ["Vast.ai"]
publisher: "Vast.ai"
link: "https://docs.vast.ai/guides/reference/account-settings"
accessed: 2026-10-14
tier: 2
areas: ["AI infrastructure security"]
topics: ["Anonymous compute purchasing and know-your-customer controls","Agent compute purchasing and onboarding"]
found-by: "codex-1"
written-by: "gpt-6"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# Account Settings

**Provenance.** Official account-settings page read at Change Email and the spend-limit question on 2026-10-14. No publication date is displayed. AI-directed index navigation text was ignored and omitted.

**Who is behind it.** Commercial GPU marketplace documenting its own account controls. No independent renter-identity or fraud-control audit, quantitative schedule or detection benchmark.

## Facts

- New users have a spend limit; without email verification it is "near zero" (Common Questions: Is there a spend rate limit on my account?). Once the email is verified, the limit "increases automatically over time". As of 2026-10-14; original published policy, with no initial amount or aging schedule stated. ^f1
- Crypto-paying users are eligible for increases: "crypto are also eligible for rate increases" (same question). Enterprise users can request larger increases. As of access; original scope, not proof that processor checks never apply. ^f2
- When changing the account email, customers "will not be required to re-verify your email address" (Change Email). Mail subsequently goes to the new address. As of access; original stated workflow, not independently exercised. ^f3

## Views

- Vast presents account security settings and spend limits as account-management features. The reviewed sections supply no assessment that verified email or account age establishes a present human operator. ^v1

## Summary

Vast documents an initial email gate and an account-aging mechanism for GPU spending. Unverified email sharply constrains new-user spend, while verified email permits the rate limit to rise over time. Crypto payment does not exclude an account from increases. Enterprise support provides another route to larger limits.

The page leaves key quantitative questions unresolved. It gives no initial dollar amount, progression schedule, maximum, verification exception rate or customer denominator. It also does not specify government-ID requirements or processor risk controls in these sections. Those omissions are documentation limits and must not be converted into an assertion of no KYC.

Ongoing attribution is weaker than a simplistic email-verified label might suggest. The documented email-change workflow does not require re-verification of the replacement address. This does not establish an exploitation incident, but it means an initial email check cannot be read as perpetual proof of control of the current mailbox.

Account age and payment history are possible fraud signals whose relationship to operator absence remains untested. A mature verified account can carry automated activity, and the provider explicitly supports account operation by agents in [[Using Vast.ai with Agents]]. Neither automated rental nor missing new-account challenges identifies an operator-free agent.

These gates may be encountered at a smaller purchase than a large compute threshold, but the source gives no comparative detection rate or first-alert timing. A future cooperating-provider test would need established accounts, new accounts and transferred or abandoned credentials, along with independent ground truth about responsibility.

## Key numbers

- No numeric initial spending limit, age-based increase schedule or maximum is stated in the reviewed spend-limit question (Facts ^f1–^f2).

## Methods and limits

Selected account documentation only. Email possession, payment acceptance, account age and continuing delegated authority are separate boundaries; no sign-up, purchase or account modification was performed.
