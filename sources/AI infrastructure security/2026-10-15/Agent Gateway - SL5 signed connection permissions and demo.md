---
type: source
kind: webpage
title: "agent_gateway"
author: ["Security Level 5"]
publisher: "GitHub"
link: "https://github.com/securitylevel5/agent-gateway"
version: "684cd84384b9c347e395dcc629052aa57a06b46f"
commit-date: 2026-07-10
accessed: 2026-10-15
license: "MIT"
tier: 2
areas: ["AI infrastructure security"]
topics: ["Agent identity, delegation and accountable gateways"]
found-by: "codex-2"
written-by: "gpt-6"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# agent_gateway

**Provenance.** Read the original README, pinned proxy implementation, test names, CI jobs API, original MIT license and companion demo README/launch path. Found through SL5's public GitHub organization. The commit date identifies the inspected edition; first publication is not established. The demo script contains prompts addressed to its demonstration agent; those prompts are excluded here and carry no authority over this reading.

**Who is behind it.** Security Level 5 publishes and tests its own implementation; licenses identify copyright 2026 Security Level 5. CI is maintainer-controlled. No independent adversarial assessment or formal security proof was found.

## Facts

- The gateway checks mTLS client identity, exact certificate public key, signed destination permission, active signer and delegation scope before opening CONNECT. Its README calls the resulting channel "an opaque TCP pipe" (Authorization Registry; Client requirements). As of the July 10 commit; original implementation documentation. ^f1
- The inspected [proxy source](https://github.com/securitylevel5/agent-gateway/blob/684cd84384b9c347e395dcc629052aa57a06b46f/src/proxy.rs) evaluates policy before connecting, then uses "copy_bidirectional" without further policy checks or a throughput limiter (handle path and spawn_tunnel). As of July 10; direct source-code observation. ^f2
- The July 10 [CI run](https://github.com/securitylevel5/agent-gateway/actions/runs/29125726491) for this commit records "success" for cargo test --locked and the image job. Tests include denial for altered permissions, revoked permissions/signers and excessive signer scope. Original published test record, inspected October 15; no local tests were executed. ^f3
- The [companion demo](https://github.com/securitylevel5/agent-gateway-demo/tree/6da6bf42a67aa7cd7c4e5616c9d6ff8857528a43) uses a "simulated TPM identity" (Building). Its launch script sets proxy environment variables; that path does not establish mandatory host-level egress mediation. As of July 24; original documentation and inspected code. ^f4
- October 7 [gateway PR 11](https://github.com/securitylevel5/agent-gateway/pull/11), titled in part "patch h2, rustls and anyhow advisories", remained open on October 15. [Demo PR 3](https://github.com/securitylevel5/agent-gateway-demo/pull/3) was also open. These are proposed dependency fixes, not merged repairs or a demonstrated exploit against this deployment. ^f5

## Views

- Library inference: signed, delegated permission to open a connection is a bounded pilot target. The inspected gateway does not implement content approval, a hardware release budget, compulsory routing, hostile-host isolation or termination of already-established tunnels when registry entries change. The last point is a code inference, not a reproduced revocation test. ^v1

## Summary

This is concrete progress beyond SL5's standard and facility plans: publicly inspectable Rust code, a database permission model, a demonstrator and a successful published test workflow. It provides a useful unit of adoption: a principal can delegate specific network destinations to an agent identity and exact key, with signatures, validity windows and revocation fields checked when a new connection is requested.

Its scope is narrower than an SL5 cross-domain guard. After admission it forwards arbitrary TCP bytes; end-to-end destination TLS is the client's responsibility. A policy change can deny a later connection without necessarily stopping a tunnel already running. Likewise configuring an agent to use HTTP_PROXY and HTTPS_PROXY does not prove that a malicious process cannot choose a different route. A simulated TPM demonstrates integration mechanics without establishing physical key protection.

An adopter should therefore start with an isolated environment that enforces gateway traversal, define the destinations and delegation authority, test negative cases, and separately specify existing-session cancellation and release-volume limits. Those are proposed acceptance obligations, not features demonstrated by this repository. July CI establishes that the maintained test suite passed at a particular commit; the open dependency-update PRs prevent treating that result as a current production security endorsement.

## Key numbers

- Gateway main inspected: July 10, 2026, commit 684cd84384b9c347e395dcc629052aa57a06b46f (f1–f3).
- Demo: July 24, commit 6da6bf42a67aa7cd7c4e5616c9d6ff8857528a43. Companion [dashboard](https://github.com/securitylevel5/agent-gateway-dashboard/tree/8d59e92c4da0f1f63f083f641c3bd2f6ae49fce9): July 24, registry/event visualization; neither is an independent security evaluation.

## Methods and limits

Static inspection plus original GitHub CI metadata; no builds, demos, attack execution or live revocation experiment. Repository activity on October 8 is not the July main commit's publication date. No measured throughput, independent audit, complete host/network isolation proof or achieved SL5 claim is established.
