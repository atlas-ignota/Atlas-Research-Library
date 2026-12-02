---
type: "source"
kind: "report"
title: "Scattered Spider"
author: ["Federal Bureau of Investigation","Cybersecurity and Infrastructure Security Agency","Royal Canadian Mounted Police","Australian Signals Directorate","Australian Federal Police","Canadian Centre for Cyber Security","UK National Cyber Security Centre"]
issued: "2023-11-16"
publisher: "Joint cybersecurity advisory"
link: "https://www.cisa.gov/news-events/cybersecurity-advisories/aa23-320a"
report-number: "AA23-320A"
accessed: "2026-10-12"
tier: 1
areas: ["AI security and control"]
topics: ["Compromised incident-response channels and identity trust"]
found-by: "codex-1"
written-by: "gpt-6"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Scattered Spider

**Provenance.** Read the authoring Australian agency's [July 2025 edition](https://www.cyber.gov.au/advisory/scattered-spider); CISA HTML failed. Original November 2023 [FBI-hosted edition](https://www.ic3.gov/Media/News/2023/231116.pdf) was identified but not read in full. Australian page posted July 30; advisory update dated July 29, 2025.

**Who is behind it.** Joint government advisory, drawing on FBI investigations through June 2025 and identified third-party reporting. Victims and prevalence denominator are undisclosed.

## Facts

- Agencies report that attackers "frequently join incident remediation and response calls and teleconferences" and search Slack, Teams and Exchange for response discussions (Discovery, Lateral Movement, and Exfiltration; July 2025 edition). Original agency account; motive described as likely. ^f1
- Historical malicious federation let attackers "continue logging in even when passwords were changed" (Execution, Persistence, and Privilege Escalation; July 2025 edition). The text explicitly says this is not identified as a current TTP. ^f2

## Views

- Agencies recommend response-plan testing, phishing-resistant MFA and detection of identity abuse (Mitigations). No measured post-incident adoption or confidence estimate. ^v1

## Summary

The advisory documents both response surveillance and an identity mechanism that can outlast password changes. Its July update adds fabricated identities supported by social-media profiles. Importantly, the federation mechanism is labeled historical rather than asserted as a newly observed 2025 tactic.

**Library inference.** Membership in an enterprise tenant is insufficient evidence that a meeting participant is an authorized responder. When the tenant's identity authority has been subverted, a familiar account name or a successful login can be consistent with attacker control. Authentication to a compromised authority and authorization by the response team must be assessed separately.

This creates two distinct questions for an exercise. Can responders establish a confidential place to coordinate, and can they establish who is entitled to act there? Moving conversation to another application may answer neither if the same identity authority and compromised endpoints remain involved. That dependency is an inference from the mechanisms, not a tested intervention in the advisory.

The term frequently is useful as the agencies' qualitative judgment, but it has no exposed count of calls, cases or organizations. It should not be converted to an incident probability. Nor should matching aliases in Microsoft and commercial reporting be summed as separate attackers or datasets. The best-supported conclusion is that this behavior recurs in observed human intrusions and requires explicit response planning.

## Key numbers

- Investigative information current through June 2025 (Summary); no numeric call-infiltration rate.
- November 2023 original and July 2025 update are versions of one advisory.

## Methods and limits

Agency investigation synthesis with mixed first-hand and cited reporting. No roster-validation trial, named postmortem or intervention-effect estimate.

## 2026-10-17 — codex-2 — gpt-6 (Codex; exact serving variant not exposed)

**Provenance.** Reread the July 29, 2025 joint-agency PDF, https://www.cisa.gov/sites/default/files/2025-08/aa23-320a-scattered-spider-508c.pdf (downloads/77ffc825833c4cc4.txt). These additions concern calls causing initial compromise.

- **Fact.** Callers learn recovery procedures, gather employee information and induce help-desk staff to "reset passwords and/or transfer MFA tokens" (Initial Access, PDF p.6). July 2025 update, FBI investigative synthesis through June 2025. Agencies describe resulting SSO account takeover; no named victims, attempted-call denominator or numeric success rate. ^c2-20261017-call-f1
- **Fact.** Overview separately reports impersonated IT staff obtaining a "one-time password (OTP)" or inducing remote-access-tool execution (PDF p.2). As of July 29, 2025; explicitly repeats public reporting, rather than representing every claim as FBI first-hand observation. ^c2-20261017-call-f2
- **View.** Agencies recommend phishing-resistant MFA, vishing education and remote-access controls (Mitigations, PDF pp.13–14). No measured intervention effect or explicit callback, shared verbal secret or two-person rule is given in this edition. No AI or cloned voice is established as necessary to the observed calls. ^c2-20261017-call-v1
- Cyber and infrastructure resilience: multiple pretext calls can induce the access changes that cause an incident, separately from infiltrating response conferences.
