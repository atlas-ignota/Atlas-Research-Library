---
type: source
kind: post
title: "AI-assisted cloud intrusion achieves admin access in 8 minutes"
author: ["Brucato, Alessandro","Clark, Michael"]
issued: 2026-02-03
publisher: "Sysdig"
link: "https://www.sysdig.com/blog/ai-assisted-cloud-intrusion-achieves-admin-access-in-8-minutes"
accessed: 2026-10-12
tier: 1
areas: ["AI infrastructure security"]
topics: ["Stolen compute and exposed AI inference servers", "Revoking and stopping AI agent workloads", "Autonomous replication and persistence of AI agents"]
found-by: "codex-1"
written-by: "gpt-6"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# AI-assisted cloud intrusion achieves admin access in 8 minutes

**Provenance.** Primary CloudTrail reconstruction found through a parallel response-timing search. Read chronology, GPU provisioning, defense-evasion and attribution sections; reading agent checked the same. Incident: 2025-11-28; publication: 2026-02-03. Full text: AI-assisted cloud intrusion achieves admin access in 8 minutes - Full text.

**Who is behind it.** Sysdig Threat Research Team; cloud-security vendor reporting an intrusion it "observed ... targeting an AWS environment" (the post says "the victim's AWS account" but not whether the victim was a customer; corrected from "customer incident" by the 2026-10-12 full-text pass) and selling related protection. AI assistance is inferred from artifacts and speed, not established autonomous agent operation.

## Facts

- Credential theft to successful administrator-producing Lambda execution took "in just eight minutes" (privilege-escalation section). As of 2025-11-28; original reconstruction. ^f1
- New administrator identity creation appears at "0:11:00" (Attack timeline). Same incident; original chronology. ^f2
- GPU instance launch appears at "1:42:00", after capacity failure on the first requested type; attacker terminated it five minutes later (Attack timeline). Same incident; original chronology. ^f3
- Endpoint: "1:51:00 - The threat actor’s access was terminated and the attack ended." (Attack timeline). Same incident; author's reported cutoff, no separate detection or eradication timestamp. ^f4

## Views

- Sysdig argues cloud response must keep up with fast privilege expansion (Conclusion), reasoning from the sequence. The AI attribution remains an assessment. ^v1

## Summary

The investigated account already exposed usable credentials. The attacker expanded authority, created a new identity, invoked Bedrock and obtained a GPU instance before access was terminated. A credential backdoor was prepared but not deployed; a public Jupyter path was discussed as independent of AWS credentials, without a survival test.

**Library interpretation.** This case is valuable because attacker and response endpoints belong to the same incident. It shows how a nominally short overall intrusion can leave substantial room for resource acquisition. It does not establish an autonomous replica or its continuing inference.

The last timestamp is especially easy to overread. Without first-detection time, it cannot measure analyst response latency. Without an observation period and descendant inventory, it cannot certify the removal of every surviving authority or workload. The source should therefore be used as a bounded sequence rather than a typical cloud-response service level.

In an evaluation, record the same milestones but make the endings independently testable. Establish whether revocation blocks the original identity, additional identities, direct workload access and subsequent inference. If resource launch occurs before the final response, check whether shutdown affects that resource too. A credential action and a workload action can have different completion times and consequences. This is the comparison needed before treating a cloud-account response as an agent-population stop.

## Key numbers

Attack timeline; elapsed since initial credential theft:

- Administrator: 8 minutes; new administrator identity: 11 minutes.
- Bedrock invocation interval: 58–111 minutes.
- GPU launch: 102 minutes; final access cutoff: 111 minutes.

## Methods and limits

One selected incident; AI assistance inferred. No complete replication, first-alert timestamp, active descendant challenge or verified persistence/eradication period.
