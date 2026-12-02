---
type: topic
title: "Package-registry compromise, removal and residual propagation"
areas: ["AI security and control"]
updated: 2026-11-06
written-by: "gpt-6"
organized-by: "codex-2"
status: unreviewed
standing: noncanonical
---

# Package-registry compromise, removal and residual propagation

**Scope.** Package-registry incidents in npm, PyPI and attempted NuGet publication: malicious-version publication and removal, maintainer versus registry authority, credential retirement, retained caches and installed-client propagation. Preserve the separate publication, detection, support, registry-removal and final-infection endpoints. Neighbours include Abuse reporting and provider response, Verifying a threat is gone after eviction or eradication, Software supplier security duties and adoption incentives, and Rapid software dependency assessment and incident scoping. The marketplace-skills evidence covers screening and observed evasion with different artifact and runtime denominators.

**Read this first.** This topic organizes existing library source notes. Their dates, editions, reading limits and attributed uncertainty apply; this organizer did not reopen the original publications or perform a new primary-source audit.

## Overview

- **AsyncAPI reports that maintainers could deprecate compromised versions but required npm to remove versions with dependents [Padhy 2025 f3](../sources/AI%20security%20and%20control/2026-10-17/Shai-Hulud%20-%20AsyncAPI%20postmortem.md).**

- **Wiz reports that an OpenVSX extension remained active on developer machines after registry removal, separating withdrawn distribution from installed-client remediation [McCarthy 2025 f3](../sources/AI%20security%20and%20control/2026-10-17/Snipping%20the%20Long%20Tail%20of%20Shai-Hulud%202.0.md).**

- **PyPI attributes a second malicious Ultralytics wave to an unrevoked API token, a concrete retained-credential route for recurrence [Larson 2024 f2](../sources/AI%20security%20and%20control/2026-10-17/Supply-chain%20attack%20analysis%20-%20Ultralytics%20-%20PyPI.md).**

- **Avalonia reports thirty-nine rejected NuGet publication attempts.** The scope is observed attempts and CMS-sandbox records, rather than universal attacker blocking. [Avalonia f1-f2](../sources/AI%20security%20and%20control/2026-11-04/Security%20incident%20update%20-%2022%E2%80%9323%20October%202026.md)

## Facts

### Post-incident registry controls and implementation limits

- GitHub's December 2025 npm changelog says interactive logins now receive two-hour session tokens instead of long-lived tokens. This documents a shipped lifetime change, rather than proof that all existing application sessions ended, every publishing workflow migrated or subsequent package compromises were prevented. [GitHub 2025 f2](../sources/AI%20security%20and%20control/2026-10-17/npm%20classic%20tokens%20revoked%20-%20December%202025.md).
- GitHub's July 2026 npm 12 announcement says dependency lifecycle scripts and implicit node-gyp builds no longer run unless explicitly allowed. This documents a major-version installation default that removes automatic execution paths; it is not evidence every installed client upgraded or every dependency compromise was blocked. [GitHub 2026 f2](../sources/AI%20security%20and%20control/2026-10-17/npm%20install-time%20security%20and%20GAT%20bypass2fa%20deprecation.md).

### Compromised packages, detection and exposure denominators

- Eriksen's npm compromise write-up dates Aikido's initial alert to 13:16 UTC on 8 September 2025. This is an original detector's single documented endpoint; without a matched compromise or completed-cleanup time in that block, it cannot by itself establish detection delay or containment speed. [Eriksen 2025 f1](../sources/AI%20security%20and%20control/2026-10-17/npm%20debug%20and%20chalk%20packages%20compromised.md).

### Marketplace screening and observed evasion

- Unit 42's February–May 2026 investigation identified five malicious OpenClaw skills that remained unblocked, including credential stealers and other abuse. These are selected observed cases without a complete scanned denominator; the finding concerns marketplace screening rather than demonstrated operating-system sandbox escape. [Unit 42 2026 f1](../sources/AI%20security%20and%20control/2026-10-17/OpenClaw%20malicious%20skills%20bypassing%20screening%20-%20Unit%2042%20June%202026.md).

### Registry removal and downstream cleanup differ

- GitHub reported removing more than 500 compromised npm packages in its September 22, 2025 Shai-Hulud response account. The registry owner's removal count establishes an administrative containment action; it does not identify the last infection or verify cleanup on downstream installed clients. [René-Corail 2025 f2](../sources/AI%20security%20and%20control/2026-10-17/Our%20plan%20for%20a%20more%20secure%20npm%20supply%20chain.md).

### Publisher containment and registry removal have distinct endpoints

