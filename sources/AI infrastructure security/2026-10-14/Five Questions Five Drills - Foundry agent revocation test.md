---
type: source
kind: post
title: "Five Questions, Five Drills: Testing Whether a Foundry Agent Stays Inside Its Bounds"
author: ["Wiggers, Steef-Jan"]
issued: 2026-10-08
publisher: "Cloud Perspectives"
link: "https://sjwiggers.com/2026/10/08/foundry-agent-governance-five-drills/"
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

# Five Questions, Five Drills

**Provenance.** Firsthand Azure agent drill report found by the parallel Azure reader; parent fetched and read the setup, Drill 1, kill switch, limitations and conclusion. The article contains a fictional prompt-injection example aimed at an assistant; that text is omitted here and treated only as source data. Parent also checked the linked repository's current tree.

**Who is behind it.** Steef-Jan Wiggers writes a technical cloud/integration blog and reports his own demonstration. The article begins from a Microsoft product leader's platform claims, then tests configured controls. No independent audit or experiment funding is reported. Claims about the test code's availability require caution: the linked public repository did not contain the described drill at access.

## Facts

- For the agent's managed-identity data grant, "In my run, access was denied after 60 seconds"; polling was every ten seconds and six reads succeeded after removal (Drill 1). As of October 8, 2026; original author-reported single run. Grant restoration also reportedly took sixty seconds. ^f1
- Updating an APIM identity kill list produced first refusal after "7.8 seconds", with about seven more model calls admitted (The Kill Switch). Same as-of date; original reported run of a different enforcement mechanism. ^f2
- The linked [repository tree](https://api.github.com/repos/steefjan1/function-foundry-boundry/git/trees/main?recursive=1) contains "src/Orders.DurableAgent" and no `scripts/run-drills.ps1` or claims-agent drill (parent inspection on 2026-10-14). Main commit `eb593da6e3a5bed0e4867db4f8844cfa2c39024c`, dated 2026-08-28, verified through GitHub's commits API. Original repository observation, separate from the blog's experiment. ^f3

## Views

- Wiggers recommends an operator-controlled check in every model-request path, because permission removal and token caches respond more slowly. His reasoning compares the two reported drills. No claim of a statistical confidence interval; the recommendation depends on complete routing through the gateway. ^v1

## Summary

The described agent is a tool-calling loop in an Azure Container Apps job, using its own managed identity. Model calls pass through API Management, which authenticates the caller, consults an operator-owned kill list and applies quotas. A separate operator identity can revoke the data grant without controlling arbitrary application permissions.

The direct-grant revocation drill is relevant because it probes actual storage access while work continues. The author reports a minute before denial and six successful intervening reads. Its endpoint differs from disabling the identity or invalidating a token: a still-authenticated principal can lose permission to a particular data resource. The kill-list experiment instead rejects calls inside a gateway and yielded a shorter first-refusal interval. Neither result measures termination of compute or reversal of earlier side effects.

**Library interpretation:** the report supplies a useful Azure workload observation but no slow-tail estimate. It describes one run, not repeated regional trials, and does not define a sustained-denial period, precise timer origin or token refresh behavior. More seriously, the linked public repository at this reading contains an earlier Orders application rather than the described drill implementation. The lane therefore could not independently inspect its polling loop or reproduce its claimed evidence output. Keep the measurement attributed to Wiggers, flag this reproducibility gap, and avoid presenting the article as independently verified platform performance.

## Key numbers

- Role removal: 60 seconds; 10-second polling; six successful reads; restoration 60 seconds (Drill 1; ^f1).
- Gateway kill list: first refusal 7.8 seconds; approximately seven extra model calls (The Kill Switch; ^f2).

## Methods and limits

Author-run demonstration, one reported agent. No trial count beyond that run, region, request-level timing dataset or stable-denial criterion. Polling limits resolution; “first denied” is not proof that all later requests fail. Linked implementation mismatch (^f3) prevents checking the exact experiment. No cloud deployment or billing actions were taken by this lane.
