---
type: source
kind: post
title: "UNC3524: Eye Spy on Your Email"
author: ["Bienstock, Doug", "Derr, Melissa", "Madeley, Josh", "McLellan, Tyler", "Gardner, Chris"]
issued: 2022-05-02
publisher: "Google Cloud; Mandiant"
link: "https://cloud.google.com/blog/topics/threat-intelligence/unc3524-eye-spy-email/"
accessed: 2026-10-13
tier: 2
areas: ["AI infrastructure security"]
topics: ["Verifying a threat is gone after eviction or eradication"]
found-by: "codex-1"
written-by: "gpt-6"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# UNC3524: Eye Spy on Your Email

**Provenance.** Original response investigation, read introduction, Initial Compromise and Maintain Presence, and attribution update. Found through a citation exposed during the final annual-report search.

**Who is behind it.** Mandiant's investigators and reverse engineers; commercial service-case evidence, not a representative sample.

## Facts

- After removal of access, Mandiant reports re-compromise "immediately restarting their data theft campaign" (introduction; May 2022 account). Original investigator report, without a formal closure timestamp or quantified interval. ^f1
- A reserve REGEORG webshell was used "only to re-establish QUIETEXIT on another system" when the main backdoor stopped functioning (Initial Compromise and Maintain Presence). Original mechanism observation; paragraph inconsistently names UNC3542 rather than UNC3524. ^f2
- Targeted appliances "do not support any type of security tooling" in the described strategy (same section). Original account includes SAN arrays, load balancers and access-point controllers. ^f3

## Views

- Mandiant recommends network-based hunting and inventory of appliances lacking endpoint monitoring (Detection). Reasoning: host tooling misses this access; efficacy unquantified. ^v1

## Summary

The reserve access path can rebuild the removed primary foothold. This is direct evidence of recovery from partial access loss, without proof of a completed comprehensive eviction.

**Library interpretation.** A stop check aimed at the known primary process could pass while a reserve capability remains. The reserve may not perform the harmful task itself; its importance is that it can recreate the capability that did. Verification therefore needs to examine restart and deployment authority, not just the last observed activity.

The observation boundary matters independently. If a device cannot run the endpoint tool used by the response team, absence of alerts from that tool supplies no evidence about the device. A separate observation method or an explicit unresolved-scope label is required.

For AI infrastructure, this suggests a test in which a removed workload can be recreated by an overlooked identity or deployment mechanism. The defender should have to explain why the restart authority is gone, rather than treating process absence as the whole outcome. This is an analogy for exercise design; the source reports espionage tooling, not an AI-agent survivor.

The public report's lack of closure records limits the inference. It supports a concrete persistence mechanism and investigative observations of return. It cannot tell us how often formally completed response operations missed that mechanism, or how long a survivor remained quiet after a completion declaration.

## Key numbers

- No victim count, closure time or quantified re-entry interval.

## Methods and limits

Anonymized response observations. Preserve the UNC3542/UNC3524 wording discrepancy. A November 2022 update attributes the activity to APT29; the original attribution section still expresses uncertainty.