- Avalonia reports rejection of all thirty-nine observed NuGet publication attempts. Recorded malicious scripts ran within its CMS sandbox and failed at recorded host reads/internal connections; these bounded failures do not establish that every attacker action was blocked or prove general sandbox security. [Avalonia f1-f2](../sources/AI%20security%20and%20control/2026-11-04/Security%20incident%20update%20-%2022%E2%80%9323%20October%202026.md)

- PostHog's Shai-Hulud postmortem says malicious package versions were removed and the publishing tokens revoked by 09:30 UTC on November 24, 2025. This publisher-specific response endpoint does not identify the global worm's end or verify cleanup on installations that had already consumed it. [Browne 2025 f2](../sources/AI%20security%20and%20control/2026-10-17/Post-mortem%20of%20Shai-Hulud%20attack%20on%20November%2024th%202025.md).
- Postman's later Shai-Hulud RCA timestamps revocation of all bot-account tokens to November 24, 2025 at 00:31:52 PT. This is the publisher's credential-response endpoint, separate from infected build execution, anomaly detection, owner unpublication and registry-only package removal. [Chehab 2025 f3](../sources/AI%20security%20and%20control/2026-10-17/Root%20Cause%20Analysis%20-%20Shai-Hulud%202.0%20-%20Postman.md).
- Nx's S1ngularity postmortem says npm intervened to remove packages and revoke all its publishing tokens after the publisher's manual response began. This affected-publisher account distinguishes registry authority from owner action without establishing completed cleanup of all downstream installations. [Strumpflohner 2025 f2](../sources/AI%20security%20and%20control/2026-10-17/S1ngularity%20-%20Nx%20postmortem.md).

- TanStack's postmortem reports 84 malicious versions across 42 packages, with trusted-publisher authentication despite the intended publish step being skipped after test failure. A read-only repository permission did not remove cache-mutation authority. Detection was external; the response table's approximately 1h43 to full deprecation differs from the within-the-hour banner. The all-clear coexists with unanswered cache, download and maintainer-compromise questions, rather than proving complete cleanup. [TanStack 2026 f1-f4](../sources/AI%20infrastructure%20security/2026-11-05/TanStack%20Postmortem%20-%20Trusted%20Publisher%20and%20Approved%20Execution%20Boundaries.md)

### Protective quarantine and full removal differ

- PyPI's quarantine implementation hides a project from the simple index so ordinary installation is blocked while investigation proceeds. Fiedler's December 2024 account describes a protective registry state, rather than completed project removal or cleanup of previously installed copies. [Fiedler 2024 f1](../sources/AI%20security%20and%20control/2026-10-17/Project%20Quarantine%20-%20PyPI.md).
- The Python Software Foundation's May 2026 malware-response report records auto-quarantine for 173 of 233 distinct reported packages, or 74.2%. This custodian count measures protective registry handling in the reported population, rather than all malicious packages or independently verified downstream cleanup. [PSF 2026 f1](../sources/AI%20security%20and%20control/2026-10-17/PSF%20Board%20Meeting%20Minutes%20-%20June%2010%202026.md).

### Credential revocation and residual propagation

- PyPI reports precautionarily revoking credentials exposed during Shai-Hulud in November 2025. Fiedler's registry account establishes action on reported credential exposure, rather than proving the npm worm infected PyPI or that revocation removed every downstream access path. [Fiedler 2025 f1](../sources/AI%20security%20and%20control/2026-10-17/PyPI%20and%20Shai-Hulud%20-%20Staying%20Secure%20Amid%20Emerging%20Threats.md).
- PyPI's July 2025 phishing incident report identifies two attacker-generated API tokens that were subsequently revoked. This is a specific registry credential-response record, rather than a measured claim that all affected accounts, sessions or downstream installations were fully contained. [Fiedler 2025 f2](../sources/AI%20security%20and%20control/2026-10-17/PyPI%20Incident%20Report%20-%20Phishing%20Attack%20-%20July%202025.md).
- McCarthy's Nx aftermath analysis found that almost 90% of leaked credentials remained valid on August 28, 2025 despite repository removal. This longitudinal responder observation distinguishes removing exposed repositories from revoking the secrets they contained; it does not establish surviving validity for every credential type. [McCarthy 2025 f2](../sources/AI%20security%20and%20control/2026-10-17/s1ngularity%20aftermath%20-%20AI%20TTPs%20and%20impact%20in%20Nx.md).

### Publication, detection and registry intervention have different clocks

