---
type: "source"
kind: "post"
title: "npm classic tokens revoked, session-based auth and CLI token management now available"
author: ["GitHub"]
issued: "2025-12-09"
publisher: "GitHub Changelog"
link: "https://github.blog/changelog/2025-12-09-npm-classic-tokens-revoked-session-based-auth-and-cli-token-management-now-available/"
accessed: "2026-10-17"
tier: 1
areas: ["AI security and control"]
topics: ["Package-registry compromise, removal and residual propagation"]
found-by: "codex-2"
written-by: "gpt-6"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---
# npm classic tokens revoked, session-based auth and CLI token management now available

**Provenance.** Registry implementation changelog, found by tracing the September security roadmap to shipped policy.

**Who is behind it.** GitHub/npm announces its own authentication behavior. This establishes intended platform enforcement, not an independent audit of every token.

## Facts

- All classic npm tokens were permanently revoked on December 9: "We’ve permanently revoked all existing npm classic tokens." (What’s changing today; as of 2025-12-09; original reporting). ^f1

- Interactive login now receives a two-hour session: "you’ll receive a two-hour session token instead of long-lived tokens." (New session-based authentication; as of 2025-12-09; original reporting). ^f2

- New packages default to 2FA enforcement, while existing packages keep their settings: "Existing packages retain their current 2FA settings." (Secure-by-default 2FA for new packages; as of 2025-12-09; original reporting). ^f3

- Write-enabled granular tokens retain a 90-day maximum: "write tokens limited to 90 days maximum" (What you need to do; as of 2025-12-09; original reporting). ^f4

## Views

- GitHub recommends OIDC trusted publishing as the preferred automation path because it removes stored publication tokens; granular tokens remain a supported transition route. ^v1

## Summary

This is the decisive implementation endpoint for the classic-token sunset. Its December 9 permanent revocation is a registry-wide policy action, distinct from incident-specific revocation of stolen tokens in September or November. New interactive sessions last two hours and enforce 2FA at publication. New packages begin with 2FA enabled, while old package settings do not change automatically.

The changelog still allows granular access tokens with 2FA bypass for noninteractive automation and a maximum lifetime of 90 days. This qualifies the September roadmap’s simple seven-day wording: seven days was not the implemented universal maximum. It also means revoking classic tokens did not prove that all leaked npm credentials or GitHub/cloud secrets were invalid. The post temporarily restores a legacy login endpoint for compatibility with older Yarn workflows, issuing the same short sessions. This illustrates migration constraints as part of security rollout. Later 2026 changes address installation scripts and further narrow token bypass, with their own implementation dates.

## Key numbers

December 9 classic-token revocation; 2-hour interactive sessions; 90-day granular write-token maximum. New-package 2FA defaults differ from existing-package settings.

## Methods and limits

First-party feature-release statement. It measures policy status, not incident exposure, final infection or downstream adoption of a newCLI.
