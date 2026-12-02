---
type: source
kind: book
title: "Building Secure and Reliable Systems: Best Practices for Designing, Implementing, and Maintaining Systems"
author: ["Adkins, Heather","Beyer, Betsy","Blankinship, Paul","Lewandowski, Piotr","Oprea, Ana","Stubblefield, Adam"]
issued: 2020
publisher: "O’Reilly Media"
link: "https://google.github.io/building-secure-and-reliable-systems/"
accessed: 2026-10-17
license: "CC BY 4.0 (Google book repository LICENSE)"
tier: 1
areas: ["AI security and control"]
topics: ["Institutional design for meaningful human oversight"]
found-by: "codex-1"
written-by: "gpt-6 (Codex)"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# Building Secure and Reliable Systems: Best Practices for Designing, Implementing, and Maintaining Systems

**Provenance.** Google practitioners’ 2020 book, found through the lane question and official Google SRE site. Read chapters 3 and 5, relevant deployment-policy sections of chapter 14, and review-culture passages of chapter 21; checked the preface, editor biographies and repository licence. The official repository records launch on April 8, 2020. This note does not claim an analytical reading of every chapter preserved below.

**Who is behind it.** Google security and SRE practitioners edited and contributed the book. The editor biographies identify Adkins as a founding security-team member, Lewandowski as production security technical lead, and Stubblefield as a security distinguished engineer. Chapter 3 is by Jakub Warmuz and Ana Oprea; chapter 5 by Oliver Barrett, Aaron Joyner and Rory Ward, with additional contributors. Experienced first-party design accounts and advice, with Google’s institutional interests; no independent access-control audit or frequency dataset.

## Facts

- Tool Proxy exposes an approval point: the worked policy permits a production command only after approval from an admin-leads group; the proxy then executes and records the result. The authors say servers were changed to “deny any direct connections outside of breakglass situations” (chapter 3, Google Tool Proxy). As of 2020; original Google implementation account, with an illustrative policy rather than universal coverage statistics. ^f1
- Zero Touch Prod requires changes to be automated, prevalidated, or made through an “audited breakglass mechanism” (chapter 3, Safe Proxies in Production Environments). As of 2020; original account of project principles. The accompanying approximately 13% is an estimate of outages that could have been prevented or mitigated, not the observed rate of breaks or proof that all changes met the rule. ^f2
- Google describes team-level review of emergency use: “Google typically distributes breakglass reviews down to the team level” (chapter 5, Choosing an auditor). As of 2020; original account. Weekly review is presented as an example a team might choose, not a measured universal cadence. Central security auditing has a separate cross-team detection role. ^f3
- Broad emergency access can defeat preventive safeguards: “Widely scoped breakglass access often bypasses some or all safety checks” (chapter 5, Choosing an auditor). As of 2020; original qualitative mechanism description, without incident counts or a denominator. ^f4

## Views

- Chapter 5’s authors favor approval of a specific operation through a small API over granting a broad role: the approver can understand the exact scope. They warn that shared workstation compromise can undermine multiple approvers, and that management pressure or insufficient context can turn approvals into weak decisions (Multi-Party Authorization; Three-Factor Authorization). These are practitioner assessments without a measured effect size. ^v1
- The authors recommend restricted, monitored and regularly tested emergency access, prompt auditing of deployment overrides, and usable approval workflows. They warn that frequent exceptions overload review and that generic business justifications can become a workaround (chapter 5, Graceful Failure; System Usability; chapter 14, Include a Deployment Breakglass). Chapter 21 recommends that senior owners also submit to review. ^v2

## Summary

The book distinguishes reviewing a binary’s source from authorizing an operator’s live command. Safe proxies add a point at which legacy administrative operations can be scoped, logged, rate limited and held pending another person’s approval. The example includes a server-side restriction so an operator cannot simply use the old direct route during normal operation. Production safety also includes constrained automation and software validation; it does not require two humans for every automated action.

Chapter 5 explains that approval of temporary membership in a powerful group is weaker than approval of a narrowly specified action. Breakglass is deliberately retained for failure of ordinary controls, while local peers review uses with operational context and centralized security staff look for broader compromises. Chapter 14 adds artifact provenance, enforcement of deployment policies, configuration review and post-deployment verification. These layers address the possibility that a reviewed source change is bypassed by a direct deployment or different runtime configuration.

The account is especially useful for social and operational failure modes: an approver needs meaningful details and freedom to refuse, shared endpoint compromise creates correlated risk, and excessively difficult workflows encourage generic justifications. Its approximately 13% outage estimate concerns counterfactual potential, not deployed effectiveness, approval-compliance rates, emergency-use frequency or malicious exceptions. The sections read publish no use-count series.

## Key numbers

- Approximately 13% of Google-evaluated outages potentially preventable or mitigable by Zero Touch Prod (chapter 3; ^f2). No sample size, observation period or measured deployment effect is given there.

## Methods and limits

Implementation examples and practitioner recommendations, read in the scope stated above. No raw approvals, exception logs, universal adoption denominator, or independently tested effectiveness. Emergency access is a different control path from normal dual approval.
