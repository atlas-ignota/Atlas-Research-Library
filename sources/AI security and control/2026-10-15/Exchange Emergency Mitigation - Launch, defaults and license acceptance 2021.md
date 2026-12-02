---
type: source
kind: post
title: "New security feature in September 2021 Cumulative Update for Exchange Server"
author: ["Microsoft Exchange Server Team"]
issued: 2021-09-24
publisher: "Microsoft Community Hub"
link: "https://techcommunity.microsoft.com/blog/exchange/new-security-feature-in-september-2021-cumulative-update-for-exchange-server/2783155"
accessed: 2026-10-15
tier: 1
areas: ["AI security and control"]
topics: ["Emergency provider interventions and customer authorization"]
found-by: "codex-2"
written-by: "gpt-6"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# New security feature in September 2021 Cumulative Update for Exchange Server

**Provenance.** Original Exchange Team launch article. The helper's rendered text contained only its title; read the complete BlogPosting description embedded in the fetched page's JSON-LD instead. Page metadata dates publication September 24, 2021 and modification October 5, 2022. Found through the Exchange EM documentation. Full text: Exchange Emergency Mitigation - Launch, defaults and license acceptance 2021 - Full text.

**Who is behind it.** Microsoft engineers describe Microsoft's own remote mitigation mechanism and customers' responsibilities. This is product documentation and a defense of the design, not a legal opinion or independently measured adoption study.

## Facts
- The service installs with the September 2021-or-later CU on Mailbox servers; all applicable mitigations are "enabled by default" (Understanding Exchange Server Emergency Mitigation; Enabling and Disabling Mitigations). As of the retrieved launch article, modified 2022-10-05; original provider specification. An administrator can disable it organization-wide or per server. ^f1
- Microsoft creates signed XML mitigation packages; the installed service checks "Once an hour" (Exchange Server Emergency Mitigation). As of the article; original architecture account. Actions include rewriting URLs, stopping services/app pools and changing authentication/settings. This is a polling interval, not measured fleet coverage. ^f2
- Setup requires EULA acceptance; the separate choice concerns sending diagnostics. Refusing diagnostics leaves EM operating "normally" (Optionally Send Diagnostic Data; FAQ). As of the article; original setup account. The page does not reproduce an EULA clause expressly granting emergency access. ^f3
- Removing an applied mitigation requires an administrator to "manually remove" its effects; deleting it without blocking it causes hourly reapplication (Mitigation Removal; Reapplying a Mitigation). As of the article; original design. ^f4

## Views
- The Exchange Team says automated temporary mitigation is warranted for the highest-severity or actively exploited issues, accepting possible loss of server features while administrators prepare the security update (Understanding Mitigations; FAQ). Confidence is not quantified; no customer-approval or availability outcome study is supplied. ^v1

## Summary
This creates advance operational delegation through installation and default settings. Microsoft decides what mitigation to publish; the customer installs the CU and retains organization/server enable switches and a mitigation blocklist. The account names no internal release approver, customer signatory or per-event approval step. Treat the documented configuration as evidence of how the product acts, rather than proof of the legal sufficiency of every customer's assent.

The installer also changed its license-acceptance switches to distinguish diagnostics on/off. That telemetry consent is separate from permission to apply mitigations: turning diagnostics off does not turn automatic intervention off. EEMS evolved from the March 2021 manually invoked mitigation tool and Defender signature mitigation; it was not itself available during the original March ProxyLogon wave.

Remote authority is deliberately broad enough to interrupt functionality. Signature verification protects package authenticity, while logs expose applied/failed/blocked actions. Neither proves a mitigation is effective or operationally safe. Reversal and revocation are different: blocking future enforcement does not undo a stopped service or rewrite rule. The customer must still install the actual security update and clean up obsolete mitigation effects.

## Key numbers
- Hourly polling; first check ten minutes after service restart (Exchange Server Emergency Mitigation; Reapplying a Mitigation; f2).
- September 2021 CU is the installation prerequisite; no customer adoption fraction or publication-to-last-host distribution (f1).

## Methods and limits
Contemporaneous product account with later edits, not a preserved launch-day snapshot. EULA text and executed enterprise terms were not obtained. No measured incident rollout, named sign-off roster, or documented customer objection appears in the article.