- Aikido's Charlie Eriksen timestamps its first detected packages in the second Shai-Hulud campaign to November 24, 2025, at 03:16:26 UTC. This is the detector's first-observation account, not a verified global campaign-onset time or a subsequent removal or containment endpoint [Eriksen 2025 f1](../sources/AI%20security%20and%20control/2026-10-17/Shai%20Hulud%20Launches%20Second%20Supply-Chain%20Attack.md).
- Postman's corrected Shai-Hulud timeline records npm Support unpublishing its remaining compromised versions at 07:58 PT on November 24, 2025. This is a specified registry-removal event in the publisher's account, rather than a timestamp for clearing installed copies or ending every infection [Chehab 2025 f3](../sources/AI%20security%20and%20control/2026-10-17/Shai-Hulud%202.0%20npm%20supply-chain%20attack%20-%20Postman.md).
- ReversingLabs reports verifying at least one successful package-to-package propagation in the September Shai-Hulud worm. Its October 10 retrospective establishes an observed autospreading mechanism, while the lower-bound wording does not measure every propagation event or the eventual affected package population [Zanki 2025 f3](../sources/AI%20security%20and%20control/2026-10-17/Shai-hulud%20npm%20attack%20-%20ReversingLabs.md).
- Datadog's Shai-Hulud analysis reports the last malicious package publication its team observed at 18:00 UTC on November 24, 2025. This is a last-observed publication endpoint, not confirmation that all versions had been removed or that downstream infections had ceased [Tafani-Dereeper and Obregoso 2025 f3](../sources/AI%20security%20and%20control/2026-10-17/The%20Shai-Hulud%202.0%20npm%20worm%20-%20Datadog%20analysis.md).
- Duan and colleagues find that one fifth of malicious packages in their combined study sample persisted in package managers for more than 400 days. This 2021 empirical persistence measure concerns the studied package population, rather than an installed-client cleanup time or malicious-version download count [Duan et al. 2021 f3](../sources/AI%20security%20and%20control/2026-10-17/Towards%20Measuring%20Supply%20Chain%20Attacks%20on%20Package%20Managers.md).

### Maintainer and registry powers differ

- AsyncAPI's postmortem reports that maintainers could deprecate malicious npm versions but could not unpublish versions with dependent packages. Its November 24 timeline therefore distinguishes actions available to the affected maintainer from registry-only removal, rather than treating deprecation as artifact deletion [Padhy 2025 f3](../sources/AI%20security%20and%20control/2026-10-17/Shai-Hulud%20-%20AsyncAPI%20postmortem.md).
- During the October 22, 2021 ua-parser-js compromise, the maintainer reported being able only to deprecate malicious releases with warnings and sought npm support for unpublication. The contemporaneous discussion distinguishes a maintainer's warning action from the registry's power to remove published artifacts [ua-parser-js issue 2021 f3](../sources/AI%20security%20and%20control/2026-10-17/ua-parser-js%20compromise%20-%20issue%20536%20and%20registry%20timestamps.md).

### Credential validity and residual propagation outlast initial intervention

- Berkovich and McCarthy report that over 60% of leaked npm tokens remained valid in their December 1 Shai-Hulud analysis. The finding concerns credentials observed in the investigators' dataset; it does not establish that every leaked credential had been found or retired [Berkovich and McCarthy 2025 f4](../sources/AI%20security%20and%20control/2026-10-17/Shai-Hulud%202.0%20Aftermath%20-%20Trends%20Victimology%20and%20Impact.md).
- GitGuardian's September 2025 Shai-Hulud snapshot found 37 exposed secrets still valid at analysis. This is a time-bounded leaked-secret observation, rather than evidence that repository cleanup, automatic expiration of other credentials or initial apparent containment had eliminated the remaining access [Ferry 2025 f4](../sources/AI%20security%20and%20control/2026-10-17/Shai-Hulud%20Attack%20-%20A%20Persistent%20Secret%20Leaking%20Campaign.md).
- PyPI's Seth Larson attributes the second malicious Ultralytics release wave to an unrevoked API token. The registry's December 2024 incident analysis provides a concrete retained-credential pathway for rebound after trusted-workflow compromise, rather than treating removal of earlier releases as sufficient containment [Larson 2024 f2](../sources/AI%20security%20and%20control/2026-10-17/Supply-chain%20attack%20analysis%20-%20Ultralytics%20-%20PyPI.md).

### Separate platforms control separate cleanup steps

- Wiz's evolving Shai-Hulud timeline reports GitHub beginning repository removal and leaked-token revocation around 09:00 UTC on November 26, 2025. This platform intervention concerns exfiltration repositories and GitHub credentials; it is distinct from malicious npm-version removal and installed-client remediation [Ramati et al. 2025 f4](../sources/AI%20security%20and%20control/2026-10-17/Shai-Hulud%202.0%20Supply%20Chain%20Attack%20-%20Wiz.md).

