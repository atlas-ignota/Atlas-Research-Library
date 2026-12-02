---
type: "source"
kind: "post"
title: "npm install-time security and GAT bypass2fa deprecation"
author: ["GitHub"]
issued: "2026-07-08"
publisher: "GitHub Changelog"
link: "https://github.blog/changelog/2026-07-08-npm-install-time-security-and-gat-bypass2fa-deprecation/"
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
# npm install-time security and GAT bypass 2 fa deprecation

**Provenance.** Shipped npm 12 announcement followed from the June preview. Read the captured July edition; future token restrictions remain future claims in this document.

**Who is behind it.** GitHub/npm’s own product changelog. Adoption of npm 12 across downstream users is not measured.

## Facts

- npm 12 is generally available as of July 8: "npm v12 is now generally available and tagged latest" (Opening; as of 2026-07-08; original reporting). ^f1

- Dependency install scripts are now opt-in in that major version: "Dependency lifecycle scripts (i.e., preinstall , install , postinstall ) and implicit node-gyp builds no longer run unless explicitly allowed." (Install-time security defaults; as of 2026-07-08; original reporting). ^f2

- Git and remote-URL dependencies also require permission by default: "--allow-git defaults to none" (Install-time security defaults; as of 2026-07-08; original reporting). ^f3

- Loss of direct publish authority for 2FA-bypass tokens was still forecast for January 2027: "We expect this change to take effect around January 2027." (2FA-bypass tokens will no longer publish directly; as of 2026-07-08; original reporting). ^f4

## Views

- GitHub frames opt-in installation behavior as closing automatic code-execution paths. It recommends OIDC or human-approved staged publishing for automation affected by the future bypass restriction. ^v1

## Summary

Unlike the June preview, this changelog announces general availability and default activation. npm 12 blocks dependency preinstall/install/postinstall and implicit native builds unless approved, and restricts Git and remote URL dependency resolution. These controls apply to clients using that version and configuration; they do not retroactively change 2025 installations, nor prove all npm users upgraded.

The same post separates two planned token changes. Sensitive account-management operations using 2FA-bypass granular tokens were expected to require 2FA in early August 2026. Direct publication by those tokens was expected to cease around January 2027, leaving read/stage operations with human approval. This source does not verify the later August rollout, and January 2027 is still in the future relative to this research run. The change addresses an installation execution path important to the worms, while trusted publishing addresses credential storage and release authorization. Those are complementary mechanisms and should not be collapsed into one policy date.

## Key numbers

July 8, 2026 npm 12 GA/default installation controls; early August 2026 expected account-management restriction; around January 2027 expected direct-publish restriction.

## Methods and limits

Version-specific release announcement; no installed-base adoption or effectiveness measurements. Forecast dates do not establish deployment.
