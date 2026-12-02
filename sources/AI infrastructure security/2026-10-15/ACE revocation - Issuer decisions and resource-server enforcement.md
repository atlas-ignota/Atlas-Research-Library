---
type: "source"
kind: "paper"
title: "Using the ACE framework to enforce access and usage control with notifications of revoked access rights"
author: ["Rasori, Marco","Saracino, Andrea","Mori, Paolo","Tiloca, Marco"]
issued: "2024-07-08"
publisher: "International Journal of Information Security"
container-title: "International Journal of Information Security"
volume: "23"
pages: "3109–3133"
doi: "10.1007/s10207-024-00877-1"
link: "http://dx.doi.org/10.1007/s10207-024-00877-1"
edition: "Version of record, 8 July 2024; October 2024 issue"
license: "https://creativecommons.org/licenses/by/4.0"
accessed: "2026-10-15"
tier: 1
areas: ["AI infrastructure security","Cyber and infrastructure resilience"]
topics: ["Credential revocation and delegated authority for AI agents"]
found-by: "codex-2"
written-by: "gpt-6 (Codex)"
bib: "verified"
retracted: false
status: "unreviewed"
standing: "noncanonical"
read-edition-link: "https://link.springer.com/article/10.1007/s10207-024-00877-1"
---

# Using the ACE framework to enforce access and usage control with notifications of revoked access rights

## Provenance

Dot Escher draft sampled against the final journal PDF from CNR’s institutional repository; publisher HTML was also inspected. Read §§4.3, 5.2–5.3 and 6.1, not every section or the implementation. Publisher downloads returned a challenge screen.

## Who is behind it

CNR, Sant’Anna and RISE researchers evaluate their own access-control implementation. Their prototype supplies mechanism and timing evidence, rather than independent assurance.

## Facts

- Inconsistency starts at the triggering attribute change and ends when the resource server deletes its token and "related secure communication association", not issuer acknowledgement (§5.2). Original source; as of 2024-07-08. ^f1

- After ~55 ms issuer revocation, 15-second polling/introspection adds "about 7.5 seconds" mean delay; server Observe adds "a few milliseconds". Client-only Observe leaves polling exposure (§6.1). Original source; as of 2024-07-08. ^f2

## Views

- Library assessment: issuer revocation, receiving-server enforcement and cancellation of a committed operation require separate evidence. The authors’ explicit ongoing-cycle limitation (§4.3) prevents treating this result as an end-to-end stop guarantee. ^v1

## Summary

The paper distinguishes an authorization server’s completed revocation from the resource server’s removal of the token and secure association. Fifteen-second polling leaves approximately half an interval of additional exposure on average in this setup. Notifications to the resource server shorten that interval; notifying only the client does not force a hostile client to stop. This distinction is useful for agent access withdrawal, but the experiment measures subsequent resource access rather than cessation of every operation already authorized. The washing-machine example explicitly requires separate device logic to terminate an ongoing cycle. Results support a concrete dissemination mechanism within a small wired deployment, not a general containment deadline.

## Key numbers

About 55 ms issuer revocation; about 7.5 s additional mean delay with 15 s polling; receiving-server Observe reduces the latter to milliseconds (§6.1; f2).

## Methods and limits

One laptop and two Raspberry Pis on a wired network; 100 repetitions per configuration, IQR outlier removal and 95% confidence intervals (§5.3). Re-admission analysis assumes an honest client (§5.2). No independent replication or hostile-fleet test was inspected.
