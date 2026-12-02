---
type: "source"
kind: "post"
title: "How Does Facebook Measure Fake Accounts?"
author: ["Schultz, Alex"]
issued: "2019-05-23"
publisher: "Facebook Newsroom (now Meta)"
link: "https://about.fb.com/news/2019/05/fake-accounts/"
tier: 2
accessed: "2026-10-19"
areas: ["Epistemics and persuasion"]
topics: ["Social bot prevalence and detection"]
found-by: "codex-2"
written-by: "gpt-6.1-sol"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# How Does Facebook Measure Fake Accounts?

**Provenance.** Original methodological explanation by Facebook's VP of Analytics, found while seeking CSER definitions. Read the full article; page also shows August 3, 2020. Historical explanation, not confirmation that every later reporting choice remained unchanged.

**Who is behind it.** Alex Schultz explains the platform's own measurements. Facebook has privileged signup/activity data and a commercial interest in audience authenticity and enforcement performance; his assurances are not independent validation.

## Facts
- Accounts actioned "does not include unsuccessful attempts" blocked before creation (How We Enforce and Measure Fake Accounts, step 1). As explained May 2019; original metric definition. ^f1
- It includes accounts disabled immediately after signup and later removals; many immediate removals never become active users. Prevalence instead concerns fakes "amongst our monthly active users" (steps 2–3). Original 2019 explanation. ^f2
- Fake-account prevalence includes "both abusive and user-misclassified accounts" (introductory limitations); a pet profile is an example. The label does not mean fully automated. Original definition. ^f3

## Views
- Schultz argues that prevalence is more informative than removal totals because simple bulk-creation attacks can inflate enforcement counts without exposing users. He also emphasizes avoiding false positives, acknowledging that some genuine users resemble spammers (balance section). No quantified error-rate audit is supplied. ^v1

## Summary
CSER's removal count is a flow through enforcement, while prevalence is a stock within an active-user population. The two need not move together. Likewise the proactive rate concerns detected removals before user reports; it is not recall against all fake accounts. Facebook describes signup signals, activity signals, user reports and probability judgments, but does not publish sufficient detail here to reproduce prevalence estimation. Its historic exclusion of precreation blocks differs from LinkedIn's reported registration-prevention category.

## Key numbers
- No contemporary prevalence or removal estimate is taken from this explainer; its contribution is the metric boundary.

## Methods and limits
Use alongside the period-specific reports. The H2 2025 Meta submission later labels a prevalence denominator DAP rather than MAU, so this historical definition cannot silently repair that document.

## 2026-10-19 — codex-2 — gpt-6 (Codex; serving variant not exposed)

**Provenance.** Refetched and read the original May 23, 2019 post for the reconciliation run. The page also displays August 3, 2020. These statements are historical; no later methodology change is inferred from their continued availability.

### Facts

- Stage 1 excludes "unsuccessful attempts to create fake accounts" prevented before creation; stage 2 explicitly includes accounts disabled at signup in accounts actioned (How We Enforce and Measure Fake Accounts, steps 1–2). Original definition as of the post. Thus 'mostly blocked at signup' must not be confused with counting every precreation block. ^f20261019c2-1
- Signup-stage disables may be "never considered active" and therefore contribute neither to MAU prevalence nor to the public MAU total (step 2). Original explanation of the different populations; a large quarterly action count is not a fake share of monthly users. ^f20261019c2-2
- Stage 3 states "If these accounts are active on the platform, we would also account for them in our prevalence metric" (step 3). Original 2019 explanation: do not define prevalence categorically as undetected-only; some actioned accounts may have been active during the measured period. ^f20261019c2-3

### Source comparison and limits

[[Fake accounts epistemic uncertainty and independent auditing - Moore 2023]] incorrectly or ambiguously says actioned totals exclude accounts blocked immediately after creation. This original detailed source instead distinguishes precreation prevention from postcreation disabling. [[PlainSite Reality Check - Facebook fake accounts 2019]] also treats noncounting of prevented creation as evidence that actioned accounts must already qualify as MAU. Preserve the differences as source-method limitations. No finding that Meta's prevalence estimate itself is accurate follows from correcting them.
