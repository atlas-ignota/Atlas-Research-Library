---
type: "source"
kind: "post"
title: "Top-100 npm package maintainers now require 2FA, and additional security-focused improvements to npm"
author: ["Borins, Myles"]
issued: "2022-02-01"
publisher: "GitHub Blog"
link: "https://github.blog/security/supply-chain-security/top-100-npm-package-maintainers-require-2fa-additional-security/"
accessed: "2026-10-17"
tier: 2
areas: ["AI security and control"]
topics: ["Package-registry compromise, removal and residual propagation"]
found-by: "codex-2"
written-by: "gpt-6"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---
# Top-100 npm package maintainers now require 2FA, and additional security-focused improvements to npm

**Provenance.** Implementation announcement followed from the November 2021 policy. Captured edition notes an update February 11.

**Who is behind it.** GitHub/npm’s own implementation account; no independent evaluation of prevented takeovers.

## Facts

- Mandatory 2FA rollout begins for maintainers of the top 100 by dependents: "all maintainers of top-100 npm packages by dependents." (Opening rollout paragraph; as of 2022-02-01; original reporting). ^f1

- Nonenrolled users lose web sessions and must enable 2FA before sensitive account actions: "will have their web sessions revoked" (Opening rollout paragraph; as of 2022-02-01; original reporting). ^f2

- High-impact eligibility is broader than that first cohort: "more than 1 million weekly downloads or 500 dependents." (Opening; as of 2022-02-01; original reporting). ^f3

## Views

- Borins presents phishing protection and usable account controls as prerequisites to broader 2FA adoption, including future WebAuthn support. ^v1

## Summary

This distinguishes an implemented first cohort from a universal 2FA rule. The announcement ranks the first 100 packages by dependents, while its broader high-impact definition also includes a download threshold. It describes revoking existing web sessions for noncompliant maintainers and gating sensitive account changes. Automation tokens remain part of the supportedCI workflow, showing why account 2FA did not eliminate long-lived publishing-token risk. Organization-level 2FA enforcement and token naming also shipped. Enhanced login verification is a separate program; its broad rollout dates do not prove mandatory 2FA for every publisher.

## Key numbers

Top 100 by dependents on February 1; broader high-impact threshold>1 million weekly downloads or 500 dependents.

## Methods and limits

Phased custodian rollout report; no causal prevention rate or universality claim.
