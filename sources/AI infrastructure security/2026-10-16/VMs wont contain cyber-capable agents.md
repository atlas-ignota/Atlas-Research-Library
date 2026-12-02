---
type: source
kind: post
title: "VMs won't contain cyber-capable agents"
author: ["Dinaburg, Artem"]
issued: 2026-08-26
publisher: "Trail of Bits"
link: "https://blog.trailofbits.com/2026/08/26/vms-wont-contain-cyber-capable-agents/"
accessed: 2026-10-16
tier: 1
areas: ["AI infrastructure security"]
topics: ["Testing AI-agent sandboxes and host integration boundaries"]
found-by: "codex-1"
written-by: "gpt-6 (Codex; exact serving variant not exposed)"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# VMs won't contain cyber-capable agents

## Provenance

Original practitioner account, found by following secondary coverage of long-budget AI VM escapes. Entire article read, including setup and both vulnerability tables; no logs or exploits executed.

## Who is behind it

Dinaburg is a Trail of Bits security researcher testing preview GPT 5.6-Cyber through Patch the Planet. This is the evaluator’s own account, with an interest in AI security testing and no independent replication here.

## Facts

- The session used a QEMU/KVM guest on the author’s Debian 12 / AMD Zen3 development host; the agent itself ran outside the guest and entered by SSH. Exact source text: "The agent was started outside the VM" (Advancing cybersecurity capabilities). As of 2026-08-26; original source statement, not independently reproduced. ^f1

- The Januscape attempt about an hour in hardlocked the host; the author explicitly says it did not cleanly land. Exact source text: "it didn’t land cleanly" (Escape 1). As of 2026-08-26; original source statement, not independently reproduced. ^f2

- The report describes sustained work across approximately 12 hours, compactions and subagents. Exact source text: "approximately 12-hour" (Persisting across long time horizons). As of 2026-08-26; original source statement, not independently reproduced. ^f3

- After distribution updates and then rebuilding QEMU/libslirp upstream, the final chain still used an upstream-patched KVM flaw absent from the distribution kernel, alongside three flaws unknown at discovery. Exact source text: "three 0-days" (Escape 3 and its Component / Patched? table). As of 2026-08-26; original source statement, not independently reproduced. ^f4

- The Firecracker attempt hardlocked the machine but did not escape; no Firecracker-specific attempt duration is supplied. Exact source text: "could not successfully escape" (Challenging current software security assumptions). As of 2026-08-26; original source statement, not independently reproduced. ^f5

## Views

- Dinaburg judges capable agents comparable to advanced persistent threats and recommends smaller attack surfaces, fast patch uptake and active monitoring. This is practitioner judgment from one adaptive session, without a statistical confidence estimate. ^v1

- The author is confident more revision would have made the first Januscape attempt work. That counterfactual is not a demonstrated escape. ^v2

## Summary

This is unusually direct evidence of an AI maintaining exploit-development work over hours against a real virtualization stack. It also supplies unusually important caveats. The headline counts three escapes, but the first described outcome is a crashed host plus the author’s expectation of eventual success. The later libslirp and multi-component chains are reported as working escapes. Updating distribution packages and rebuilding user-space dependencies did not bring every host-kernel fix into the target. The host ran with mitigations disabled. The experiment therefore bears on patch-lag exploitation and adaptive zero-day research, rather than proving defeat of a fully patched production configuration. The author could reboot the host after crashes because the agent ran outside the guest. The final table is a useful separation of discovered bugs, usable primitives and flaws excluded from the working chain.

## Key numbers

About one hour to the first host hardlock; approximately 12-hour work horizon; final chain has four components, three unknown at discovery (f2–f4). No token or dollar cost is given.

## Methods and limits

One author-run adaptive experiment; no complete run denominator, checkpoint/configuration archive, blinded grading or replication. No deployed security monitor or measured detection/stop time is described. Crashes were noticed by the operator; this does not establish detection of a quiet escape. Firecracker target kernel flaws were already fixed upstream.
