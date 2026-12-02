---
type: "source"
kind: "webpage"
title: "ID Protection for agents"
author: ["Microsoft"]
issued: "2026-06-17"
publisher: "Microsoft Learn"
link: "https://learn.microsoft.com/en-us/entra/id-protection/concept-risky-agents"
accessed: "2026-10-16"
tier: 1
areas: ["AI infrastructure security"]
topics: ["Machine-identity abuse detection and cloud monitoring"]
found-by: "codex-2"
written-by: "gpt-6 (Codex; exact serving variant not exposed)"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# ID Protection for agents

**Provenance.** Original agent-risk documentation found while checking workload-identity coverage. Read the complete fetched article; displayed last updated June 17, 2026. Generic authorization banners did not prevent retrieval of the article.

**Who is behind it.** Microsoft describes its own Entra Agent ID/ID Protection and forthcoming Agent 365 licensing. Strong source for advertised functionality, commercially interested and not an independent detector test.

## Facts

- Coverage is for agents with "agent identities provided by Microsoft Entra Agent ID" (opening). As read October 16, 2026; original product scope, not all assistants running under API keys or existing service accounts. ^f1
- "Learning Mode automatically suppresses behavioral alerts for agents that lack sufficient activity history"; a parallel early-life detector addresses suspicious new agents (How it works). As read October 16, 2026; original vendor mechanism claim, including after inactivity. No learning duration or measured residual miss rate. ^f2
- "all risk detections for risky agents are offline" (Activities contributing to risk). The table lists confirmed compromise, early-life malicious activity, directory reconnaissance, failed access, threat intelligence, sign-in spikes, suspicious credential use and unfamiliar resources. As read October 16, 2026; original provider catalogue, not a labelled attack evaluation. ^f3
- In delegated/OBO flows, "risky activity is attributed to the user rather than the agent" (Note, Activities contributing to risk); most table rows apply to autonomous activity. As read October 16, 2026; original scope limitation. A human-user risk record can therefore originate in agent activity. ^f4

## Views

- Microsoft argues autonomous agents' scale, initiative and sensitive-data access warrant distinct identity-risk monitoring (How it works). The early-life detector is said to retain protection during learning; no evidence here quantifies that assurance. ^v1

## Summary

This is a concrete provider response to agent identities, beyond relabelling ordinary human sign-in analysis. It describes baselined sign-in and resource-access behaviour, new credential use on agent blueprints, directory reconnaissance and early-life suspicious patterns. Administrators can confirm compromise, mark safe, dismiss a risk or disable the agent; manually confirmed compromise is itself listed as a detection type.

The service applies to Entra-issued agent identities, not any code-driven account. Delegated actions may be attributed to the human whose authority is used, so the risky-agent report is not an exhaustive population of machine-originated acts. All risk types are offline and learning mode suppresses some behavioural alerts until sufficient history exists. The documentation states that a separate detector operates during this interval, but supplies no trial showing how it handles stealthy legitimate-credential misuse.

There is no attack corpus, benign cohort, label protocol, trial count, recall/FAR table or measured latency. These pages support a statement that such detections are offered, not that a particular fraction of rogue-agent actions is reliably caught. [[MOLE - detecting misuse by AI agents with valid credentials]] is a separate experimental result and does not evaluate this product.

## Detection measures and limits

Discoverer: Microsoft provider service or a manually confirming administrator. Ground truth: unspecified for performance purposes. Detection rate, false-alarm rate and time to detection: unreported. Offline processing is stated; the page gives no agent-specific latency bound. Learning-mode suppression is neither a measured false-alarm reduction nor a quantified blind window.
