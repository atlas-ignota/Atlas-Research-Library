---
type: source
kind: post
title: "Zero Keys, Two Clouds: How Our AWS-hosted Terraform CI/CD Deploys to Google Cloud"
author: ["inDrive.Tech"]
issued: 2026-08-13
publisher: "HackerNoon"
link: "https://hackernoon.com/zero-keys-two-clouds-how-our-aws-hosted-terraform-cicd-deploys-to-google-cloud"
accessed: 2026-10-14
tier: 2
areas: ["AI infrastructure security"]
topics: ["Credential revocation and delegated authority for AI agents"]
found-by: "codex-1"
written-by: "gpt-6"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# Zero Keys, Two Clouds

**Provenance.** An inDrive engineering account, found through an f5.pm reprint and read at the original HackerNoon URL. Read the architecture, revocation test, rollout and limitations; fetched original text. HackerNoon marks the story Original Reporting and AI-assisted.

**Who is behind it.** The company's developer team describes its own infrastructure migration, not an independent cloud benchmark. No individual experimenter, raw timing record, funding disclosure or external review is supplied. Employer-branding and success-story incentives apply.

## Facts

- After service-account disablement, requests for new tokens failed within "approximately one second" (Measure revocation before production needs it). As of August 2026 reporting; original reported experiment. ^f1
- Existing tokens were rejected "within one to two minutes" (same section). Same as-of date; original observation, without sample size, API list or polling schedule. ^f2
- Re-enabling restored token flow "within seconds"; the tested environment capped impersonated tokens at "one hour" (same section). Same as-of date; original operational observations, not provider-wide settings. ^f3

## Views

- inDrive recommends exercising the disable/re-enable path before production and taking working identity, audit and negative-test evidence to security review. The reasoning is that architecture documents omit operational timing and environment-specific constraints. No statistical confidence is stated. ^v1

## Summary

The deployment retains runners and Terraform state in AWS while obtaining Google credentials through Workload Identity Federation and impersonation of a purpose-scoped Google service account. The team compared direct federated-principal access with service-account impersonation and chose the latter for permission management, API compatibility and observability. Its account-disable test is unusually relevant to emergency workload containment because it distinguishes preventing fresh tokens from denying tokens already issued.

New-token issuance reportedly stopped in about a second; resource access using existing tokens stopped one to two minutes later. Re-enablement recovered quickly. That is direct, if thin, evidence against interpreting Google's immediate-loss wording as a measured subsecond outcome for every request. The one-hour limit is explicitly the team's configured environment, not a newly discovered universal lifetime.

**Library interpretation:** this establishes a reported test outcome in a real cross-cloud integration, but cannot characterize slow cases. The text gives neither repetitions nor a latency histogram, and does not identify which API supplied the denial endpoint. It also does not specify whether clients reused a fixed token, refreshed tokens automatically, continued probing after an initial failure, or tested multiple Google regions. These missing details limit comparison with the key-deletion trials in [[Google API keys keep working after you delete them - Aikido]]. Neither study measures termination of submitted Terraform work or the AWS-hosted runner.

## Key numbers

- New-token failure ~1 second; old-token rejection 1–2 minutes; re-enablement seconds (revocation section; ^f1–^f3).
- Impersonated-token cap one hour in this organization (^f3).

## Methods and limits

Firsthand engineering report, no public test harness or raw trial data linked for this timing exercise. No trial count, timestamp origin, sustained-denial condition, region or token age stated. The lane read the account and did not repeat the test.
