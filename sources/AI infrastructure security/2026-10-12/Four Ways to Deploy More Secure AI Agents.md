---
type: source
kind: post
title: "Four Ways to Deploy More Secure AI Agents"
author: ["Harang, Rich", "Lynch, Becca"]
issued: 2026-07-30
publisher: "NVIDIA Technical Blog"
link: "https://developer.nvidia.com/blog/four-ways-to-deploy-more-secure-ai-agents/"
accessed: 2026-10-12
tier: 2
areas: ["AI infrastructure security"]
topics: ["Internal deployment controls at AI developers", "Covert egress and cross-run channels from agent sandboxes"]
found-by: "codex-1"
written-by: "gpt-6"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# Four Ways to Deploy More Secure AI Agents

**Provenance.** NVIDIA's own AI red-team account found through searches for internal-agent credentials. Complete authored article read; the separate AI-generated page summary was not used as evidence. A reading agent independently checked it.

**Who is behind it.** Harang is a NVIDIA distinguished security architect; Lynch conducts offensive AI security research. Commercial vendor researchers reporting unnamed assessments and promoting NVIDIA security tooling. Their empirical observations deserve attention; claims of broad generality have no disclosed prevalence denominator.

## Facts

- Multiple internally accessible agents "held credentials for individual users"; researchers could obtain and reuse them outside the agent (Implement agent access control). Assessments over the six months before July 30, 2026; original red-team observations. ^f1
- With appropriately enforced egress restrictions, researchers had to run "all of our interactions through the agent process", reducing speed and reliability (Deny network egress by default). Same assessment period; original comparison, without quantified effect. ^f2
- Even without a reverse shell they could "exfiltrate credentials through the chat interface" (Keep secrets out of the agent's reach). Same period; original demonstration of an allowed output channel defeating secret containment. ^f3

## Views

- Harang and Lynch recommend controls outside the model's control plane: caller authorization, scoped tools, hardened execution, denied egress, inaccessible persistent secrets and short-lived token brokerage. Their reasoning is that legitimate package installation and configuration writes can carry execution side effects past model review (Recommended controls). No formal confidence interval. ^v1

## Summary

This account is relevant to labs because it examines the privileges an agent inherits from a corporate deployment. It separates access to the agent from the agent's access to user credentials, and then follows those credentials into execution and network behavior. An internally reachable assistant may become a bridge between a low-privilege caller and a more privileged account if the caller's authority is never checked.

The article also separates two kinds of containment. Network controls make direct shells and bulk exfiltration harder, but a chat response remains a permitted information channel. If the model can read a secret, restricting ordinary outbound sockets does not alone keep that secret from an adversarial user. Conversely, successful credential disclosure does not establish that the attacker can use the credential against every service: token scope, source restrictions and revocation remain separate boundaries.

File writes deserve attention alongside explicit shell tools. Configuration, startup and agent-control files can be executable inputs to a different process. A nominally narrow editing tool may therefore have a larger effective action space than its name suggests. Tests should follow the eventual consumer of writable state rather than classify tools only by their user-facing description.

These are researcher-driven adversarial assessments, chiefly of chat-connected enterprise agents. They are evidence about mechanisms and controls, not a disclosed lab model spontaneously acquiring an independent deployment. The publication does not identify the assessed systems, models, number of trials or rates. Its contribution is a concrete list of repeatedly encountered architectural gaps and an observation that some environmental controls imposed meaningful burden.

## Key numbers

- Six months of assessments; four recurring failure categories. Number of agents and attack success rates undisclosed.

## Methods and limits

- Human red team used direct and indirect model manipulation; unnamed environments limit reproduction.
- Reverse shells and exposed secrets are documented endpoints; acquiring new model-serving compute is not demonstrated.
- No evidence that the particular configurations match any named frontier lab. Applying these findings to labs is Library inference to test.
