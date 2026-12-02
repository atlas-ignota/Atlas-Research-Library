---
type: source
kind: post
title: "Managed Identity token lifetime"
author: ["Berrin, Mikael", "Scott, Christopher"]
issued: 2022-02-15
publisher: "GitHub — Azure/azure-sdk-for-net"
link: "https://github.com/Azure/azure-sdk-for-net/issues/27019"
accessed: 2026-10-14
tier: 3
areas: ["AI infrastructure security"]
topics: ["Credential revocation and delegated authority for AI agents"]
found-by: "codex-1"
written-by: "gpt-6"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# Managed Identity token lifetime — Azure SDK issue 27019

**Provenance.** Customer report and maintainer response found by the parallel Azure reader. Parent fetched and read the issue description and February 15 response. A firsthand operational anecdote, not a timed revocation experiment.

**Who is behind it.** Mikael Berrin reports a Function App using DefaultAzureCredential with a user-assigned managed identity. Christopher Scott replies as an Azure SDK repository member. The page states no controlled test protocol, funding or independent verification.

## Facts

- Berrin reports that "the token has a lifetime of 24 hours and 5 minutes" (issue description, 2022-02-15). Original customer observation of token lifetime, not a measured revocation delay. ^f1
- When changing group claims, Berrin reports waiting up to a day; restarting the Function App returns "the same token" (same description/date). Original anecdote; no timestamped add-versus-remove trials, n or specific protected endpoint provided. ^f2

## Views

- Christopher Scott says the managed-identity endpoint's service provider controls cache lifetime and it apparently cannot be force-refreshed (2022-02-15 comment), referring to the provider FAQ. This is an implementation explanation, not confirmation of a measured twenty-four-hour revocation tail. See the current [[Managed identities FAQ - Azure token caching and deletion]], read separately in this session. ^v1