### Registry removal does not remediate installed clients

- Wiz's December Shai-Hulud follow-up reports that the OpenVSX extension remained active on developer machines after its reported November 26 registry removal. The account separates withdrawal of a distributed artifact from remediation of already installed clients; removal does not by itself establish cessation [McCarthy 2025 f3](../sources/AI%20security%20and%20control/2026-10-17/Snipping%20the%20Long%20Tail%20of%20Shai-Hulud%202.0.md).

### Authentication rollout and coverage remain distinct from incident outcomes

- npm's February 2022 announcement begins mandatory two-factor authentication rollout for maintainers of its top 100 packages by dependents. This identifies a specific implementation cohort, rather than establishing completion for every high-impact package or measuring resulting reductions in supply-chain compromise [Borins 2022 f1](../sources/AI%20security%20and%20control/2026-10-17/Top-100%20npm%20package%20maintainers%20now%20require%202FA.md).

## Views

### Separate platforms control separate cleanup steps

- CISA urges credential rotation, phishing-resistant MFA, dependency review and GitHub hardening in its September 2025 Shai-Hulud alert. These are government recommendations amplifying private incident research, rather than evidence that government itself removed packages, revoked tokens or completed installed-client remediation [CISA 2025 v1](../sources/AI%20security%20and%20control/2026-10-17/Widespread%20Supply%20Chain%20Compromise%20Impacting%20npm%20Ecosystem%20-%20CISA.md).

## Contradictions

## Key numbers

## Open questions

No directly matching existing Q-note was identified for this intake; the neighboring topics in Scope provide current routes.

## Gaps

The sources preserve their different designs, dated scopes and observation endpoints. They do not establish a pooled effectiveness rate or a demonstrated equivalent for frontier AI.

## Sources

- [2026-06-10 PSF Board Meeting Minutes](../sources/AI%20security%20and%20control/2026-10-17/PSF%20Board%20Meeting%20Minutes%20-%20June%2010%202026.md) · tier 1 · report · 2026
- [Incident Report: Phishing Attack](../sources/AI%20security%20and%20control/2026-10-17/PyPI%20Incident%20Report%20-%20Phishing%20Attack%20-%20July%202025.md) · tier 1 · post · 2025
- [npm classic tokens revoked, session-based auth and CLI token management now available](../sources/AI%20security%20and%20control/2026-10-17/npm%20classic%20tokens%20revoked%20-%20December%202025.md) · tier 1 · post · 2025
- [npm debug and chalk packages compromised](../sources/AI%20security%20and%20control/2026-10-17/npm%20debug%20and%20chalk%20packages%20compromised.md) · tier 1 · post · 2025
- [npm install-time security and GAT bypass2fa deprecation](../sources/AI%20security%20and%20control/2026-10-17/npm%20install-time%20security%20and%20GAT%20bypass2fa%20deprecation.md) · tier 1 · post · 2026
- [Our plan for a more secure npm supply chain](../sources/AI%20security%20and%20control/2026-10-17/Our%20plan%20for%20a%20more%20secure%20npm%20supply%20chain.md) · tier 1 · post · 2025
- [Post-mortem of Shai-Hulud attack on November 24th, 2025](../sources/AI%20security%20and%20control/2026-10-17/Post-mortem%20of%20Shai-Hulud%20attack%20on%20November%2024th%202025.md) · tier 1 · post · 2025
- [Project Quarantine](../sources/AI%20security%20and%20control/2026-10-17/Project%20Quarantine%20-%20PyPI.md) · tier 1 · post · 2024
- [PyPI and Shai-Hulud: Staying Secure Amid Emerging Threats](../sources/AI%20security%20and%20control/2026-10-17/PyPI%20and%20Shai-Hulud%20-%20Staying%20Secure%20Amid%20Emerging%20Threats.md) · tier 1 · post · 2025
- [Root Cause Analysis: Shai-Hulud 2.0](../sources/AI%20security%20and%20control/2026-10-17/Root%20Cause%20Analysis%20-%20Shai-Hulud%202.0%20-%20Postman.md) · tier 1 · post · 2025
- [S1ngularity - What Happened, How We Responded, What We Learned](../sources/AI%20security%20and%20control/2026-10-17/S1ngularity%20-%20Nx%20postmortem.md) · tier 1 · post · 2025
- [s1ngularity's Aftermath: AI, TTPs, and Impact in the Nx Supply Chain Attack](../sources/AI%20security%20and%20control/2026-10-17/s1ngularity%20aftermath%20-%20AI%20TTPs%20and%20impact%20in%20Nx.md) · tier 1 · post · 2025
- [Security issue: compromised npm packages of ua-parser-js (0.7.29, 0.8.0, 1.0.0) - Questions about deprecated npm package ua-parser-js](../sources/AI%20security%20and%20control/2026-10-17/ua-parser-js%20compromise%20-%20issue%20536%20and%20registry%20timestamps.md) · tier 1 · post · 2021
- [Shai Hulud Launches Second Supply-Chain Attack: Zapier, ENS, AsyncAPI, PostHog, Postman Compromised](../sources/AI%20security%20and%20control/2026-10-17/Shai%20Hulud%20Launches%20Second%20Supply-Chain%20Attack.md) · tier 1 · post · 2025
- [Shai-Hulud — What Happened, How We Fixed It, and What We Learned](../sources/AI%20security%20and%20control/2026-10-17/Shai-Hulud%20-%20AsyncAPI%20postmortem.md) · tier 1 · post · 2025
- [Shai-Hulud 2.0 Aftermath: Trends, Victimology and Impact](../sources/AI%20security%20and%20control/2026-10-17/Shai-Hulud%202.0%20Aftermath%20-%20Trends%20Victimology%20and%20Impact.md) · tier 1 · post · 2025
- [Shai-Hulud 2.0 npm supply-chain attack](../sources/AI%20security%20and%20control/2026-10-17/Shai-Hulud%202.0%20npm%20supply-chain%20attack%20-%20Postman.md) · tier 1 · post · 2025
- [Shai-Hulud 2.0 Supply Chain Attack: 25K+ Repos Exposing Secrets](../sources/AI%20security%20and%20control/2026-10-17/Shai-Hulud%202.0%20Supply%20Chain%20Attack%20-%20Wiz.md) · tier 1 · post · 2025
- [Shai-Hulud Attack: A Persistent Secret Leaking Campaign](../sources/AI%20security%20and%20control/2026-10-17/Shai-Hulud%20Attack%20-%20A%20Persistent%20Secret%20Leaking%20Campaign.md) · tier 1 · post · 2025
- [Shai-hulud npm attack: What you need to know](../sources/AI%20security%20and%20control/2026-10-17/Shai-hulud%20npm%20attack%20-%20ReversingLabs.md) · tier 1 · post · 2025
- [Snipping the Long Tail of Shai-Hulud 2.0](../sources/AI%20security%20and%20control/2026-10-17/Snipping%20the%20Long%20Tail%20of%20Shai-Hulud%202.0.md) · tier 1 · post · 2025
- [Supply-chain attack analysis: Ultralytics](../sources/AI%20security%20and%20control/2026-10-17/Supply-chain%20attack%20analysis%20-%20Ultralytics%20-%20PyPI.md) · tier 1 · post · 2024
- [The Shai-Hulud 2.0 npm worm: analysis, and what you need to know](../sources/AI%20security%20and%20control/2026-10-17/The%20Shai-Hulud%202.0%20npm%20worm%20-%20Datadog%20analysis.md) · tier 1 · post · 2025
- [Towards Measuring Supply Chain Attacks on Package Managers for Interpreted Languages](../sources/AI%20security%20and%20control/2026-10-17/Towards%20Measuring%20Supply%20Chain%20Attacks%20on%20Package%20Managers.md) · tier 1 · paper · 2021
- [OpenClaw’s Skill Marketplace and the Emerging AI Supply Chain Threat](../sources/AI%20security%20and%20control/2026-10-17/OpenClaw%20malicious%20skills%20bypassing%20screening%20-%20Unit%2042%20June%202026.md) · tier 2 · post · 2026
- [Top-100 npm package maintainers now require 2FA, and additional security-focused improvements to npm](../sources/AI%20security%20and%20control/2026-10-17/Top-100%20npm%20package%20maintainers%20now%20require%202FA.md) · tier 2 · post · 2022
- [Widespread Supply Chain Compromise Impacting npm Ecosystem](../sources/AI%20security%20and%20control/2026-10-17/Widespread%20Supply%20Chain%20Compromise%20Impacting%20npm%20Ecosystem%20-%20CISA.md) · tier 3 · report · 2025
- [Security incident update:22–23 October2026](../sources/AI%20security%20and%20control/2026-11-04/Security%20incident%20update%20-%2022%E2%80%9323%20October%202026.md) · tier 2 · webpage · 2026
- [Postmortem: TanStack npm supply-chain compromise](../sources/AI%20infrastructure%20security/2026-11-05/TanStack%20Postmortem%20-%20Trusted%20Publisher%20and%20Approved%20Execution%20Boundaries.md) · tier 3 · article · 2026
